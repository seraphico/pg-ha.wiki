# pg-ha

pg-ha keeps a PostgreSQL cluster available. If the primary stops, it promotes a replica. Each node runs one `pg-ha` process, which contains:

- **HA loop**: decides failover, promotion, demotion and rejoin. One cycle runs every `loop_wait` seconds.
- **Raft DCS**: an embedded [openraft](https://github.com/databendlabs/openraft) cluster that holds the leader lock and the cluster state. pg-ha needs no etcd, ZooKeeper or Consul.
- **REST API**: health checks for load balancers, plus management endpoints. Port 8008.
- **TCP proxy**: a read-write port (6432) that routes to the primary, and a read-only port (6433) that spreads reads over healthy replicas.

pg-ha does the same job as [Patroni](https://github.com/patroni/patroni), but it does not implement every Patroni feature. [Limitations](Limitations) lists what is missing.

## Status

- Latest release: see [Releases](https://github.com/seraphico/pg-ha/releases). Binaries are published for Linux and macOS, x86_64 and aarch64, and each archive contains `pg-ha` and `pg-ha-ctl`.
- Tested with PostgreSQL 18 (main line) and 16.
- No version has been run in production by the maintainers yet. Read [Limitations](Limitations) before you rely on it.

## Wiki pages

| Page | Read it when you want to |
|---|---|
| [Quick Start](Quick-Start) | start a 3-node cluster on your machine with Docker |
| [Production Deployment](Production-Deployment) | plan a real installation (checklist with links to the full guide) |
| [Common Tasks](Common-Tasks) | find the command for a task: switchover, pause, sync replication, recovery and more |
| [Node Membership](Node-Membership) | add, promote, remove or replace a node in a running cluster |
| [FAQ](FAQ) | find short answers to common questions |
| [Versions and Upgrades](Versions-and-Upgrades) | check what changes between versions and how to upgrade |
| [Limitations](Limitations) | see what pg-ha does not do (yet) |

## Full documentation

The wiki is a map. The reference documentation lives in the repository and is reviewed with every change:

| Document | Contents |
|---|---|
| [Deployment Guide](https://github.com/seraphico/pg-ha/blob/main/docs/en/deployment-guide.md) | requirements, installation, the full configuration schema, TLS, Docker |
| [Operations Guide](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md) | REST API, switchover and failover, dynamic configuration, synchronous replication, maintenance, failure-recovery runbooks, monitoring |
| [Architecture](https://github.com/seraphico/pg-ha/blob/main/docs/en/pg-ha-architecture.md) | the HA loop, elections, Raft layer, DCS keys, proxy, shutdown |
| [Invariants](https://github.com/seraphico/pg-ha/blob/main/docs/en/invariants.md) | the safety rules the code keeps and the known gaps |
| [TODO](https://github.com/seraphico/pg-ha/blob/main/docs/en/TODO.md) | what is done, what is open |

Chinese versions of the same documents are in [`docs/`](https://github.com/seraphico/pg-ha/tree/main/docs).

If the wiki and the documentation disagree, the documentation is right. Please open an issue so the wiki gets fixed.
