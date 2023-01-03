# Intro

Here you can find a collection of guides on how to collaborate to the D-WISE Tool Suite as a developer.

The DWTS is developed as a client-server application and gets deployed via docker-compose. Since backend and frontend development is very different, this guide is further separated.

# Backend Guide

## Intro and Structure

The backend is written in python and is organized in directories each responsible for different tasks.

* `backend/src/api` -> REST API endpoints consumed by the frontend (or other clients)
* `backend/src/app/core` -> core backend logic such as the data model, internal service modules, search and analysis functionality
* `backend/src/app/docprepro` -> document preprocessing logic
* `backend/src/test` -> unit, integration, and e2e tests 
* `backend/src/configs` -> configuration files to customize the backend behavior _(handle with care!)_

## Data Model

The Data Model (DM) (located at `backend/src/app/core/data/`) is the core of the DWTS and represents all it's entities. The DM is based on [sqlalchemy](https://www.sqlalchemy.org/) and [pydantic](https://docs.pydantic.dev/). Although sqlalchemy is (mostly) database agnostic, the intended DB for the DWTS DM is [postgres](https://www.postgresql.org/).

The entities (i.e. database tables) are based on `sqlalchemy` and are located in `backend/src/app/core/data/orm` -- ORM stands for Object-Relational Mapping and defines the bridge between python classes and objects and the database. To perform Create-Read-Update-Delete (CRUD) operations we use the interfaces defined in `backend/src/app/core/data/crud`. To transfer entities between the frontend and the backend (and also often internally in the backend) we make use the DTOs (Data Transfer Objects) based on `pydantic`, which are located in `backend/src/app/core/data/dto`.

### How to extend the Data Model

In this guide you will learn all steps necessary to extend the DWTS Data Model.

**Please always have a look at implementations of other existing entities for examples and coding/naming conventions!**

#### Step 1: Define the ORM
To define the ORM, first create a new file in `backend/src/app/core/data/orm`. For examples and further help, have a look at other files defined in this directory and the `sqlalchemy` documentation.

If you need an ObjectHandle (basically a pointer) for that entity (e.g. to enable Memos for that entity), you also have to extend the ObjectHandleORM accordingly.

#### Step 2: Register the ORM
To register the ORM import the class in the SQLService (`backend/src/app/core/data/db/sql_service.py`). After this step, when you restart the application, `sqlalchemy` automatically creates a table as defined by the ORM.

⚠️ Note that we currently do not support DB migrations, which can lead to problems when extending the DM with an old, i.e., not fresh, database. In a future version, when `alembic` DB migrations are supported, we will update this guide!

#### Step 3: Define the DTOs
To define the DTOs, first create a new file in `backend/src/app/core/data/dto` with the same filename as the ORM file. In that file, add the DTOs as separate classes that inherit from each other (if possible).

#### Step 4: Implement CRUD
To implement the CRUD object, first create a new file in `backend/src/app/core/data/crud` with the same filename as the ORM and DTO file. In that file create a CRUD class that inherits from `CRUDBase` with the DTOs from the previous step. This already provides basic CRUD operations. If you need to customize or add operations, implement the respective methods in this class.


# Frontend Guide
The frontend is written in typescript using [react](https://reactjs.org/)

# DevOps Guide
We use docker-compose to deploy the DWTS and GH Actions for CI/CD