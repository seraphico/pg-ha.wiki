# Node Membership

A running cluster can add, promote and remove nodes without downtime. This page gives an overview and a worked example. The Operations Guide has the reference: [Adding a node online](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#adding-a-node-online), [Removing a node online](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#removing-a-node-online) and the full step-by-step procedure [Replacing nodes online](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#replacing-nodes-online), with every precondition, reason code and failure case.

> **Version note:** this is on `main` and will ship in the next release after v0.2.4. In v0.2.4 and earlier, a node that is not part of the cluster refuses to start, and the only way to change the node set is to rebuild the cluster.

## Two separate roles

Every node has two roles, and they are independent of each other:

| Layer | Roles | Decides |
|---|---|---|
| **Raft** | `voter` or `learner` | who forms the majority that holds the leader lock and the cluster state |
| **PostgreSQL** | primary or replica, plus the tags `nofailover`, `nosync`, `noloadbalance` | who may become primary, who acknowledges synchronous commits, who serves reads |

- A **learner** receives the Raft log but does not vote, so adding one does not change the majority.
- A learner can still be promoted to PostgreSQL primary if its tags allow it. Its DCS writes are forwarded to the Raft leader.
- A learner that loses contact with the Raft leader for more than 3 seconds stops trusting its local view, and cannot take the lock.

## What to use for what

| Goal | Raft role | Tags |
|---|---|---|
| More read capacity | learner | `nofailover: true`, `nosync: true` |
| Remote disaster-recovery copy | learner | `nofailover: true`, `nosync: true`, optionally `replicatefrom: <node>` |
| Another failover candidate | learner is enough | defaults |
| Survive more node failures in the DCS | voter, added in pairs (3 → 5) | defaults |
| Replace hardware | temporary voter, then remove the old node | defaults |

Notes:
- A remote node should not be a voter. Every lock renewal waits for a Raft majority, so a slow link turns into lock-renewal delays, and a long enough delay makes the primary stop itself.
- 4 voters tolerate 1 failure, the same as 3. An even voter count is fine as a short step while you replace a node, and the command prints `even_voter_count` as a reminder.
- Without `nosync`, a new replica joins the synchronous standby set (in `sync` and `quorum` modes) as soon as it streams.
- The read-only proxy does not take a replica out of rotation for lag. Use `noloadbalance: true` while a new node catches up, or `GET /replica?lag=<bytes>` on an external load balancer.

## Commands

| Command | REST | What it does |
|---|---|---|
| `pg-ha-ctl member list` | `GET /cluster` (`membership`) | voters, learners, caught-up state, the change in progress |
| `pg-ha-ctl member add --name N --addr HOST:2380 --node-id ID` | `POST /member` | adds a waiting node as a learner |
| `pg-ha-ctl member promote <name or id>` | `POST /member/{id}/promote` | makes a caught-up learner a voter |
| `pg-ha-ctl member remove <name or id> [--wait]` | `DELETE /member/{id}?name=N` | removes a learner or a voter and records its id as removed |
| `pg-ha-ctl member cancel` | `DELETE /membership/change` | rolls back an unfinished promote, or a remove that has not written the tombstone yet |

You can send every command to any member; it is forwarded to the Raft leader. Each command is safe to repeat: a repeat continues an unfinished change or answers `already_member`, `already_voter` or `already_removed`.

A change is refused with `409 member_change_refused` and a `details.reason` unless the cluster is healthy:
- every voter is online and caught up;
- the primary holds the lock;
- the cluster is not paused;
- there is no pending switchover or `/recovery` grant;
- in quorum mode, `sync.settled` is true.

Only one change runs at a time. Removals relax the voter-health rule in two cases: removing a learner needs no voter health, and an offline voter can be removed if every other voter is online and caught up and at least 2 voters remain.

## Example: replace node1 with node4

A short version of [Replacing nodes online](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#replacing-nodes-online). Follow the guide for a real replacement.

Start: voters node1, node2, node3. node1 is the PostgreSQL primary.

**1. Prepare node4.**
- Issue a certificate from the cluster's CA. The SAN is node4's own host, and the extended key usage is `serverAuth` plus `clientAuth`.
- Configure node4 with the same `scope` and `namespace` as the cluster, a new `name`, and its own `raft.self_addr`.
- In `raft.partner_addrs`, list **every current node**.
- Start it with an empty Raft directory and an empty PGDATA.

The existing nodes need no configuration change and no restart: their Raft TLS allow-list follows the live membership.

**2. Start node4** and read its id from the log line `Raft node identity node_id=<16 hex digits>`. The node waits to be added; it does not exit and does not run initdb.

**3. Add, wait, promote.**
```bash
pg-ha-ctl --endpoint http://node2:8008 member add --name node4 --addr 10.0.1.4:2380 --node-id <id>
pg-ha-ctl --endpoint http://node2:8008 member list        # wait for "Caught up: yes"
curl -s http://node2:8008/cluster | jq '.members[] | select(.name=="node4")'
pg-ha-ctl --endpoint http://node2:8008 member promote node4
```
node4 clones PostgreSQL from the primary by itself. Before the promote, check that it streams and that its lag is small; the promote checks only the Raft log.

**4. Move the primary off node1.** A node that holds the leader lock cannot be removed.
```bash
pg-ha-ctl --endpoint http://node2:8008 switchover --leader node1 --candidate node2
```

**5. Remove node1.**
```bash
pg-ha-ctl --endpoint http://node2:8008 member remove node1 --wait
```
If node1 is also the Raft leader:
- the command answers `202 removal_finishing`, and the new leader completes the removal;
- `--wait` repeats the command until it gets `already_removed`;
- DCS writes pause for one Raft election, the same pause as when a Raft leader fails.

Remove the Raft leader last and at low load.

**6. Shut node1 down.** Its PostgreSQL keeps running as a read-only standby until you stop it. Its id is now in the removed-node record, so it can never rejoin with its old data directory.

**7. Repeat** for node2 and node3.

**8. Tidy up.** On every node, change `raft.partner_addrs` to the **other** current members (a node must not list its own `raft.self_addr`; pg-ha refuses to start if it does), then restart the nodes one at a time. pg-ha does not check certificate revocation, so a retired host that is still listed there is still accepted at the TLS layer until its certificate expires.

## A node lost its Raft data directory

The node id lives in the Raft data directory, so the node comes back with a new id, and the cluster refuses the old id.

1. Remove the old id: `pg-ha-ctl member remove <old id> --name <name> --wait`.
2. Start the node with an empty Raft directory. It waits to be added.
3. `member add` it with the same name and address and the **new** id. Promote it if it was a voter.

Reference: [Scenario 5a](https://github.com/seraphico/pg-ha/blob/main/docs/en/operations-guide.md#scenario-5a-the-raft-data-directory-of-one-node-is-lost-disk-replaced-deleted-by-mistake).

## Not supported yet

- Replacing a node in place with one command under the same name and address. Use remove + add as above.
- Changing a node's Raft address.
- Automatic checks of the PostgreSQL layer before a promote.
- Automatic joining: every add is an explicit command.
