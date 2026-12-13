# Quick Start

This page starts a 3-node development cluster on one machine with Docker Compose. The cluster uses fixed development passwords and a shared development certificate. Do not use it for production; see [Production Deployment](Production-Deployment) instead.

## Requirements

- Docker 24.0 or later, with Docker Compose v2.20 or later
- `make`, `curl`, `jq`, and `psql` (for the examples)
- Enough memory for three PostgreSQL containers (the Deployment Guide suggests 2 cores and 2 GB per node for development)

`make up` compiles the Linux binaries inside a builder container, so you do not need a local Rust toolchain.

## Start the cluster

```bash
git clone https://github.com/seraphico/pg-ha.git
cd pg-ha
make up                    # PostgreSQL 18 by default
# make up PG_VERSION=16    # any official postgres image tag
```

## Ports

| Node | PostgreSQL | REST API | Proxy RW | Proxy RO |
|---|---|---|---|---|
| node1 | 5432 | 8008 | 6432 | 6433 |
| node2 | 5433 | 8009 | 6434 | 6435 |
| node3 | 5434 | 8010 | 6436 | 6437 |

Raft (port 2380) is reachable only inside the Docker network.

Development credentials:
- PostgreSQL: user `postgres`, password `secret`.
- REST management endpoints: user `admin`, password `secret`.
- Health endpoints need no credentials.

## Look at the cluster

```bash
# Members, roles, replication upstream, synchronous-replication state
curl -s http://localhost:8008/cluster | jq .

# One node: role, state, timeline, WAL position, lag
curl -s http://localhost:8008/node | jq .

# 200 only on the primary, 503 elsewhere
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8008/primary
```

## Connect through the proxy

```bash
# Read-write: always reaches the current primary
psql -h localhost -p 6432 -U postgres -c 'select pg_is_in_recovery()'   # f

# Read-only: spread over healthy replicas
psql -h localhost -p 6433 -U postgres -c 'select pg_is_in_recovery()'   # t
```

Any node's proxy works, because every proxy routes to the current primary or replicas.

## Try a switchover and a failover

```bash
# Planned: move the primary from node1 to node2
curl -s -u admin:secret -X POST http://localhost:8008/switchover \
  -H 'Content-Type: application/json' \
  -d '{"leader": "node1", "candidate": "node2"}'

# Unplanned: kill the primary's container and watch another node take over
docker kill pg-ha-node2
watch -n1 'curl -s http://localhost:8010/cluster | jq ".members[] | {name, role}"'   # ask node3
docker start pg-ha-node2   # it rejoins as a replica (pg_rewind if needed)
```

How long the takeover takes depends on `ttl` and `loop_wait`. The development cluster uses `ttl: 15` and `loop_wait: 5`.

## Stop

```bash
make logs     # follow the logs of all nodes
make down     # stop and delete the containers and their data
```

## Next

- [Common Tasks](Common-Tasks) lists the commands you will use most.
- The [Deployment Guide quick start](https://github.com/seraphico/pg-ha/blob/main/docs/en/deployment-guide.md#quick-start) also covers REST TLS modes (`make up REST_TLS=tls|mtls`).
