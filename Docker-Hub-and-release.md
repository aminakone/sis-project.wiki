# Docker Hub and release (16 Dec 2026)

- Image: https://hub.docker.com/r/aminakone/sis-project-app
- Tags: `v1.0` and `latest`, public
- CI: GitHub Actions runs shellcheck, then starts the system with `start.sh` and runs the tests
- Release: tag `v1.0` on `main` and a published GitHub release

## Use the image

    docker pull aminakone/sis-project-app:v1.0

The application container needs PostgreSQL on the same network. `./scripts/start.sh` in the repository sets up both.
