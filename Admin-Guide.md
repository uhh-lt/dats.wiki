# Deployment
Docker-compose is used to orchestrate the frontend, API, workers, databases, and other services that are used in the Discourse Analysis Tool Suite.

## Quickstart

**0. Requirements**

- Machine with NVIDIA GPU
- Docker with NVIDIA Container Toolkit

**1. Clone the repository**

```bash
git clone https://github.com/uhh-lt/dats.git
```

**2. Run setup scripts**

```bash
./bin/setup-envs.sh --project_name dats --port_prefix 101
```

```bash
./bin/setup-folders.sh
```

**3. Start docker containers**

```bash
docker compose -f compose.vllm.yml up -d
```

```bash
docker compose -f compose.ray.yml up -d
```

```bash
docker compose -f compose.docling.yml up -d
```

```bash
docker compose -f compose.yml -f compose.production.yml up --wait
```

**4. Open DATS**

Open [https://localhost:10100/](https://localhost:1-100/) in your browser


## Updating deployed instances

First, locate the DATS directory on the machine and navigate to the docker directory. Then, get the newest code from git: 

```bash
git switch main
git pull
```

### Update DATS

**1. Stop all containers**
```bash
docker compose -f compose.yml -f compose.production.yml down
```

**2. Update the /docker/.env file**
You have to update the /docker/.env file manually. Compare it with the .env.example file to find all differences. Then, use nano to change the .env file. Most likely, you need to update the `DATS_BACKEND_DOCKER_VERSION` and `DATS_FRONTEND_DOCKER_VERSION` variables to the newest version.
```bash
git diff --no-index .env.example .env
nano .env
```
**3. Pull the newest docker containers**
```bash
docker compose -f compose.yml -f compose.production.yml pull
```

**4. Start all containers**
```bash
docker compose -f compose.yml -f compose.production.yml up --wait
```
Now, DATS is updated to the new version. Note that you also may need to update the ray and vllm containers!

### Update Ray

Ray only needs to run once per machine. It should always be up-to-date!

**1. Stop the ray container**
```bash
docker compose -f compose.ray.yml down
```

**2. Update the /docker/.env file**
You have to manually set the `DATS_RAY_DOCKER_VERSION` environment variable to the newest version, for example with nano:
```bash
nano .env
```

**3. Pull the new docker container**
```bash
docker compose -f compose.ray.yml pull
```

**4. Start Ray**
```bash
docker compose -f compose.ray.yml up --wait
```
Now, Ray is updated to the new version. Note that ray only needs to run once per machine!

### Update vLLM

vLLM only needs to run once per machine. It should always be up-to-date! However, vLLM is not developed by the DATS team, and its version number does not match our DATS version. Sometimes, even after deploying a new DATS version, the vLLM version remains unchanged.

**1. Stop the vLLM container**
```bash
docker compose -f compose.vllm.yml down
```

**2. Pull the new docker container**
```bash
docker compose -f compose.vllm.yml pull
```

**3. Start vLLM**
```bash
docker compose -f compose.vllm.yml up --wait
```
Now, vLLM is updated to the new version. Note that vLLM only needs to run once per machine!

### Update Docling

Docling only needs to run once per machine. It should always be up-to-date! However, Docling is not developed by the DATS team, and its version number does not match our DATS version. Sometimes, even after deploying a new DATS version, the Docling version remains unchanged.

**1. Stop the Docling container**
```bash
docker compose -f compose.docling.yml down
```

**2. Pull the new Docling container**
```bash
docker compose -f compose.docling.yml pull
```

**3. Start Docling**
```bash
docker compose -f compose.docling.yml up --wait
```
Now, Docling is updated to the new version. Note that Docling only needs to run once per machine!

## PostgreSQL Configuration

When Postgres is ill-configured, we may encounter the following bug in production:
```
Status: failed - (psycopg2.OperationalError) connection to server at "postgres" (172.16.32.2), port 5432 failed: FATAL: sorry, too many clients already (Background on this error at: https://sqlalche.me/e/20/e3q8)
```

**The Root Cause**

This error occurs when the application attempts to open more simultaneous database connections than PostgreSQL is configured to accept (defined by POSTGRES_MAX_CONNECTIONS).
While we use a Singleton pattern for our database connection class (SQLRepo), in Python, singletons are scoped per process.
Because our FastAPI server and RQ task queues use process managers (like Uvicorn/Gunicorn and the RQ worker pool), they spawn multiple independent Python processes.
Every worker process initializes its own Singleton and connection pool.
Therefore, the total number of connections scales linearly with the number of workers we run.

**Concepts and Parameters**

To fix this, we must configure interrelated parameters:
* `POSTGRES_MAX_CONNECTIONS` (Database Limit): The hard limit on how many simultaneous connections PostgreSQL will accept across all clients. (Currently set to 200).
* `POSTGRES_POOL_SIZE` (Worker Baseline): The number of persistent database connections a single SQLAlchemy engine (i.e., a single worker process) will keep open and recycle.
* `POSTGRES_MAX_OVERFLOW` (Worker Emergency Backup): The number of temporary, extra connections a single worker is allowed to open if its pool is currently exhausted. These are destroyed after use, rather than recycled.
* `API_WORKERS`: The number of FastAPI (dats-backend-api) workers.
* `RQ_CPU_WORKERS`: The number of RQ workers that run on CPU.
* `RQ_GPU_WORKERS`: The number of RQ workers that run on GPU.

**Key Rule:** The absolute maximum number of connections a single worker can open is pool_size + max_overflow.

**Computing the correct configuration**

To prevent the "too many clients" error, the sum of all possible connections across all workers (API + RQ CPU + RQ GPU) must be less than or equal to POSTGRES_MAX_CONNECTIONS`.

Example based on a typical deployment:
* Total Allowed by DB: POSTGRES_MAX_CONNECTIONS=200
* RQ Workers: 9 (8 CPU + 1 GPU)
* RQ Connection Limits: POSTGRES_POOL_SIZE=1, POSTGRES_MAX_OVERFLOW=1 (2 per worker)
* RQ Footprint: 9 workers * 2 = 18 connections

This leaves us with 182 connections for our API workers:
* 182 remaining connections / 32 API workers  = 5.67

So we can set POSTGRES_POOL_SIZE=3, POSTGRES_MAX_OVERFLOW=2 for our API workers.

## Folder structure
The script `./bin/setup-folders.sh` creates multiple folders:
- /backend_repo - User data
- various cache directories (api, rq, ray, vllm)
- various backup directories (weaviate, elasticsearch, postgres, repo)
- data directories (elasticsearch, pg, redis, weaviate)

## Configuration

There are two main files to configure DATS in production mode:
- `/docker/.env`
- `/backend/configs/production.yaml`

The `.env` file overrides frequently changing variables of the `production.yaml` config.

It is **Strongly recommended** to change the following configs in `.env`:
- `SYSTEM_USER_EMAIL`
- `SYSTEM_USER_PASSWORD`

You can find some additional configurations here. However, we do not expect these to be changed:
- `/docker/compose.yml`
- `/docker/compose.production.yml`
- `/docker/configs/es/elasticsearch.yml` - Special Elasticsearch configuration
- `/docker/configs/frontend/nginx.conf` - Special Frontend / NGINX configuration
- `/backend/src/ray_model_worker/config_gpu.yaml` - Configure ML models

## Backups
We provide several scripts to automatically create backups of all databases and uploaded user data. This is the recommended backup process

**1. Stop backend and frontend**
Ensure that the backup process cannot be interrupted by users.
```
docker compose -f compose.yml -f compose.production.yml stop dats-frontend dats-backend-api
```

**2. Create backups**
```
./bin/backup-postgres.sh
./bin/backup-repo.sh
./bin/backup-elasticsearch.sh
./bin/backup-weaviate.sh
```

**3. Restart containers**
```
docker compose -f compose.yml -f compose.production.yml up --wait
```

# SSO
DATS supports SSO using OAuth2. We tested it with Authentik as the Identity Provider and Single Sign On.
We include a `compose.authentik.yml` to start an Authentik instance, but you can use any service that supports OAuth2/OpenID.
This section explains the setup using Authentik.

**1. Configure Authentik**

* First, a new application has to be created in Authentik.
* Use `dats` as the name and slug, then choose Oauth2/OpenID Provider as the Provider Type.
* Note the `Client ID` and `Client secret`. You will need it in the next step.
* It is important to leave the private key field empty, as Authlib does not currently support token decryption.
* Do not specify any groups. DATS does not support roles or groups.

Next, we need to find the metadata/OpenID-config-URL. In Authentik, this can be found under Applications/Provider/dats.

**2. Configure DATS**

1. Navigate to the docker directory and open the .env file
2. Fill the corresponding variables: `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, and `OIDC_SERVER_METADATA_URL`. Also, set `OIDC_ENABLED=True`.

# Monitoring
DATS is a complex application that consists of various Docker containers that are managed with Docker Compose.
A monitoring system that watches the Docker containers' state and health is important for running applications reliably in Docker and not relying on users to report outages.
We use Uptime Kuma, a simple, self-hosted, UI-focused monitoring software. It is open-source and can be run as another Docker container. Kuma uses MariaDB to store its data.

**1. Configure Uptime Kuma**

Kuma is configured as every other docker container in DATS using the `/docker/.env` file.
Modify the corresponding variables: `KUMA_*`, `MARIA_*` and `DOCKER_GROUP_ID`.

**2. Start Uptime Kuma**
```bash
docker compose -f compose.kuma.yml up --wait
```

**3. Configuration**

Now, it is necessary to set up the monitoring manually.

* View `http://localhost:<KUMA_EXPOSED>`
* Setup Monitoring

More info can be found in Kuma's Documentation.