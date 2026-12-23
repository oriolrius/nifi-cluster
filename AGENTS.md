# Multi-Cluster Apache NiFi Platform

## What This Is

A multi-cluster Apache NiFi deployment platform with automated provisioning, shared PKI, and unified CLI management. Each cluster runs N NiFi nodes + N ZooKeeper nodes in Docker, with TLS/SSL and Site-to-Site support between clusters.

## Architecture

- **NiFi clusters**: Each cluster has N NiFi nodes + N ZooKeeper nodes in isolated Docker networks
- **Shared CA**: Single Certificate Authority (`certs/ca/`) signs all node certificates across all clusters, enabling mutual TLS for inter-cluster Site-to-Site
- **Docker Compose**: One generated `docker-compose-<cluster>.yml` per cluster at project root
- **Host bind mounts**: All data on host filesystem (no Docker volumes)
- **Domain**: Configurable FQDN via `DOMAIN` in `.env` (currently `ymbihq.local`)

## Directory Layout

```
nifi-cluster/
├── cluster                          # Unified CLI entry point (bash)
├── lib/                             # Core scripts
│   ├── cluster-utils.sh             # Shared functions (colors, port calc, status)
│   ├── create-cluster.sh            # Orchestrates: volumes + certs + configs + compose
│   ├── delete-cluster.sh            # Safe deletion (preserves shared CA)
│   ├── generate-docker-compose.sh   # Generates docker-compose-<cluster>.yml
│   ├── check-cluster.sh             # Node status checking
│   ├── validate.sh                  # Pre-deployment validation (31 checks)
│   └── test.sh                      # Runtime test suite (32 tests)
├── certs/
│   ├── ca/                          # Shared CA (ca-key.pem, ca-cert.pem, truststore.p12)
│   ├── generate-certs.sh            # PKI generation (creates CA if missing, signs node certs)
│   └── setup-nifi-conf.sh
├── conf/
│   ├── generate-cluster-configs.sh  # Generates nifi.properties + state-management.xml per node
│   └── templates/                   # authorizers.xml, bootstrap.conf, logback.xml, etc.
├── clusters/                        # Generated cluster workspaces (gitignored)
│   └── <cluster>/
│       ├── certs/<cluster>.nifi-N/  # Node certificates (keystore.p12, truststore.p12)
│       ├── conf/<cluster>.nifi-N/   # Node config (nifi.properties, keystores, XML configs)
│       └── volumes/<cluster>.nifi-N/ # Runtime data (repos, state, logs)
├── docker-compose-<cluster>.yml     # Generated compose files (gitignored)
├── .env                             # Shared config: DOMAIN, versions, credentials, JVM heap
├── .env.example                     # Template with pinned versions
├── backlog/                         # Task management (backlog CLI)
│   ├── config.yml
│   ├── tasks/                       # Task files (task-001 through task-020)
│   └── docs/                        # Architecture decision documents
└── .claude/
    └── agents/project-manager-backlog.md
```

## Cluster CLI (`./cluster`)

All operations go through the unified CLI. Source: `cluster` (root) + `lib/` scripts.

```bash
# Lifecycle
./cluster create <name> [nodes]   # Create cluster (default 3 nodes)
./cluster start <name>            # docker compose up -d
./cluster stop <name>             # docker compose down
./cluster restart <name>          # stop + start
./cluster delete <name> [--force] # Full cleanup (preserves shared CA)

# Monitoring
./cluster status [name]           # Node status (all clusters if omitted)
./cluster wait <name> [timeout]   # Wait for "Started Application" in logs (default 180s)
./cluster list                    # List all clusters with status
./cluster info <name>             # Detailed cluster info with URLs
./cluster logs <name>             # Follow all logs

# Validation
./cluster validate <name>         # Pre-deployment config validation
./cluster test <name>             # Runtime test suite (requires running cluster)
```

## Naming & Port Convention

Cluster names: `[text][01-10]` (e.g., `cluster01`, `production05`). The two-digit suffix determines port allocation.

```
BASE_PORT = 29000 + (cluster_num * 1000)

HTTPS ports:  BASE + 443 + (node - 1)   e.g., cluster01: 30443, 30444, 30445
S2S ports:    BASE + 100 + (node - 1)   e.g., cluster01: 30100, 30101, 30102
ZK ports:     BASE + 181 + (node - 1)   e.g., cluster01: 30181, 30182, 30183
```

## Container Naming

- Service name in compose: `<cluster>-nifi-N`, `<cluster>-zookeeper-N` (dashes)
- Container name/hostname: `<cluster>.nifi-N.<DOMAIN>`, `<cluster>.zookeeper-N` (dots + FQDN for NiFi)
- Docker network: `<cluster>-network`
- Compose project: `<cluster>-nifi-cluster`

## Key Configuration Details

### .env (shared across all clusters)
- `DOMAIN=ymbihq.local` - FQDN suffix for NiFi nodes
- `NIFI_VERSION=latest` / `ZOOKEEPER_VERSION=3.9` - Docker image tags
- `NIFI_SINGLE_USER_USERNAME=admin` / `NIFI_SINGLE_USER_PASSWORD=changeme123456`
- `NIFI_JVM_HEAP_INIT=2g` / `NIFI_JVM_HEAP_MAX=2g`

### PKI / Certificates
- Shared CA at `certs/ca/` - created once, reused by all clusters
- Node certs signed by shared CA with SANs: `<cluster>.nifi-N`, `<cluster>.nifi-N.<DOMAIN>`, `localhost`
- Keystore/truststore password: `changeme123456` (hardcoded in generate-certs.sh)
- PKCS12 format (`.p12`) for both keystores and truststores
- Certs copied into `clusters/<cluster>/conf/<cluster>.nifi-N/` for container mount

### nifi.properties (generated per node)
- HTTPS on unique external port per node (e.g., 30443)
- Site-to-Site on unique port (e.g., 30100), `nifi.remote.input.host` = FQDN
- Cluster protocol port: `BASE + 82` (same for all nodes in cluster)
- ZooKeeper connect string: all ZK nodes in the cluster
- Single-user auth with `single-user-authorizer`

### Docker Compose (generated)
- Conf directory mounted as `:rw` to `/opt/nifi/nifi-current/conf`
- Volume subdirs mounted individually (content_repository, database_repository, etc.)
- ZK nodes expose port 2181 mapped to external `BASE + 181 + (node-1)`
- NiFi depends on all ZK nodes
- Uses `restart: unless-stopped`

## Creation Pipeline

`./cluster create <name>` runs `lib/create-cluster.sh` which executes 5 steps:
1. **Validate prerequisites** - Docker, required dirs, required scripts
2. **Init workspace dirs** - `clusters/<name>/volumes/` with ZK and NiFi subdirs, `chown 1000:1000`
3. **Generate certificates** - `certs/generate-certs.sh` (creates shared CA if missing, signs node certs)
4. **Generate NiFi configs** - `conf/generate-cluster-configs.sh` (nifi.properties, state-management.xml, copies templates + certs)
5. **Generate docker-compose** - `lib/generate-docker-compose.sh` (writes `docker-compose-<name>.yml` at project root)

## Deletion

`./cluster delete <name>` runs `lib/delete-cluster.sh`:
- Stops containers via `docker compose down --volumes`
- Removes compose file and `clusters/<name>/` workspace
- **Always preserves** shared CA at `certs/ca/`

## Developing & Modifying Scripts

### Script relationships
- All `lib/*.sh` scripts source `lib/cluster-utils.sh` for colors and utility functions
- `cluster-utils.sh` uses `SCRIPT_DIR` relative paths; `lib/` scripts use `"$(dirname "${BASH_SOURCE[0]}")/.."` to find project root
- `.env` is loaded by scripts that need `DOMAIN` (generate-docker-compose.sh, generate-cluster-configs.sh, generate-certs.sh, validate.sh)

### When adding a new cluster command
1. Add `cmd_<name>()` function in `cluster`
2. Add case in `main()` dispatcher
3. Implement logic in `lib/` if complex, or inline if simple

### When modifying configuration templates
- Edit files in `conf/templates/` (authorizers.xml, bootstrap.conf, logback.xml, etc.)
- These are copied verbatim during `create-cluster.sh` step 4
- `nifi.properties` and `state-management.xml` are generated (not templated)

## Gitignored Content

- `.env` (contains credentials)
- `clusters/` (all generated cluster data)
- `docker-compose-cluster*.yml` (generated compose files)
- `certs/ca/` via `shared/certs/ca/` pattern (but actual `certs/ca/` IS tracked - check `.gitignore`)
- `volumes/`, `*.nar`, `*.log`, `node_modules/`, build artifacts

## Conventions

### Commits
Project uses conventional commits (see `backlog/docs/doc-003`).

### Task Management
Uses `backlog` CLI. **Never edit task files directly.** Use `backlog task` commands.

### Shell Scripts
- `set -e` in most scripts (except test.sh which uses `set +e`)
- Color output with TTY detection (disabled when piped)
- Consistent UI with box-drawing characters for headers

## Default Access

```
NiFi UI:     https://localhost:<HTTPS_PORT>/nifi
Credentials: admin / changeme123456
```
