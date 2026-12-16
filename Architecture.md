# Architecture

Two containers on one private bridge network:

- `sis-postgres`: official `postgres:latest` image
- `sis-app`: built from this repository's multi-stage Dockerfile (Ubuntu 24.04)
- `sis-net`: private bridge network; the app reaches the database by the name `sis-postgres` on port 5432
- `sis-pgdata`: named volume holding the database files

The host talks to the app through the `./sis` wrapper (`docker exec`).
