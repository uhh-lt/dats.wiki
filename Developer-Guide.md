# Intro

Here you can find a collection of guides on how to collaborate to the D-WISE Tool Suite (DWTS) as a developer.

The DWTS is developed as a client-server application and gets deployed via docker-compose. Since backend and frontend development is very different, this guide is further separated.

# Versioning
We use Semantic Versioning as explained below:

> Given a version number MAJOR.MINOR.PATCH, increment the:

> 1. MAJOR version when you make incompatible API changes
> 2. MINOR version when you add functionality in a backward compatible manner
> 3. PATCH version when you make backward compatible bug fixes

> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.


For reference, see [https://semver.org/](https://semver.org/).

# Backend Guide

## Intro and Structure

The backend is written in Python and is organized in directories each responsible for different tasks.

* `backend/src/api` -> REST API endpoints consumed by the frontend (or other clients)
* `backend/src/app/core` -> core backend logic such as the data model, internal service modules, search and analysis functionality
* `backend/src/app/docprepro` -> document preprocessing logic
* `backend/src/test` -> unit, integration, and e2e tests 
* `backend/src/configs` -> configuration files to customize the backend behavior _(handle with care!)_

## Development Setup

### Requirements
* Linux machine with Nvidia GPU
* Docker
* Conda

### Step-by-step instructions
1. Clone this repository `git clone https://github.com/uhh-lt/dwts.git`
2. Install dependencies with conda `conda env create -f backend/environment.yml`
3. Configure and start the docker containers. In the `docker` directory, you will find a `.env` file to configure various settings. Please note `DWISE_BACKEND_CONFIG`, which links to `backend/src/configs/default.yaml` per default. There, you can make additional adjustments like specifying whether certain services should run on CPU (cpu) or GPU (cuda). Next, run the script `./setup-folders.sh` to automatically create directories for storing and caching ML models as well as uploaded documents. Finally, run `docker compose -f docker-compose-dev.yml up -d` to start all docker containers. Use `docker compose -f docker-compose-dev.yml ps` to check that all containers are running.
4. Configure and start the backend API. In `backend/.env` you can configure various settings. Match them with the settings of `docker/.env`, so that the backend API can successfully connect to the containers (PostgreSQL DB, Elasticsearch, ...). Please note `DWISE_BACKEND_CONFIG`, which links to `backend/src/configs/default_localhost_dev.yaml` per default, where you can make additional adjustments. Finally, run `python main.py` to start the FastAPI backend. The following config (launch.json) is recommended to use with VSCODE:
```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: main.py",
      "type": "python",
      "request": "launch",
      "program": "${workspaceFolder}/backend/src/main.py",
      "console": "integratedTerminal",
      "justMyCode": true,
      "env": {
        "PYTHONPATH": "${workspaceFolder}/backend/src",
        "HUGGINGFACE_HUB_CACHE": "${workspaceFolder}/docker/models_cache",
        "TRANSFORMERS_CACHE": "${workspaceFolder}/docker/models_cache",
        "TORCH_HOME": "${workspaceFolder}/docker/models_cache"
      }
    },
  ]
}
```


## Docker (Containerization)
One container is built for the backend API and all celery workers as they share the same dependencies.
The startup command (entrypoint) decides if the container is serving the API or running as a worker.
The different entrypoints can be found at `backend/src/*_entrypoint.sh`, where every script corresponds to exactly one worker type.
The backend source code is copied into the container, so are the config files in `backend/src/configs`, which can be altered to configure various settings.

1. Build docker container: `docker build -f Dockerfile -t uhhlt/dwts_backend:debian_dev_latest .`
2. (optional) Push docker container: `docker push uhhlt/dwts_backend:debian_dev_latest`

## Data Model

The Data Model (DM) (located at `backend/src/app/core/data/`) is the core of the DWTS and represents all it's entities. The DM is based on [sqlalchemy](https://www.sqlalchemy.org/) and [pydantic](https://docs.pydantic.dev/). Although sqlalchemy is (mostly) database agnostic, the intended database for the DWTS DM is [PostgreSQL](https://www.postgresql.org/).

The entities (i.e. database tables) are based on `sqlalchemy` and are located in `backend/src/app/core/data/orm` -- ORM stands for Object-Relational Mapping and defines the bridge between python classes and objects and the database. To perform Create-Read-Update-Delete (CRUD) operations we use the interfaces defined in `backend/src/app/core/data/crud`. To transfer entities between the frontend and the backend (and also often internally in the backend) we make use the DTOs (Data Transfer Objects) based on `pydantic`, which are located in `backend/src/app/core/data/dto`.

### How to extend the Data Model

In this guide, you will learn all steps necessary to extend the DWTS Data Model.

**Please always have a look at implementations of other existing entities for examples and coding/naming conventions!**

#### Step 1: Define the ORM
To define the ORM, first create a new file in `backend/src/app/core/data/orm`. For examples and further help, have a look at other files defined in this directory and the `sqlalchemy` documentation.

If you need an ObjectHandle (basically a pointer) for that entity (e.g. to enable Memos for that entity), you also have to extend the ObjectHandleORM accordingly.

#### Step 2: Register the ORM
To register the ORM import the class in the SQLService (`backend/src/app/core/data/db/sql_service.py`). After this step, when you restart the application, `sqlalchemy` automatically creates a table as defined by the ORM.

⚠️ Note that we currently do not support DB migrations, which can lead to problems when extending the DM with an old, i.e., not fresh, database. In a future version, when `alembic` DB migrations are supported, we will update this guide!

#### Step 3: Define the DTOs
To define the DTOs, first, create a new file in `backend/src/app/core/data/dto` with the same filename as the ORM file. In that file, add the DTOs as separate classes that inherit from each other (if possible).

#### Step 4: Implement CRUD
To implement the CRUD object, first, create a new file in `backend/src/app/core/data/crud` with the same filename as the ORM and DTO file. In that file, create a CRUD class that inherits from `CRUDBase` with the DTOs from the previous step. This already provides basic CRUD operations. If you need to customize or add operations, implement the respective methods in this class.


# Frontend Guide

## Intro and Structure

The frontend is written in TypeScript using [React](https://reactjs.org/), bootstrapped with [Create React App](https://create-react-app.dev/). Itis organized in directories each responsible for different tasks.

* `frontend/src/api` -> custom [TanStack Query](https://tanstack.com/query/latest) hooks to communicate with the backend via the automatically generated API client in `openapi`.
* `frontend/src/components` -> reusable UI components
* `frontend/src/features` -> components that implement logic and access the API to build a feature. These features are used across the app and are not specific to a certain route.
* `frontend/src/layouts` -> different page layouts used by the routing library. 
* `frontend/src/plugins` -> configuration files to customize the behavior of various plugins.
* `frontend/src/router` -> configuration of the [React Router](https://reactrouter.com/en/main).
* `frontend/src/store` -> configuration of the global store - [Redux Toolkit](https://redux-toolkit.js.org/).
* `frontend/src/view` -> the main directory of the app. Every subfolder corresponds to a route. All features specific only to the corresponding route are implemented here.


## Development Setup

### Requirements
* Linux machine with Nvidia GPU
* Docker
* Node v18

### Step-by-step instructions
1. Clone this repository `git clone https://github.com/uhh-lt/dwts.git`
2. Install dependencies with npm `cd frontend && npm install -f && npm run prepare`
3. Configure and start the docker containers. In the `docker` directory, you will find a `.env` file to configure various settings. Note down the values of `API_PORT` and `CONTENT_SERVER_EXPOSED`, which you will need later. Also, please note `DWISE_BACKEND_CONFIG`, which links to `backend/src/configs/default.yaml` per default. There, you can make additional adjustments like specifying whether certain services should run on CPU (cpu) or GPU (cuda). Next, run the script `./setup-folders.sh` to automatically create directories for storing and caching ML models as well as uploaded documents. Finally, run `docker compose up -d` to start all docker containers. Use `docker compose -f docker-compose-dev.yml ps` to check that all containers are running.
4. Configure and start the frontend. In `frontend/.env.development`, configure `REACT_APP_SERVER` and `REACT_APP_CONTENT` with the values from the previous step (`API_PORT` and `CONTENT_SERVER_EXPOSED`). Finally, run `npm run start` to start the frontend. Check `http://localhost:3000` that everything is working.

## Docker (Containerization)
When deploying the frontend, the React code is first bundled and then served via an NGINX web server. 
In production mode, the NGINX web server also acts as a reverse proxy for communication with the backend.
`frontend/.env.production/` is configured to make the backend api available at `/api` and the content server available at `/content`.
The matching configuration of the NGINX web server is located at `/docker/nginx.conf`.

1. Build docker container: `docker build -f Dockerfile -t uhhlt/dwts_frontend:latest .`
2. (optional) Push docker container: `docker push uhhlt/dwts_frontend:latest`

## Communication with the backend

The backend uses FastAPI to serve an accessible API that follows the OpenAPI standard.
We consume this API by automatically generating an OpenAPI client with [OpenAPI Typescript Codegen](https://github.com/ferdikoomen/openapi-typescript-codegen) and build hooks around that with [TanStack Query](https://tanstack.com/query/latest), that can be conveniently used in all components.

In case the backend is updated and offers new API endpoints, the following steps must be performed to make them available in the frontend:
1. Download the new OpenAPI specification of the backend. Run `npm run update-api`. You probably have to set the correct backend API_PORT in `frontend/package.json` scripts > update-api for this to work.
2. Generate the new client. Run `npm run generate-dev`. This command deletes everything in `frontend/src/api/openapi`, generates new code, and formats it with prettier. 
3. Implement a new Hook in `frontend/src/api`.

# Deployment
Docker-compose is used to orchestrate the frontend, API, celery workers databases and other services that are used in the D-WISE Tool Suite.

1. Configure ports and credentials in `/docker/.env`
2. (optional) Note the environment variable `DWISE_BACKEND_CONFIG`, which links to `backend/src/configs/default_localhost_dev.yaml` per default, additional adjustments can be made.
3. Set-up the folder structure with `sh /docker/setup-folders.sh`. This script creates `models_cache` for storing various ML models, `spacy_models` for storing various spaCy models for different languages, `backend_repo` for storing uploaded documents and `tika` that stores Java executables for Apache TIKA.
4. Deploy the application with `docker compose up -d`. Check with `docker compose ps` that all containers are running.