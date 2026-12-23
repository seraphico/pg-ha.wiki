# Versions and Upgrades

## Version policy

- pg-ha is at 0.x, and a minor release can contain breaking changes.
- Every release note starts with a **Read before upgrading** section that lists them. Read it before every upgrade: [Releases](https://github.com/seraphico/pg-ha/releases).
- Downgrades are not supported. An older build refuses Raft files written by a newer format.

## Rules

1. **Run the same pg-ha version on every node.** Mixed versions are not supported. In quorum mode, a mixed cluster cannot hold quorum elections, and `pg-ha-ctl recover` refuses to apply.
2. **Upgrade all nodes together.** The documented procedure has a short downtime:
   1. Stop pg-ha on every node (`systemctl stop pg-ha` runs the graceful shutdown).
   2. Replace `pg-ha` and `pg-ha-ctl` on every node.
   3. Start every node.
3. **Use the `pg-ha-ctl` from the same release.** Older CLIs may not read newer REST bodies.

A rolling, one-node-at-a-time upgrade is not documented or tested.

## Breaking changes by release

| Release | What to do before upgrading |
|---|---|
| v0.2.9 | Nothing on disk changes. **Upgrade from any earlier version**: a standby whose replay was stuck could be promoted or counted as a quorum voter and lose acknowledged commits; it is now reported as `replay_stuck` and never elected. In quorum and sync mode, if the primary fails while the only other voter is stuck, no standby is promoted until that node recovers or the old primary returns (`pg-ha-ctl recover` is the way out). pg-ha no longer runs single-user crash recovery on a standby that failed to start three times. A standby with lower `max_connections`-type settings than the primary starts with the higher value and reports it in `parameter_overrides`; to lower such a setting, restart the primary first. `POST /restart` on the primary keeps the leader lock. New REST fields only: `replay_stuck`, `parameter_overrides`, `next_step`. |
| v0.2.8 | Nothing on disk changes. Bug fix: the primary keeps its leader lock when the node that leads the embedded Raft cluster is killed, frozen or stopped (before, this could cause a failover for no reason). Keep `ttl − watchdog.safety_margin − loop_wait` at about 10 s or more; the defaults give 15. The Docker development cluster now uses `ttl: 20`. |
| v0.2.7 | Nothing on disk changes. **`postgresql.parameters` in `/config` now takes effect**: in earlier versions the values were stored but never written to PostgreSQL. After the upgrade every value already stored in `/config` is applied on every node, so check `GET /config` first (a value that needs a restart is written to `postgresql.auto.conf` and used at the next PostgreSQL start). `PUT`/`PATCH /config` answer 400 `pg_parameter_rejected` for a new or changed parameter that pg-ha manages itself (`port`, `listen_addresses`, `primary_conninfo`, ...). A key removed from `ttl`, `loop_wait` or `retry_timeout` returns to the node's own value. A restarted standby is counted in an election within seconds instead of waiting for PostgreSQL's next restartpoint. |
| v0.2.6 | Nothing on disk changes. Bug fix for v0.2.5: the read-only proxy no longer routes connections to a node removed with `member remove`. Upgrade from v0.2.5 if you add or remove nodes online. |
| v0.2.5 | Nothing on disk changes. New: online membership changes (`pg-ha-ctl member list/add/promote/remove/cancel` and the matching REST endpoints). A node that the cluster does not list now waits to be added instead of exiting. Raft messages carry an `x-pg-ha-sender-id` header (a message without it is still accepted); this does not make mixed versions supported. See [Node Membership](Node-Membership). |
| v0.2.4 | Nothing on disk changes. Quorum mode assumes `synchronous_commit` is not `off`; pg-ha now warns when it is. A former leader can be elected again right after a failover, so `/history` can show `old_leader == new_leader`. |
| v0.2.3 | Nothing on disk changes. Health checks answer **503 `ha_loop_stalled`** when the HA loop is stuck. Load balancers that relied on a stale 200 will now take such a node out. |
| v0.2.2 | Nothing on disk changes. A non-empty `bootstrap.post_init` is now a startup error; use `post_bootstrap_sql`. |
| v0.2.1 | **Rebuild the cluster.** The Raft WAL format changed to carry a random node identity, and data directories from v0.2.0 or earlier are refused. `raft.node_id` is now an error, and `raft.data_dir` is required. The first bootstrap needs every node online. |
| v0.2.0 | **The REST API changed.** Every response has a fixed shape, errors share one object `{code, message, details}`, status codes follow RFC 9110, `/patroni` became `/node`, and LSNs are strings. Update scripts and monitoring that read REST bodies. |

The release notes have the full list.

