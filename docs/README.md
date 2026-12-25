# smotra/db

Database migrations and schema for the Smotra monitoring platform.

## Repository layout

```
db/
├── prod/
│   └── migrations/          # PostgreSQL + TimescaleDB migrations (production)
├── dev/
│   └── docker-compose/      # Local development database (TimescaleDB container)
├── deployments/
│   └── docker/              # Migration runner image (go-migrate + migrations)
└── docs/                    # This documentation
```

## Database

| | |
|---|---|
| Engine | PostgreSQL + TimescaleDB |
| Migration tool | Any Postgres runner (e.g. `migrate`, `goose`, `flyway`) |
| Time-series | `check_results` and `agent_vitals` are TimescaleDB hypertables |

## Migrations

Each file is numbered and self-contained. Apply them in order.

| # | File | Contents |
|---|------|----------|
| 0001 | `0001_schema.up.sql` | Core schema: tenants, users, workspaces, tags, agents, endpoints, all triggers |
| 0002 | `0002_check_results.up.sql` | Check result tables (base + per-type); TimescaleDB hypertable on `checked_at` |
| 0003 | `0003_topology.up.sql` | Topology and topology_members tables + triggers |
| 0004 | `0004_agent_vitals.up.sql` | Agent vitals time-series; TimescaleDB hypertable on `reported_at` |
| 0005 | `0005_sessions.up.sql` | OAuth2 pending states and session management |

### Running migrations (PostgreSQL + TimescaleDB)

TimescaleDB must be installed on the server **and the extension enabled in the target database before running any migration**. Enabling it is an infrastructure concern; the migrations do not create it (0002 and 0004 fail without it). Run once as a superuser (or a role allowed to create the extension), and again if you re-create the database:

```sql
CREATE EXTENSION IF NOT EXISTS timescaledb;
```

**Option A — psql CLI**

```sh
psql $DATABASE_URL -f prod/migrations/0001_schema.up.sql
psql $DATABASE_URL -f prod/migrations/0002_check_results.up.sql
psql $DATABASE_URL -f prod/migrations/0003_topology.up.sql
psql $DATABASE_URL -f prod/migrations/0004_agent_vitals.up.sql
psql $DATABASE_URL -f prod/migrations/0005_sessions.up.sql
```

**Option B — [golang-migrate](https://github.com/golang-migrate/migrate)**

```sh
migrate -path prod/migrations -database "$DATABASE_URL" up
```

Roll back all applied migrations:

```sh
migrate -path prod/migrations -database "$DATABASE_URL" down
```

Apply or roll back a specific number of steps:

```sh
migrate -path prod/migrations -database "$DATABASE_URL" up 2
migrate -path prod/migrations -database "$DATABASE_URL" down 1
```

> **Note:** golang-migrate requires paired `*.up.sql` / `*.down.sql` files. Every migration in this repo has both.

## Local development (Docker Compose)

`dev/docker-compose/docker-compose.yaml` starts a throwaway TimescaleDB (PostgreSQL 16) for development. **Do not use it for production.**

| | |
|---|---|
| Image | `timescale/timescaledb:latest-pg16` |
| Host / port | `localhost:5432` |
| User / password | `app_user` / `app_password` |
| Database | `app_db` |

The `timescaledb` extension is enabled in `app_db` by the TimescaleDB image itself, so no extra setup is needed. Data is not persisted by default (the `pg_ts_data` volume mount is commented out), so `docker compose down` resets the database. To keep data between runs, uncomment the `volumes` lines under `db` and declare `pg_ts_data` under a top-level `volumes:` key.

### Start the database

```sh
cd dev/docker-compose
docker compose up -d db
```

### Apply migrations with go-migrate

Dev connection string:

```
postgresql://app_user:app_password@localhost:5432/app_db?sslmode=disable
```

**Option 1 — `migrate` service in the compose file (no local install)**

Builds the migration image from [deployments/docker/Dockerfile](../deployments/docker/Dockerfile) (go-migrate + `prod/migrations`) and runs `up` against the `app_db` database on the compose network:

```sh
cd dev/docker-compose
docker compose run --rm --build migrate
```

The runner script only supports `up`. Use Option 2 for `down`, `goto`, `force`, etc.

**Option 2 — local `migrate` CLI** (from the repo root)

```sh
export DEV_DATABASE_URL="postgresql://app_user:app_password@localhost:5432/app_db?sslmode=disable"

migrate -path prod/migrations -database "$DEV_DATABASE_URL" up
migrate -path prod/migrations -database "$DEV_DATABASE_URL" down 1
migrate -path prod/migrations -database "$DEV_DATABASE_URL" version
```

**Option 3 — go-migrate Docker image, without installing anything**

```sh
docker run --rm --network host \
  -v "$PWD/prod/migrations:/migrations:ro" \
  migrate/migrate:latest \
  -path /migrations \
  -database "postgresql://app_user:app_password@localhost:5432/app_db?sslmode=disable" \
  up
```

### Reset the dev database

```sh
cd dev/docker-compose
docker compose down -v   # removes the container and any volumes
docker compose up -d db
```

Then re-apply the migrations. If a migration fails midway, go-migrate marks the database *dirty*; fix the cause, then run `migrate ... force <version>` or reset the database.

## Key concepts

### Multi-tenancy

Every piece of data is anchored to a `tenant`. Tenants are subdivided into `workspaces` (e.g. business units or teams). Tags, agents, endpoints and topologies are all workspace-scoped.

### Agent claiming

Agents self-register into `agent_claims` with a short-lived claim token. A user claims the agent via the UI, which moves it into the `agents` table and delivers an API key. The claim row is deleted once the key is delivered.

### Config versioning

`agents.config_version_desired` is incremented automatically by triggers whenever anything the agent cares about changes (its own fields, its tags, the endpoints in its workspace, the topologies it participates in). Agents poll for config using this version as an ETag equivalent. `agents.config_version_current` is the version the agent last reported in a heartbeat; a lower value than `config_version_desired` indicates config drift.

### Monitoring topology

A `topology` defines *which* agents monitor *which* endpoints using tag-based membership (`topology_members`). Three types are supported:

- **full-mesh** — every monitor-tagged agent pings every target-tagged endpoint
- **hub-and-spoke** — monitor agents ping target endpoints (one-directional)
- **one-way** — explicit source → destination, same semantics as hub-and-spoke

### Check results

Results are normalised: `check_results` holds the common fields; each check type has its own child table (`check_results_ping`, `check_results_http_get`, etc.). In production the base table is a TimescaleDB hypertable, so child tables do **not** carry a foreign key back to it (TimescaleDB limitation — enforced at the application layer instead).

### Agent vitals

Periodic host-resource snapshots (CPU, memory, uptime, check counters). Stored as a TimescaleDB hypertable in production. Suggested policies (tune to requirements):

```sql
SELECT add_retention_policy('agent_vitals', INTERVAL '30 days');
SELECT add_compression_policy('agent_vitals', INTERVAL '7 days');
```

### Sessions

Sessions are opaque-token based. The plaintext token is never stored — only its SHA-256 hash. Sessions have a sliding 7-day window capped by a hard 90-day expiry. IDP tokens are stored server-side and refreshed transparently.

## Further reading

- [Schema reference](schema.md) — full table/column reference with ER diagram
