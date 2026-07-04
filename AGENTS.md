# AGENTS.md

## Cursor Cloud specific instructions

This repo is the TechTrain "Python Backend Railway (初級編)" training project: a FastAPI + MySQL
TODO REST API that a learner builds up across "stations" (`tests/test_station01.py` … `test_station18.py`).
See `README.md` for the overall project description and `docker-compose.yml` / `pyproject.toml` /
`alembic.ini` for the standard commands.

### Environment model: native (not Docker) in Cursor Cloud
The project is normally run via `docker compose`, but **Docker Hub image pulls are blocked by egress**
in this environment (blob downloads from AWS S3 get `connection reset`). So the dev environment here is
set up **natively**: system Python 3.12 + a project `.venv`, and an apt-installed local MySQL 8 server.
Do not rely on `docker compose up` here.

### Services
- **MySQL 8** — apt-installed, runs as a local service. The `dev`/`dev` user and the
  `python_be_syokyu` (app) and `python_be_syokyu_test` (pytest) databases already exist
  (they mirror `infra/docker/db/initdb.d/init.sql`, which itself only runs inside the Docker `db` container).
- **FastAPI app** (Uvicorn dev server) on port `18008`.

### Per-session startup (systemd is NOT available)
- Start MySQL: `sudo service mysql start` (it is not auto-started on boot).
- **`DB_HOST` must be `127.0.0.1:3306`** when running natively. The committed `.env` / `.env.sample`
  use `db:3306`, which is only the Docker-network hostname and will NOT resolve outside `docker compose`.
- Required env vars for the app / alembic:
  `DB_USER=dev DB_PASS=dev DB_NAME=python_be_syokyu DB_HOST=127.0.0.1:3306`.

### Run / migrate / test / lint
- Migrations (must be applied before tests — `tests/conftest.py` does not create tables):
  `.venv/bin/alembic upgrade head`. Run once per database, e.g. also with `DB_NAME=python_be_syokyu_test`.
- Run the app (there is **no `fastapi` console script** installed, so use uvicorn — it is the
  equivalent of `fastapi dev`):
  `.venv/bin/uvicorn app.main:app --reload --port 18008 --host 0.0.0.0`
- Tests: `.venv/bin/pytest`. `pyproject.toml` `[tool.pytest_env]` already forces
  `DB_NAME=python_be_syokyu_test`, but you still must export `DB_USER`/`DB_PASS`/`DB_HOST`.
  **Baseline is ~14 passed / 27 failed** — that is expected: stations 02–18 endpoints are intentionally
  unimplemented until the learner builds them, so those tests fail against the base code. A healthy
  environment still runs all tests and connects to MySQL.
- Lint: `.venv/bin/ruff check .` — `ruff` is NOT in the requirements files (it is used as a VSCode
  extension); it is installed into `.venv` by the update script. Baseline reports pre-existing findings.

### Gotchas
- **Swagger UI at `/docs` renders blank** in this environment because it fetches `swagger-ui-dist`
  from `cdn.jsdelivr.net`, which is blocked by egress. Exercise the API with `curl`, or inspect
  `/openapi.json` (served locally) instead.
