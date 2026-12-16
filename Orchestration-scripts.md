# Orchestration scripts (15 Dec 2026)

No Docker Compose. Everything is plain Bash with `set -euo pipefail` and a `trap`.

| Script | Behaviour |
|---|---|
| start.sh | Creates network and volume if missing, starts PostgreSQL, waits with pg_isready, builds the app image, runs the app container |
| stop.sh | Removes containers and network, keeps the data volume |
| reset.sh | Removes containers, network and the data volume |
| status.sh | Shows containers, network and volume state |
| push.sh | Builds, tags and pushes the image to Docker Hub |
| test.sh | Runs the unit and integration tests inside the app container |

## Idempotency
Running `start.sh` twice reuses the existing network, volume and database container. The second run reports that PostgreSQL is already running and rebuilds from cache.

## Readiness
`pg_isready -h 127.0.0.1` is used because the postgres image starts a temporary server during first-time initialisation. Checking the TCP address waits for the real server.
