# Deployment
Docker-compose is used to orchestrate the frontend, API, celery workers databases and other services that are used in the Discourse Analysis Tool Suite.

1. Set up environment variables: `./bin/setup-envs.sh --project_name dats --port_prefix 101` ports and credentials in `/docker/.env`
    1. Check the automatically created file in `docker/.env` and make adjustments if necessary.
1. Set up the folder structure: `./bin/setup-folders.sh`. This script automatically creates all required directories.
1. Deploy the application: `docker compose up -f compose.yml -f compose.production.yml --wait`.