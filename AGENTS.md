# AGENTS.md

## Cursor Cloud specific instructions

This repo is the TechTrain "Python Backend Railway (初級編)" training project: a FastAPI + MySQL
TODO REST API built up across "stations" (`tests/test_station01.py` … `test_station18.py`).
See `README.md`, `docker-compose.yml`, `pyproject.toml`, and `alembic.ini` for the standard commands.

### Services (run via `docker compose`)
- **app** — FastAPI (Uvicorn dev server) on port **18008**, command `fastapi dev main.py`.
- **db** — MySQL 8 on host port **23306** (→ container 3306). `initdb.d/init.sql` creates the
  `python_be_syokyu` (app) and `python_be_syokyu_test` (pytest) databases + the `dev`/`dev` user.
- **adminer** — DB web UI on port **38080** (optional; log in with Server `db`, user `dev`, pass `dev`).

### Per-session startup
Docker is used but the daemon is **not** auto-started (no systemd). `/etc/docker/daemon.json` is already
configured for this VM (`fuse-overlayfs`, `containerd-snapshotter: false`) and `iptables` is set to legacy.
1. Create the env file (required — `docker-compose.yml` reads `${DB_USER}`/`${DB_PASS}`/`${DB_NAME}`/`${DB_HOST}`
   from it, and `.env` is gitignored so it may be absent on a fresh checkout): `cp -n .env.sample .env`.
2. Start the daemon: `sudo dockerd` (run it in a background/tmux session; it must stay running).
3. Bring up the stack from the repo root: `sudo docker compose up -d` (all `docker`/`compose`
   commands need `sudo` here — the `ubuntu` user is not in the `docker` group). The DB credentials
   (`dev`/`dev`) and DB names come from `.env` and are injected into the containers, so the
   `exec` commands below are self-contained and need no manual `export`.
4. Apply migrations **before running tests** (conftest does not create tables). `alembic.ini` lives at
   the mounted repo root, but the container WORKDIR is `.../app`, so pass `-w`:
   - `sudo docker compose exec -w /opt/python-be-syokyu-app app alembic upgrade head`
   - test DB: `sudo docker compose exec -w /opt/python-be-syokyu-app -e DB_NAME=python_be_syokyu_test app alembic upgrade head`

### Test / lint / run (inside the app container)
- Run app: it's already the container command (`fastapi dev`); reachable at `http://localhost:18008`.
- Tests: `sudo docker compose exec -w /opt/python-be-syokyu-app app pytest`.
  **Baseline is ~14 passed / 27 failed** — expected: stations 02–18 endpoints are intentionally
  unimplemented until the learner builds them. `pyproject.toml` `[tool.pytest_env]` forces
  `DB_NAME=python_be_syokyu_test` for pytest.
- Lint: `ruff` is NOT a project dependency (it's a VSCode extension). Run it from the host `.venv`
  (created by the update script): `.venv/bin/ruff check .`. Baseline reports pre-existing findings.

### Egress caveats (important in Cursor Cloud)
- **Docker Hub image blobs (AWS S3) and `deb.debian.org` are blocked** unless explicitly allowlisted,
  and allowlist changes only apply to **freshly booted** sessions. If `docker compose build` fails with
  `connection reset` (image pull) or `404 ... Release file` (apt), use the reliable fallback:
  pull the bases from **AWS ECR Public** (not blocked) and tag them to the Hub names the Dockerfiles
  expect, so the build/up uses them locally:
  - `docker pull public.ecr.aws/docker/library/python:3.12-slim-bullseye && docker tag ... python:3.12-slim-bullseye`
  - `docker pull public.ecr.aws/docker/library/mysql:8 && docker tag ... mysql:8`
  - `docker pull public.ecr.aws/docker/library/adminer:latest && docker tag ... adminer:latest`
- The `app` Dockerfile's `apt-get install gcc libmariadb-dev` step needs `deb.debian.org`. Those build
  tools are **not actually required** (all Python deps ship manylinux wheels); they only matter for the
  unmodified `docker compose build`, which needs `deb.debian.org` reachable.
- **Swagger UI at `/docs` renders blank** — it loads `swagger-ui-dist` from `cdn.jsdelivr.net`, which is
  egress-blocked. Exercise the API with `curl` or inspect `/openapi.json` (served locally) instead.

### `fastapi dev` / fastapi-cli note
`fastapi==0.111.0` leaves `fastapi-cli` unpinned; newer releases (e.g. 0.0.28) ship an empty
`console_scripts`, so the `fastapi` command disappears and the compose `command: fastapi dev` fails
with `executable file not found`. `infra/docker/app/requirements/dev.txt` therefore pins
`fastapi-cli==0.0.5`. (If ever running natively without that pin, use
`.venv/bin/uvicorn app.main:app --reload --port 18008 --host 0.0.0.0` instead.)
