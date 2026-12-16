# Weekly progress

I completed the project in a compressed window from 14 to 16 December 2026, so these notes are grouped by day instead of by calendar week.

## 14 December: environment and repository

- Set up an Ubuntu virtual machine on my Mac and installed Docker, git, CMake and shellcheck.
- Created the GitHub repository with my school email, plus the `main` and `develop` branches, and an initial LICENSE.
- Set up SSH access from my Mac to the virtual machine.

## 15 December: plan, Docker and Bash

- Created the milestone, the 10 issues and the public project board.
- Wrote the Dockerfile, `.env.example`, `start.sh`, the `./sis` wrapper, and then `stop.sh`, `reset.sh` and `status.sh`.
- Fixed a build failure caused by the virtual machine clock being behind.
- Worked only through feature branches and pull requests.

## 16 December: application, tests, CI, release and documentation

- Added input validation, logging, the PostgreSQL layer and the four CRUD commands, with transactions.
- Added 15 tests (7 unit and 8 integration, including a rollback test) and `push.sh`.
- Added the GitHub Actions workflow and got a green run.
- Wrote README, INSTALL and MANUAL, tagged release v1.0, and pushed `aminakone/sis-project-app` to Docker Hub with the tags `v1.0` and `latest`.
- Wrote this wiki, the slides and the demo script.

## What I would do next

- Publish a multi-architecture image (amd64 and arm64).
- Move the database password to Docker secrets.
- Add pagination to the list command.
