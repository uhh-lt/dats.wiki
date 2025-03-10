# Deployment
Docker-compose is used to orchestrate the frontend, API, celery workers, databases and other services that are used in the Discourse Analysis Tool Suite.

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
docker compose -f compose.ollama.yml up -d
```

```bash
docker compose -f compose.ray.yml up -d
```

```bash
docker compose -f compose.yml -f compose.production.yml up --wait
```

**4. Open DATS**

Open [https://localhost:10100/](https://localhost:1-100/) in your browser

## Folder structure
The scipt `./bin/setup-folders.sh` creates multiple foldes:
- /backend_repo - User data
- /models_cache - Cached ML models
- /ollama_cache - Cached LLMs
- /spacy_models - Cached spacy models
- /numba_cache

## Configuration

There are two main files to configure DATS in production mode:
- `/docker/.env`
- `/backend/src/configs/production.yaml`

The `.env` file overrides frequently changing variables of the `production.yaml` config.

It is **Strongly recommended** to change the following configs in `.env`:
- `SYSTEM_USER_EMAIL`
- `SYSTEM_USER_PASSWORD`

You can find some additional configurations here. However, we do not expect these to be changed:
- `/docker/compose.yml`
- `/docker/compose.production.yml`
- `/docker/elasticsearch.yml` - Special Elasticsearch configuration
- `/docker/nginx.conf` - Special Frontend / NGINX configuration
- `/backend/src/app/preprocessing/ray_model_worker/config_gpu.yaml` - Configure ML models

# Backups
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

# Upgrade version
DATS is still under development. Consequently, new versions are released frequently. To easily upgrade a DATS instance, we provide a script that takes care of creating backups, stopping containers, pulling the latest version, and starting DATS.

**Modify /bin/deploy.sh script**
This script assumes that DATS is installed at `~/dats_prod/`.
Change all occurrences with the correct install location, e.g. like this:
```
sed -i "s/dats_prod/path-to-dats/g" docker/.env
```

**Run deploy.sh**
```
./bin/deploy.sh
```
