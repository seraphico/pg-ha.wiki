# Limitations

This page lists what pg-ha does not do, or does only partly. It is kept short on purpose. The [TODO](https://github.com/seraphico/pg-ha/blob/main/docs/en/TODO.md) and the [Invariants](https://github.com/seraphico/pg-ha/blob/main/docs/en/invariants.md) "known gaps" tables have the details.

## Not provided

| Missing | What to use instead |
|---|---|
| Connection pooling in the proxy | PgBouncer in front of, or behind, the proxy |
| Backups and point-in-time recovery | pgBackRest, WAL-G or similar |
| Kubernetes operator, Helm chart, published container image | run the release binaries, or build the image from `docker/Dockerfile` |
| Web dashboard | `GET /cluster`, `/metrics` with Prometheus and Grafana |
| REST rate limiting and an audit log of management calls | restrict access to port 8008 on the network |
| Windows binaries | Linux for production; macOS binaries exist for development |

## Partly implemented

- **Scheduled switchover.** A request with `scheduled_at` is refused with 409. Only immediate switchovers exist.
- **Standby cluster.** A cluster can follow a remote primary (`standby_cluster` in `/config`). There is no REST or CLI command to promote it, and there is no cross-region runbook.
- **`failsafe_mode`.** Accepted for compatibility, but it does nothing with the embedded Raft DCS.
- **Tag `nostream`.** Parsed, but ignored.
- **`pg-ha-ctl list`.** Prints only the node it talks to. Use `GET /cluster` or `pg-ha-ctl member list` for the whole cluster.
- **`GET /history`.** Best effort, at most 100 entries. An entry can be lost if the new primary crashes right after it takes the lock. Do not use it as an audit log.
- **Read-only proxy.** It does not remove a replica for replication lag. Use `noloadbalance`, or an external load balancer with `GET /replica?lag=<bytes>`.

## Certificates and security

- Certificates are loaded only at startup. Rotating one means a restart, node by node.
- There is no certificate revocation (CRL/OCSP) check. A retired host that is still listed in `raft.partner_addrs` stays accepted at the TLS layer until its certificate expires.
- REST TLS is off by default. Without it, Basic Auth credentials travel in plain text.
- With `raft.allow_insecure_raft: true` (development only), any host that can reach port 2380 can call Raft and membership operations, bypassing REST authentication.
- Every node must use the same REST TLS mode: all plaintext, all HTTPS, or all mTLS.

## Cluster topology

- The first bootstrap of a new cluster needs every configured node online at once.
- A node's Raft address cannot be changed.
- In v0.2.4 and earlier, the node set is fixed: changing it means rebuilding the cluster. Since v0.2.5, nodes can be added and removed online ([Node Membership](Node-Membership)). Replacing a node in place with a single command under the same name and address is still not available.
- Removing the node that is the Raft leader pauses DCS writes for one Raft election, the same pause as a Raft leader failure.

## Failure handling

- **Watchdog is off by default.** A primary that freezes (instead of crashing) keeps running PostgreSQL until something resets the host. In `async` mode, writes it acknowledged after being taken over can be lost. Set `watchdog.mode` to `automatic` or `required` where `/dev/watchdog` exists.
- **Quorum mode, right after a failover.** For a short time `q` equals the number of voters. If the new primary is lost in that window and the former leader cannot be elected again, the cluster stays without a primary until an operator runs `pg-ha-ctl recover` and accepts the loss it describes.
- **Async mode.** A failover can lose the last acknowledged commits, as in any asynchronous replication. `maximum_lag_on_failover` limits how far behind a candidate may be.
- **Raft and PostgreSQL share the node.** A node that is slow on disk or CPU can delay lock renewals. A long enough delay makes the primary stop itself, by design.

## Versions and testing

- Mixed pg-ha versions in one cluster are not supported, and there is no tested rolling upgrade. See [Versions and Upgrades](Versions-and-Upgrades).
- PostgreSQL 18 and 16 are tested. Other versions are not.
- CI runs formatting, lints, unit and model tests. The multi-node container tests and the soak test run manually before releases, not in CI.
- The project has no known production deployments yet.
