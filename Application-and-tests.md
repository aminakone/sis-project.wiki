# Application and tests (16 Dec 2026)

## Commands
`./sis add`, `./sis list`, `./sis update` and `./sis delete`, run through a wrapper that calls `docker exec` on the app container.

## Design
- libpqxx for PostgreSQL access
- Every write runs in a transaction; any exception rolls it back
- Input is validated before the database is touched
- Exit codes: 0 success, 1 runtime or database error, 2 usage or validation error
- Operations and errors are logged with timestamps

## Tests
15 tests run with `./scripts/test.sh`: 7 unit tests (validation) and 8 integration tests (CRUD against PostgreSQL).
