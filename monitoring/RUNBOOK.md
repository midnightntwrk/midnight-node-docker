# Midnight node runbook

One section per alert in `monitoring/prometheus/rules/`. Commands assume you
are in the repository root with the environment loaded (`direnv allow`).

The stack is a chain of dependencies, so check it from the bottom up:

```text
cardano-node  ->  cardano-db-sync  ->  Postgres (TLS)  ->  midnight-node
```

A problem low in the chain shows up as alerts higher up. Alertmanager
inhibits the obvious knock-on alerts (see `monitoring/alertmanager/alertmanager.yml`).

Useful commands:

```sh
docker compose -f compose-partner-chains.yml -f compose.yml ps
docker logs --tail 100 midnight-node
docker logs --tail 100 cardano-db-sync
./cardano-cli.sh query tip
curl -s -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"system_health","params":[],"id":1}' http://127.0.0.1:9944
```

## MidnightNodeDown

Prometheus cannot scrape `midnight-node:9615`.

1. `docker ps -a --filter name=midnight-node`: is the container running,
   restarting or exited?
2. If it exited, `docker logs --tail 200 midnight-node` usually names the
   reason on the last `error:` line.
3. If it is running, check that `--prometheus-external` is still in
   `APPEND_ARGS` and that port 9615 is not taken by another process.

## MidnightNodeRestarting

The node started three or more times in 30 minutes. Read the last `error:`
line in `docker logs midnight-node`. Common causes:

- `server does not support TLS`: the node (2.1.101 and later) only connects
  to db-sync's Postgres over TLS. Use the TLS-enabled `postgres` service in
  `compose-partner-chains.yml`, or turn on TLS on your own Postgres and point
  `SSL_ROOT_CERT` at its CA certificate.
- `relation "ma_tx_out" does not exist`: db-sync has not created its schema
  yet. Wait for db-sync to start writing blocks.
- Configuration validation errors: check `CFG_PRESET` matches a file in
  `.envrc.<preset>` and the node image version suits the network
  ([support matrix](https://docs.midnight.network/relnotes/support-matrix)).
- Out of memory: `docker inspect midnight-node --format '{{.State.OOMKilled}}'`.

## MidnightNoPeers

No peers for 5 minutes.

1. Check P2P port 30333 is published and reachable from outside
   (`docker port midnight-node`).
2. Check the boot nodes. Preview passes them in `BOOTNODES` because its chain
   spec has none; Preprod and Mainnet use the ones in the chain spec. A fresh
   node can take a minute or two to get its first peer.
3. Check the node is on the right chain: the genesis hash from
   `chain_getBlockHash` with `[0]` must match the public network.

## MidnightLowPeers

Fewer than 3 peers for 15 minutes. Same checks as MidnightNoPeers. Check
whether inbound connections reach port 30333: a node that only dials out
keeps few peers.

## MidnightBestBlockStalled

The best block has not changed for 2 minutes (normally a new one every
6 seconds). Over 25 days of Preview, the longest gap on a healthy chain was
36 seconds, so this is not noise.

1. Is the node waiting on Cardano data? The log line
   `Unable to author block in slot... 'No latest block on chain.'` or
   db-sync alerts mean the main chain follower is behind. Fix db-sync first.
2. Is the whole network stalled? Compare with the public explorer or RPC for
   the same network. If the public chain has also stopped, it is not your node.
3. Otherwise check peers (MidnightNoPeers) and the log for import errors.
   A runtime upgrade that the node binary does not support also stops
   imports at the upgrade block: check the node version against the
   [support matrix](https://docs.midnight.network/relnotes/support-matrix).

## MidnightFinalityLagging

GRANDPA finality is more than 50 blocks behind the best block for 5 minutes.

- If only this node lags, it is not receiving justifications: check peers.
- If the public network also lags, not enough GRANDPA voters are online.
  For a validator, check that this node's GRANDPA key is loaded and that it
  is voting (`substrate_finality_grandpa_prevotes_total` keeps increasing).

## MidnightFinalityStalled

No block finalized for 15 minutes. Same checks as MidnightFinalityLagging.
Transactions can still be included in blocks but are not final, so tell
anyone depending on finality (exchanges, bridges, indexers).

## MidnightNodeBehindNetwork

Not in a major sync, but more than 20 blocks behind the best block its peers
announce, for 10 minutes. Usually CPU or disk is too slow to import blocks:
check the Host panels and the "Block import time p95" panel.

## MidnightMajorSyncTooLong

Still in a major sync after 12 hours. Check that db-sync has reached the
Cardano tip (DbSyncBehindCardanoNode): the node cannot import Midnight blocks
whose Cardano references db-sync has not stored yet.

## MidnightCardanoObservationStalled

The latest Cardano slot that the node read from db-sync has not changed for
20 minutes. Cardano makes a block about every 20 seconds, so db-sync or
cardano-node has stopped. Block production and cNIGHT observation depend on
this data. Check DbSyncStalled and CardanoNodeTipStalled.

midnight-node 2.1.101 registers this gauge but never sets it, so it stays at
0 and the alert stays silent; DbSyncStalled and CardanoNodeTipStalled cover
the same failure until a node release sets it.

## DbSyncDown

Prometheus cannot scrape `cardano-db-sync:8080`. Check
`docker logs --tail 100 cardano-db-sync`. db-sync waits for Postgres to be
healthy and for the cardano-node socket.

## DbSyncStalled

db-sync is up but has written no block for 15 minutes.

1. `docker logs --tail 100 cardano-db-sync` for errors (Postgres
   disconnects, disk full, a rollback loop).
2. Is cardano-node itself moving? (CardanoNodeTipStalled.)
3. Is Postgres healthy? `docker logs --tail 100 db-sync-postgres`.

## DbSyncBehindCardanoNode

db-sync is more than 50 blocks behind cardano-node for 30 minutes. Expected
during the initial sync, which takes hours. After that, Postgres cannot keep
up: check disk latency and memory, and Postgres tuning
([#16](https://github.com/midnightntwrk/midnight-node-docker/issues/16)).

## CardanoNodeTipStalled

The block height db-sync reads from cardano-node has not changed for 7
minutes. Act now: in a drill with cardano-node stopped, the Midnight node
stopped importing blocks about 12 minutes later. In 12 days of Preview the
longest gap between Cardano blocks was 375 s.

1. `./cardano-cli.sh query tip`: does `syncProgress` move?
2. `docker logs --tail 100 cardano-node` for peer or disk errors.
3. A stale socket: see "IPC Errors" in the [main guide](../README.md#ipc-errors).

## HostDiskSpaceLow

A filesystem has less than 15% free. The Midnight node database,
`cardano-data` and the db-sync Postgres volume all grow. The Midnight node
stops itself when free space drops below its storage monitor threshold
(512 MiB by default). Add disk before it does.

## HostDiskWillFillIn24h

At the rate of the last 6 hours the filesystem fills within a day. Find what
is growing (`docker system df -v`, `du -sh cardano-data`) and add disk.

## HostMemoryLow

Less than 10% memory available for 10 minutes. cardano-node and db-sync use
the most memory during the initial sync. Check
`docker stats --no-stream` and add memory or move db-sync's Postgres to
another host.

## MidnightBeefyLaggingGrandpa

Only active after you load `beefy.rules.yml` (BEEFY is switched off on
purpose; see [midnight-node#2472](https://github.com/midnightntwrk/midnight-node/issues/2472)).
BEEFY is more than 100 blocks behind GRANDPA. Check that every committee
member has its BEEFY key loaded, not only registered.

## MidnightBeefyStalled

Only active after you load `beefy.rules.yml`. BEEFY has finalized nothing for
45 minutes. BEEFY votes do not affect block import or GRANDPA finality. The
recovery for a stalled BEEFY is a new BEEFY genesis set through governance
(`set_new_genesis`).
