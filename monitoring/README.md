# Monitoring

Prometheus, Alertmanager, Grafana and node-exporter for a Midnight node and
the Cardano stack it follows.

```sh
docker compose -f compose-partner-chains.yml -f compose.yml -f compose-monitoring.yml up -d
```

| Service      | URL                   |
| ------------ | --------------------- |
| Grafana      | http://127.0.0.1:3000 |
| Prometheus   | http://127.0.0.1:9090 |
| Alertmanager | http://127.0.0.1:9093 |

All three listen on 127.0.0.1 only. Use an SSH tunnel to reach them from
another machine. Set `GRAFANA_ADMIN_PASSWORD` before the first start, or
Grafana's admin password is `admin`.

## What is scraped

| Job               | Target                    | Source                          |
| ----------------- | ------------------------- | ------------------------------- |
| `midnight-node`   | `midnight-node:9615`      | `--prometheus-external`         |
| `cardano-db-sync` | `cardano-db-sync:8080/`   | db-sync's built-in exporter     |
| `node-exporter`   | `node-exporter:9100`      | host CPU, memory, disk          |

cardano-node's own exporter listens on 127.0.0.1 inside its container, so it
is not scraped. Its block height comes through db-sync
(`cardano_db_sync_node_block_height`).

## Alerts

Rules are in `prometheus/rules/midnight.rules.yml`, and every alert links to
a section of [RUNBOOK.md](RUNBOOK.md). They do not need the wall clock or
per-network constants, so the same rules work on Preview, Preprod and
Mainnet.

| Alert | Fires when |
| ----- | ---------- |
| MidnightNodeDown | metrics scrape fails for 2 min |
| MidnightNodeRestarting | 3 or more restarts in 30 min |
| MidnightNoPeers / MidnightLowPeers | 0 peers for 5 min / fewer than 3 for 15 min |
| MidnightBestBlockStalled | best block unchanged for 7 min |
| MidnightFinalityLagging | finalized more than 50 blocks behind best for 5 min |
| MidnightFinalityStalled | finalized block unchanged for 15 min |
| MidnightNodeBehindNetwork | more than 20 blocks behind peers, outside a major sync |
| MidnightMajorSyncTooLong | major sync for 12 h |
| MidnightCardanoObservationStalled | latest Cardano slot seen by the node unchanged for 20 min |
| DbSyncDown / DbSyncStalled | db-sync scrape fails / no block written for 15 min |
| DbSyncBehindCardanoNode | db-sync more than 50 blocks behind cardano-node for 30 min |
| CardanoNodeTipStalled | cardano-node height unchanged for 15 min |
| HostDiskSpaceLow / HostDiskWillFillIn24h / HostMemoryLow | host resources |

`prometheus/rules/beefy.rules.yml` adds two BEEFY alerts. BEEFY is switched
off on purpose for now
([midnight-node#2472](https://github.com/midnightntwrk/midnight-node/issues/2472)),
so the file is not loaded. Add it to `rule_files` in `prometheus/prometheus.yml`
when BEEFY is turned back on.

Alertmanager shows alerts but sends them nowhere until you add a receiver in
`alertmanager/alertmanager.yml`.

Test the rules after changing them:

```sh
docker run --rm -v "$PWD/monitoring/prometheus:/p" -w /p/tests --entrypoint promtool \
  prom/prometheus:v3.15.1 test rules midnight.rules.test.yml
```
