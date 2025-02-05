# Deployment
Docker-compose is used to orchestrate the frontend, API, celery workers, databases and other services that are used in the Discourse Analysis Tool Suite.


#### 0. Requirements

- Machine with NVIDIA GPU
- Docker with NVIDIA Container Toolkit

#### 1. Clone the repository

```bash
git clone https://github.com/uhh-lt/dats.git
```

#### 2. Run setup scripts

```bash
./bin/setup-envs.sh --project_name dats --port_prefix 101
```

```bash
./bin/setup-folders.sh
```

#### 3. Start docker containers

```bash
docker compose -f compose.ollama.yml up -d
```

```bash
docker compose -f compose.yml -f compose.production.yml up --wait
```

#### 4. Open DATS

Open [https://localhost:10100/](https://localhost:1-100/) in your browser