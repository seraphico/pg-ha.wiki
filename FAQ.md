# FAQ

Short answers. Each one links to the full explanation where there is one.

## General

**Do I need etcd, ZooKeeper, Consul or HAProxy?**
No. The DCS is an embedded Raft cluster inside each `pg-ha` process, and each node has a built-in TCP proxy. You can still put your own load balancer in front, using the health endpoints.

**Is pg-ha a drop-in replacement for Patroni?**
No. It does a similar job, but the configuration file and the REST API are its own:
- The health endpoints `/primary` and `/replica` behave like Patroni's.
- The node details endpoint is `GET /node`; there is no `/patroni`.

Missing Patroni features are listed in [Limitations](Limitations).

**Which PostgreSQL versions work?**
18 (main line) and 16 are tested. The quorum vote needs at least PostgreSQL 13, because it reloads `primary_conninfo` without a restart. Older versions are not tested.

**Which operating systems?**
Linux (x86_64, aarch64) for production. macOS binaries are published for development. Windows is not supported.

**How many nodes do I need?**
Three. Raft needs a majority: with 2 nodes, losing either one stops the cluster from keeping a primary. Five voters tolerate two failures.

**Has it been run in production?**
The project has no known production deployments yet. It has unit tests, model tests, container tests with fault injection, and a soak test that injects random faults (kills, pauses, partitions, restarts) under a continuous writer. Read [Limitations](Limitations) before relying on it.

## Connections

**How do applications connect?**
Through the proxy:
- read-write port **6432** on any node, which forwards to the current primary;
- read-only port **6433**, which spreads connections over healthy replicas.

Or use your own load balancer with `GET /primary` and `GET /replica` as health checks.

**Is there connection pooling?**
No. The proxy forwards each client connection to one backend connection. Put PgBouncer in front if you need pooling.

**What happens to open connections at a failover?**
The proxy closes sessions to a backend that is marked down or leaves the member list. Clients reconnect, and the read-write port then sends them to the new primary.

## Failover and data safety

**How fast is a failover?**
It depends on `ttl`, `loop_wait` and `retry_timeout`. The leader lock expires `ttl` seconds after its last renewal (30 s with the defaults), and another node takes it on its next HA cycle (every `loop_wait` seconds). Before the lock expires, the old primary has already stopped itself, at `ttl − safety_margin` (25 s with the defaults).

**Can a failover lose acknowledged writes?**
- **`async`** (default): yes. A replica may not have received the last commits. `maximum_lag_on_failover` limits how far behind a candidate may be. With the watchdog off, a primary that freezes (instead of crashing) and is taken over can also lose writes it acknowledged.
- **`sync` and `quorum`**: the rules are designed so that the new primary holds every acknowledged commit. The documented exceptions:
  - `pg-ha-ctl recover`, where you explicitly accept the loss it describes;
  - with `synchronous_mode_strict: false`, commits made while no standby was eligible: pg-ha then falls back to asynchronous replication.

See [What the guarantee covers](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#what-the-guarantee-covers).

**What happens to the old primary when it is partitioned?**
It stops PostgreSQL itself once it cannot renew its lock within `ttl − safety_margin`. When the network comes back, it rejoins as a replica and runs `pg_rewind` if its timeline diverged.

**Does `nofailover: true` take a node out of the vote?**
No:
- The node is still a Raft voter, and the Raft role is not set by tags.
- In `sync` and `quorum` modes it still acknowledges commits, unless it also has `nosync: true`.

To keep a node out of the Raft majority, add it as a learner; see [Node Membership](Node-Membership).

**The cluster has no primary and `GET /cluster` says `leaderless_stuck`. What now?**
This can happen in quorum mode when the primary is lost shortly after a failover. Run `pg-ha-ctl recover` with no flags. It only explains what it would do and changes nothing. See [Common Tasks](Common-Tasks#the-cluster-has-no-primary-quorum-mode).

## Nodes and configuration

**Can I add a node to a running cluster?**
Yes, on `main` and from the next release on; see [Node Membership](Node-Membership). Version 0.2.4 and earlier cannot.

**A node lost its Raft data directory. Can it rejoin with its old id?**
No. The id is stored in that directory, and reusing it would let a node rejoin without the Raft state it promised to keep. Remove the old id and add the node again with its new id.

**Can I copy a data directory to create a new node?**
No. Each Raft data directory holds a unique node id, and a copied one is refused. Start new nodes with empty directories.

**Can I change a node's Raft address?**
Not yet. A node whose stored address differs from `raft.self_addr` refuses to start.

**Why does `pg-ha-ctl list` show only one node?**
It prints the node it talks to (`GET /node`). For the whole cluster use `GET /cluster`, or `pg-ha-ctl member list` for the Raft membership.

**Where are the passwords stored?**
In each node's configuration file. The superuser password is not written to the DCS: member connection URLs contain only host, port, database and user. Use the same superuser and replication passwords on every node.

**Do configuration changes need a restart?**
- HA settings and PostgreSQL reload parameters set through `PATCH /config` take effect without one.
- PostgreSQL parameters that need a restart set `pending_restart`; run `pg-ha-ctl restart` on each node yourself.
- Changes to the YAML file need a pg-ha restart.
- Certificates are read only at startup.

## Operations

**How do I upgrade pg-ha?**
See [Versions and Upgrades](Versions-and-Upgrades).

**Does pg-ha take backups?**
No. Use pgBackRest, WAL-G or a similar tool.

**Where do I report a problem?**
Open an issue at https://github.com/seraphico/pg-ha/issues. Include the version (`pg-ha --version`), `GET /cluster` from every node, and the logs around the event.
