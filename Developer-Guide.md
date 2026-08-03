# Intro

The Discourse Analysis Tool Suite (DATS) is developed as a client-server application and gets deployed via docker-compose. Since backend and frontend development are very different, this guide is split into two.

The setup described here uses docker-compose to run auxiliary software like PostgreSQL, Redis, etc., while running the backend and/or frontend outside of docker in a development environment.

# Setting up the developer environment

You will need a Linux machine with [Docker](https://www.docker.com/), optimally with [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) for GPU support.
Other operating systems are not supported!

1. Install VSCode for development. We curated a list of required extensions for developing DATS and wrote several launch configurations to support development.

1. Clone this repository `git clone git@github.com:uhh-lt/dats.git`

1. Install the recommended VSCode plugins. Once you open the dats folder, a pop-up asks if the recommended extensions should be installed automatically. Answer with yes.

1. Install Python environment. We use uv to manage Python dependencies.
   1. See uv install instructions [here](https://docs.astral.sh/uv/getting-started/installation/). We use these commands `curl -LsSf https://astral.sh/uv/install.sh | sh`. Ensure you install uv in your home directory (`cd ~`). Test if uv is working with `uv`. After installation, restarting the terminal is required; otherwise, the new `uv` command is not recognized.
   1. Install Python: `uv python install 3.11`
   1. Install the environment: First, navigate to the backend with `cd backend`, then install the dats environment with `uv sync`
   1. Activate the environment with `source .venv/bin/activate`
   1. Set the newly created Python environment as the Python Interpreter in VS Code. Use the shortcut CTRL/CMD + SHIFT + P and type Select Interpreter. From the dropdown, select the uv .venv environment.

1. Install the Node.js environment. We use node version manager (nvm)
   1. See the nvm install instructions [here](https://github.com/nvm-sh/nvm). We use these commands `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash`. Make sure you install nvm in your home directory (`cd ~`). After installation, restarting the terminal is required; otherwise, the new `nvm` command is not recognized.
   1. Install Node 20.17.0: `nvm install 20.17.0`
   1. Install the environment: First, navigate to the frontend with `cd frontend`, then install the dependencies with `npm install`

1. Install pre-commit. We use pre-commit for automatic code linting for the backend. (Prettier is used for the frontend).
   1. Install the pre-commit dependency with `uv pip install pre-commit`.
   1. Initialize pre-commit with `pre-commit install`

1. Set up the folders. Run `./bin/setup-folders.sh --development` to automatically create folders in the /docker/ directory. These folders are required for various docker services.

1. Set up the environment files. We use `env.example` files in the backend, frontend, and docker directories to configure various settings, including, for example, port mappings, user IDs, or the project name. To ease the process, we provide a simple script: `./bin/setup-envs.sh --project_name <user_name>-dats --port_prefix <3 digits>`. Please adjust the port_prefix accordingly and take care to prevent conflicts with other services running on your machine. 

<details>
<summary>Setup on ltdwise</summary>
This is for development on the HCDS ltdwise server. Run the following commands to automatically point the environment variables to our hosted services (vLLM, Ray, Docling):

```sh
sed -i 's/^LLM_PROVIDER_HOST=.*/LLM_PROVIDER_HOST=hcdsgpu2.informatik.uni-hamburg.de/' backend/.env docker/.env
sed -i 's/^LLM_PROVIDER_PORT=.*/LLM_PROVIDER_PORT=1111/' backend/.env docker/.env
sed -i 's/^EMB_PROVIDER_HOST=.*/EMB_PROVIDER_HOST=ltdwise.informatik.uni-hamburg.de/' backend/.env docker/.env
sed -i 's/^EMB_PROVIDER_PORT=.*/EMB_PROVIDER_PORT=10137/' backend/.env docker/.env
sed -i 's/^RAY_HOST=.*/RAY_HOST=ltdwise.informatik.uni-hamburg.de/' backend/.env docker/.env
sed -i 's/^RAY_PORT=.*/RAY_PORT=10130/' backend/.env docker/.env
sed -i 's/^DOCLING_HOST=.*/DOCLING_HOST=ltdwise.informatik.uni-hamburg.de/' backend/.env docker/.env
sed -i 's/^DOCLING_PORT=.*/DOCLING_PORT=10139/' backend/.env docker/.env
```
</details>

Done! Now you have everything installed to get started with DATS development.

# Updating the developer environment
DATS is still under development, and hence the configuration and developer environment may change frequently. This is a step-by-step guide on how to update the developer environment after a new DATS release:

1. Stop Docker containers: `cd docker` then `docker compose down`
2. Update the environment variables: `./bin/setup-envs.sh --project_name <user_name>-dats --port_prefix <3 digits>`
2. Update the required folders: `./bin/setup-folders.sh --development`. Check the script to see which folders are created and delete unnecessary ones.
3. (optional) Update backend .env file (`/backend/.env`): change vLLM, Ray, and Docling Port to use server-wide (global) containers. (See 'Setup on ltdwise above)
4. Change Docker .env file (`/docker/.env`). For development, we want to start rq, backend, and frontend ourselves, so remove rq, backend, and frontend from the `COMPOSE_PROFILES` variable.
5. Start Docker containers: `cd docker` then `docker compose up -d`
6. Start the backend with the play button in VSCode
7. Start the frontend: `cd frontend` then `npm run dev` (It may be necessary to install additional dependencies with `npm install`)
8. Forward ports. For example, if your prefix is 123, forward 12300 (frontend), 12320 (backend), and 12321 (content)
9. Visit https://localhost:12300

# Docker Guide
We start with setting up the services running inside Docker containers:

1. Configure the Docker containers. The `.env` file was created automatically with the previously executed `setup-envs.sh` script. You can check that file and make adjustments.
    1. Adjust `COMPOSE_PROFILES` to change which services will be started. For development, we recommend removing the backend and frontend from this list. We won't need it because we will start the backend and frontend ourselves outside of Docker.
1. Run the script `./setup-folders.sh` to automatically create directories for storing and caching ML models as well as uploaded documents. 
1. Run `docker compose up -d` to start all Docker containers. Use `docker compose ps` to check that all containers are running. On the first start, this will take quite a while, as the container will download some large AI models.

## Resetting docker services

For a full, complete restart of the Docker containers, we recommend the following procedure:

1. `docker compose down -v` - Stop all containers and remove the volumes.
1. `rm -r backend_repo` - Remove all uploaded user data
1. `../bin/setup-folders.sh` - Create the backend_repo folder again
1. `docker compose pull` - Download the latest Docker containers of DATS
1. `docker compose up -d` - Restart all Docker containers

# Backend Guide

## Intro and Structure

The backend is written in Python and is organized in directories, each responsible for different tasks.

* `backend/src/api` -> REST API endpoints consumed by the frontend (or other clients)
* `backend/src/app/core` -> core backend logic such as the data model, internal service modules, search and analysis functionality
* `backend/src/app/docprepro` -> document preprocessing logic
* `backend/src/test` -> unit, integration, and e2e tests 
* `backend/src/configs` -> configuration files to customize the backend behavior _(handle with care!)_

## Development setup
1. Configure the backend. The `.env` file was created automatically with the previously executed `setup-envs.sh` script. You can check that file and make adjustments.
1. In VS Code, navigate to 'Run and Debug' and launch 'backend'. 

## Building for Production With Docker
This section describes deploying the backend API to production.

One container is built for the backend-api and the celery-background-jobs-worker, as they share the same dependencies.
The startup command (entrypoint) decides if the container is serving the API or running as a worker.
The different entrypoints can be found at `backend/src/*_entrypoint.sh`, where every script corresponds to precisely one worker type.
The backend source code is copied into the container, and so are the config files in `backend/src/configs`, which can be altered to configure various settings.

1. Build Docker container: `docker build -f Dockerfile -t uhhlt/dats_backend:{version}`
1. Push Docker container: `docker push uhhlt/dats_backend:{version}`

## Data Model

The Data Model (DM) (located at `backend/src/app/core/data/`) is the core of the DATS and represents all its entities. The DM is based on [sqlalchemy](https://www.sqlalchemy.org/) and [pydantic](https://docs.pydantic.dev/). Although SQLAlchemy is (mostly) database agnostic, the intended database for the DATS DM is [PostgreSQL](https://www.postgresql.org/).

The entities (i.e., database tables) are based on `sqlalchemy` and are located in `backend/src/app/core/data/orm` -- ORM stands for Object-Relational Mapping and defines the bridge between Python classes and objects and the database. To perform Create-Read-Update-Delete (CRUD) operations, we use the interfaces defined in `backend/src/app/core/data/crud`. To transfer entities between the frontend and the backend (and also often internally in the backend), we use' pydantic'-based DTOs (Data Transfer Objects) located in `backend/src/app/core/data/dto`. [ER Diagram of DATS SQL Database
](https://github.com/uhh-lt/dats/wiki/Data-Model)

### How to extend the Data Model

In this guide, you will learn all steps necessary to extend the DATS Data Model.

**Please always have a look at implementations of other existing entities for examples and coding/naming conventions!**

#### Step 1: Define the ORM
To define the ORM, first create a new file in `backend/src/app/core/data/orm`. For examples and further help, have a look at other files defined in this directory and the `sqlalchemy` documentation.

If you need an ObjectHandle (basically a pointer) for that entity (e.g. to enable Memos for that entity), you also have to extend the ObjectHandleORM accordingly.

#### Step 2: Register the ORM and create a migration
To register the ORM, import the class in the `import_all_orms` module (`backend/src/app/core/data/db/import_all_orms.py`). Then tell alembic to look at that file and generate a migration for models that are not present in the database yet. In VSCODE, navigate to 
```sh
alembic revision --autogenerate -m "short description"
```

#### Step 3: Define the DTOs
To define the DTOs, first, create a new file in `backend/src/app/core/data/dto` with the same filename as the ORM file. In that file, add the DTOs as separate classes that inherit from each other (if possible).

#### Step 4: Implement CRUD
To implement the CRUD object, first, create a new file in `backend/src/app/core/data/crud` with the same filename as the ORM and DTO file. In that file, create a CRUD class that inherits from `CRUDBase` with the DTOs from the previous step. This already provides basic CRUD operations. If you need to customize or add operations, implement the respective methods in this class.


# Frontend Guide

## Intro and Structure

The frontend is written in TypeScript using [React](https://reactjs.org/) and [Vite](https://vite.dev/). It is organized in directories each responsible for different tasks.

* `frontend/src/api` -> custom [TanStack Query](https://tanstack.com/query/latest) hooks to communicate with the backend via the automatically generated API client in `openapi`.
* `frontend/src/components` -> reusable UI components
* `frontend/src/features` -> components that implement logic and access the API to build a feature. These features are used across the app and are not specific to a certain route.
* `frontend/src/layouts` -> different page layouts used by the routing library. 
* `frontend/src/plugins` -> configuration files to customize the behavior of various plugins.
* `frontend/src/router` -> configuration of the [React Router](https://reactrouter.com/en/main).
* `frontend/src/store` -> configuration of the global store - [Redux Toolkit](https://redux-toolkit.js.org/).
* `frontend/src/view` -> the main directory of the app. Every subfolder corresponds to a route. All features specific only to the corresponding route are implemented here.


## Development Setup

1. Configure the frontend. The `.env` file was created automatically with the previously executed `setup-envs.sh` script. You can check that file and make adjustments.
1. Run `npm run dev` to start the frontend. Check `https://localhost:{PORT}` to see if everything is working.
1. Run `npm run tsc-watch` to watch for errors during development. Run this command in a separate terminal.

## Build for Production With Docker
When deploying the frontend, the React code is first bundled and then served via an NGINX web server. 
In production mode, the NGINX web server also acts as a reverse proxy for communication with the backend.
`frontend/.env.production/` is configured to make the backend api available at `/api` and the content server available at `/content`.
The matching configuration of the NGINX web server is located at `/docker/nginx.conf`.

1. Build docker container: `docker build -f Dockerfile -t uhhlt/dats_frontend:{version} .`
1. (optional) Push docker container: `docker push uhhlt/dats_frontend:{version}`

## Communication with the backend

The backend uses FastAPI to serve an accessible API that follows the OpenAPI standard.
We consume this API by automatically generating an OpenAPI client with [OpenAPI Typescript Codegen](https://github.com/ferdikoomen/openapi-typescript-codegen) and build hooks around that with [TanStack Query](https://tanstack.com/query/latest), that can be conveniently used in all components.

In case the backend is updated and offers new API endpoints, the following steps must be performed to make them available in the frontend:
1. `npm run update-api` - download the new OpenAPI specification of the backend.
1. `npm run generate-api` - generate the new client.  This command deletes everything in `frontend/src/api/openapi`, generates new code, and formats it with prettier. 
1. `npm run dev` - start the frontend again.
1. Implement a new Hook in `frontend/src/api`.

# Versioning
We use Semantic Versioning as explained below:

> Given a version number MAJOR.MINOR.PATCH, increment the:

> 1. MAJOR version when you make incompatible API changes
> 2. MINOR version when you add functionality in a backward compatible manner
> 3. PATCH version when you make backward compatible bug fixes

> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

For reference, see [https://semver.org/](https://semver.org/).

## Releasing a New Version

In the root of the repository, run:
```sh
bin/release.sh 1.0.3
```

This will update all necessary files, create a commit and matching tag, and push it. The GitHub action will then take care of building containers and creating a GitHub release.