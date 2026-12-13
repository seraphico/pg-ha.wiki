# Production Deployment

This page is a checklist. It does not replace the [Deployment Guide](https://github.com/seraphico/pg-ha/blob/main/docs/en/deployment-guide.md), which has the commands, the full configuration schema and the systemd unit.

## 1. Plan the cluster

- **Node count.** Use 3 or 5 voting nodes. A Raft majority must be online for the cluster to keep a primary: 2 of 3, or 3 of 5.
- **Network.** Keep node-to-node latency below 5 ms. Raft writes, including the leader-lock renewal, wait for a majority.
- **Remote or read-only nodes.** Add these as Raft learners after the cluster is running, not as voters; see [Node Membership](Node-Membership).
- **Ports between nodes.** Open 2380 (Raft, mutual TLS), 8008 (REST API) and 5432 (PostgreSQL replication).
- **Ports for clients.** Open 6432 (proxy, read-write) and 6433 (proxy, read-only), or 5432 if clients connect directly.

## 2. Install

- [ ] PostgreSQL. 18 is the main line, and 16 is also tested. `postgresql.bin_dir` must contain `pg_ctl`, `pg_basebackup`, `pg_rewind`, `pg_controldata` and `psql`.
- [ ] `pg-ha` and `pg-ha-ctl`: download them from [Releases](https://github.com/seraphico/pg-ha/releases) (Linux and macOS, x86_64 and aarch64), or build them with Cargo.
- [ ] Use the **same pg-ha version on every node**. See [Versions and Upgrades](Versions-and-Upgrades).

Guide: [Deploying the Binaries](https://github.com/seraphico/pg-ha/blob/main/docs/en/deployment-guide.md#deploying-the-binaries).

## 3. Certificates

Raft (2380) always uses mutual TLS. Plaintext Raft needs `raft.allow_insecure_raft: true`, which is meant for development only. Without TLS, any host that can reach port 2380 can call membership operations directly, bypassing REST authentication.

- [ ] One CA for Raft. Keep its private key safe; you need it every time you add a node.
- [ ] One member certificate per node:
  - The SAN contains only that node's host, written in the same form as in `raft.self_addr` (an IP address needs an IP SAN, a host name needs a DNS SAN).
  - The extended key usage has both `serverAuth` and `clientAuth`.
- [ ] Do not use wildcard SANs. Do not share one certificate between nodes.
- [ ] REST TLS (`restapi.tls`) is optional, but turn it on in production. Without it, Basic Auth credentials travel in plain text.

pg-ha loads certificates only at startup (no hot reload) and does not check revocation lists. To rotate a certificate, replace the files and restart pg-ha, one node at a time.

Guide: [TLS Configuration](https://github.com/seraphico/pg-ha/blob/main/docs/en/deployment-guide.md#tls-configuration).

## 4. Configure each node

Required settings:

| Setting | Notes |
|---|---|
| `name` | unique per node |
| `scope` | the same on every node |
| `postgresql.data_dir`, `postgresql.bin_dir` | PGDATA and the PostgreSQL tools |
| `postgresql.superuser`, `postgresql.replication` | user names; use the same passwords on every node |
| `restapi` | port, plus `username`/`password` for the management endpoints |
| `raft.self_addr`, `raft.partner_addrs` | this node's address, and the addresses of the **other** nodes (a node must not list itself). Across the cluster, `self_addr` plus `partner_addrs` must give the same set of addresses on every node |
| `raft.data_dir` | Raft state and the node identity |
| `raft.tls` | `cert`, `key`, `ca_cert` |
| `proxy` | ports of the read-write and read-only proxies |

Timing: startup is refused unless `ttl >= loop_wait + retry_timeout + watchdog.safety_margin`. The defaults (`ttl` 30, `loop_wait` 10, `retry_timeout` 10, `safety_margin` 5) satisfy it. A primary that cannot renew its lock within `ttl − safety_margin` seconds stops PostgreSQL itself.

Guide: [Full YAML Schema](https://github.com/seraphico/pg-ha/blob/main/docs/en/deployment-guide.md#full-yaml-schema).

## 5. First start

- [ ] Start **every** configured node. The first bootstrap waits until all nodes answer; the node with the smallest generated id creates the cluster. Later restarts only need a majority.
- [ ] Check `GET /cluster` on any node: one `primary`, the other members `replica`.
- [ ] Do not copy a data directory from one node to another. Each Raft data directory holds a unique node id, and a copy is refused.

Guide: [Node identity and first bootstrap](https://github.com/seraphico/pg-ha/blob/main/docs/en/deployment-guide.md#node-identity-and-first-bootstrap).

## 6. Run it as a service

- [ ] Use the systemd unit from the guide. `TimeoutStopSec` must cover the drain time, the CHECKPOINT and the PostgreSQL stop. If systemd kills pg-ha early, the shutdown rules (release the lock only after PostgreSQL stopped) cannot run.

Guide: [systemd Service File](https://github.com/seraphico/pg-ha/blob/main/docs/en/deployment-guide.md#systemd-service-file) and [Graceful shutdown sequence](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#graceful-shutdown-sequence).

## 7. Decide on replication mode and watchdog

| Choice | Options | Where to read |
|---|---|---|
| `synchronous_mode` | `async` (default), `sync` (priority, `FIRST n`), `quorum` (`ANY n`) | [Choosing async, sync or quorum](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#choosing-async-sync-or-quorum) |
| `watchdog.mode` | `off` (default), `automatic`, `required` (Linux `/dev/watchdog`) | [Testing the watchdog](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#testing-the-watchdog-development-environment) |

With the watchdog off, a primary that hangs (instead of crashing) is not fenced by hardware. pg-ha logs a warning about this in quorum mode.

## 8. Monitoring

- [ ] Scrape `GET /metrics` (Prometheus text format) on every node.
- [ ] Point load balancers at `GET /primary` (200 only on the primary) and `GET /replica` (200 on healthy replicas; `?lag=<bytes>` adds a lag limit).
- [ ] Alert on: no primary, replication lag, `pg_ha_dcs_last_seen_seconds`, and paused mode.

Guide: [Monitoring recommendations](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#monitoring-recommendations).

## 9. Backups

pg-ha does not take backups. Run pgBackRest, WAL-G or another backup tool against the primary yourself.
