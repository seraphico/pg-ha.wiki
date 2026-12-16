# Common Tasks

The examples talk to node1's REST API at `http://node1:8008`, with user `admin` and password `secret`. Replace these with your own values.

- `pg-ha-ctl` takes `--endpoint`, `--username` and `--password`, or reads `PG_HA_USERNAME` and `PG_HA_PASSWORD` from the environment. Use the environment variables so the password does not show up in the process list.
- With REST TLS, use `https://` and add `--cacert` (plus `--cert`/`--key` for mTLS).

```bash
export PG_HA_USERNAME=admin PG_HA_PASSWORD=secret
alias ctl='pg-ha-ctl --endpoint http://node1:8008'
```

## Look at the cluster

| Task | Command |
|---|---|
| Members, roles, upstreams, sync state, election state | `curl -s http://node1:8008/cluster \| jq .` |
| One node's details | `curl -s http://node1:8008/node \| jq .` |
| One node, as a table | `ctl list` (prints this node only, not every member) |
| Raft membership (voters and learners) | `ctl member list` |
| Failover and switchover history | `curl -s http://node1:8008/history \| jq .` |
| Current dynamic configuration | `curl -s -u admin:secret http://node1:8008/config \| jq .` |
| Metrics | `curl -s http://node1:8008/metrics` |

On `GET /cluster`, the fields `sync.n` and `sync.settled` are filled in only by the node that holds the leader lock. Other nodes return `null`.

Reference: [Cluster status checks](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#cluster-status-checks), [REST response shapes](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#rest-response-shapes).

## Health checks for a load balancer

All health checks need no authentication.

| Endpoint | 200 when |
|---|---|
| `GET /primary` (also `/` and `/read-write`) | this node is the primary and holds the leader lock |
| `GET /replica` | this node is a healthy replica not tagged `noloadbalance` |
| `GET /replica?lag=1048576` | same, and the known lag is at most 1 MiB |
| `GET /sync`, `GET /async` | this node is a synchronous or an asynchronous standby |
| `GET /health` | PostgreSQL is running |
| `GET /liveness` | the HA loop ran recently |

A 503 carries a fixed `reason` code in its body. Scripts should match on the code, not on the message text.

Reference: [Primary check](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#primary-check), [Replica check](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#replica-check).

## Change the primary

| Task | Command | Notes |
|---|---|---|
| Planned switchover | `ctl switchover --leader node1 --candidate node2` | The candidate must be running and eligible. With synchronous replication on, it must be in `/sync`. `scheduled_at` is not implemented and answers 409. |
| Switchover, pg-ha picks the successor | `ctl switchover --leader node1` | 409 if no member qualifies; nothing is demoted. |
| Manual failover | `ctl failover --candidate node2` | Same candidate rules. |

Reference: [Manual switchover](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#manual-switchover), [Manual failover](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#manual-failover).

## Stop automatic failover for maintenance

| Task | Command |
|---|---|
| Pause | `ctl pause` |
| Resume | `ctl resume` |

While paused, automatic failover is off: if the primary stops, no other node is promoted. Resume when the maintenance is done.

Maintaining one node: stop pg-ha on a replica with `systemctl stop pg-ha` (graceful shutdown), then start it again; it rejoins by itself. For the primary, switch over first.

Reference: [Planned maintenance sequence](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#planned-maintenance-sequence).

## Change configuration at runtime

`PATCH /config` changes the dynamic configuration, which is stored in the DCS and applied by every node.

```bash
# HA timing (validated; a bad combination answers 400 and changes nothing)
curl -u admin:secret -X PATCH http://node1:8008/config \
  -H 'Content-Type: application/json' -d '{"loop_wait": 10, "ttl": 30}'

# A PostgreSQL parameter
curl -u admin:secret -X PATCH http://node1:8008/config \
  -H 'Content-Type: application/json' -d '{"postgresql": {"parameters": {"work_mem": "64MB"}}}'
```

| Kind of setting | Takes effect |
|---|---|
| `loop_wait`, `ttl`, `pause` | on the next HA cycle |
| PostgreSQL parameters that need a reload | every node sets the value with `ALTER SYSTEM` (it lands in `postgresql.auto.conf`) and reloads PostgreSQL |
| PostgreSQL parameters that need a restart | written the same way; pg-ha sets `pending_restart` and does **not** restart; run `ctl restart` on each node yourself |

A parameter removed from `/config` (set it to `null`) is reset on every node. A value PostgreSQL rejects is logged as an ERROR on that node and not applied. Settings pg-ha manages itself (`port`, `listen_addresses`, `primary_conninfo`, ...) are refused with 400. Before v0.2.7 these parameters were stored but never written to PostgreSQL.

Reference: [Dynamic configuration changes](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#dynamic-configuration-changes).

## Synchronous replication

```bash
# Priority-based (FIRST n)
curl -u admin:secret -X PATCH http://node1:8008/config \
  -H 'Content-Type: application/json' \
  -d '{"synchronous_mode": "sync", "synchronous_node_count": 1}'

# Quorum-based (ANY n)
curl -u admin:secret -X PATCH http://node1:8008/config \
  -H 'Content-Type: application/json' \
  -d '{"synchronous_mode": "quorum", "synchronous_node_count": 1}'

# Back to asynchronous
curl -u admin:secret -X PATCH http://node1:8008/config \
  -H 'Content-Type: application/json' -d '{"synchronous_mode": "async"}'
```

- `tags.nosync: true` keeps a node out of synchronous replication.
- `tags.nofailover: true` keeps it from being promoted. In quorum mode a `nofailover` node still acknowledges commits; set `nosync` as well to keep it out.
- In quorum mode, the cluster can fail over again only after the primary's `GET /cluster` shows `sync.settled: true`. Right after a failover there is a short window in which losing the new primary can leave the cluster without one. Since v0.2.4 the former leader may be elected again in that window, when the DCS records it as the writer of the latest timeline, every online voter answers, and no voter is ahead of it; otherwise `pg-ha-ctl recover` (below) is the way out.

Reference: [Synchronous replication](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#synchronous-replication), [Quorum synchronous replication](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#quorum-synchronous-replication).

## Rebuild or restart one node

| Task | Command | Notes |
|---|---|---|
| Restart PostgreSQL on this node | `ctl restart` | Use it after a parameter that needs a restart. |
| Wipe a replica's PGDATA and clone it again | `ctl reinitialize` | Refused on the primary. Use it after `pg_rewind` failed. |
| The Raft data directory of a node is lost | remove the old node id, then add the node again with a new id | See [Node Membership](Node-Membership). |

Reference: [Failure-recovery SOP](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#failure-recovery-sop).

## The cluster has no primary (quorum mode)

When `GET /cluster` shows `election.leaderless_stuck: true` with the hint `pg-ha-ctl recover`:

```bash
ctl recover                                   # read-only: explains, changes nothing
ctl recover --lost <nodes> --digest <digest>  # accept the stated loss; copy both values from the explanation
ctl recover --cancel                          # delete an unused grant
```

Read the explanation before you apply it. Exit code 3 means the cluster will heal by itself; in that case do nothing.

Reference: [Scenario 4b](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#scenario-4b-a-quorum-cluster-has-no-primary-and-the-vote-cannot-be-won-pg-ha-ctl-recover).

## Add, promote, remove a node

See [Node Membership](Node-Membership).
