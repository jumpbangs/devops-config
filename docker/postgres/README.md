
# Postgres Stack
The following configuration is to create and deploy with postgres 16 and adminer as the UI interface
for given postgres.

The container name for postgres is `postgres_container` and adminer is `adminer_container`. The following
database is mounted to a docker volume which is labelled `postgres_data`.

To start/deploy postgres stack:
```bash
docker compose up -d --build
```

To access adminer UI, open the following url: `http://localhost:8080`.
