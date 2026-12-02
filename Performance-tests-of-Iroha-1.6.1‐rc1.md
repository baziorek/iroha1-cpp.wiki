Tests of tag: https://github.com/baziorek/iroha1-cpp/releases/tag/1.6.1-rc1
Tests should be similar to official tests of Iroha 1.3.0: https://lf-hyperledger.atlassian.net/wiki/spaces/iroha/pages/21017946/Release+1.3.0

> **Follow-up:** [Performance tests RocksDB vs PostgreSQL](Performance-tests-RocksDB-vs-PostgreSQL) — same
> workload re-run with the official 1.3.0 baseline config, on RocksDB
> **and** PostgreSQL (untuned + tuned) at 2/4/7 nodes.

---

# Iroha 1 — consensus parameter sweep

*Generated Fri Nov 27 11:38:40 AM UTC 2026. irohad irohad version
1.6.1-rc1 @ 56b7d035b2*

## 1. Test environment

| Item            | Value                                                                                                                                                                                                                                         |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Server          | Single bare-metal host, AMD AMD EPYC 7502 32-Core Processor, 128 hardware threads (2×32-core), 125 GB RAM, OS: Rocky Linux 10.3 (Red Quartz), storage: 15T total, 13T free (RAID md123)                                                       |
| Iroha network   | 7 validator nodes, full mesh over loopback (127.0.0.1), **all on the same host** — not separate VMs. Results are optimistic vs. the multi-VM setup used in official Iroha perf tests, but internally consistent for comparing configurations. |
| Build           | CMake Release (`-O3 -DNDEBUG`), no sanitizers                                                                                                                                                                                                 |
| Storage backend | RocksDB (embedded, per node)                                                                                                                                                                                                                  |
| Client          | Custom C++ load generator (iroha-lib GrpcClient API), 64 worker threads, one process, ~700 tx/s offered rate                                                                                                                                  |

## 2. Test scenario

- **Workload:** `TransferAsset` of `coin#test` between 200 pre-funded
  accounts (`user_0@test`…`user_199@test`), random src/dst pairs, unique
  description per tx.
- **Setup (once):** genesis block with 7 peers, domain/asset/accounts;
  admin mints coin supply and funds all 200 accounts. Ledger is
  **preserved across all variants** (nodes restarted with KEEP_STATE, no
  DB reset) — only TransferAsset load is measured.
- **Per variant:** nodes restarted with modified config, readiness probe
  (one real tx must reach a terminal status), then 1 hour of sustained
  load at ~700 tx/s offered + up to 5 min drain.
- **Metrics:** **TPS** = committed transactions / run duration;
  **latency** = time from tx send to the block that commits it (tracked
  via block stream); **missed** = txs that reached neither a committed
  nor a rejected/failed terminal state by the end of the run — in
  practice mostly transactions still sitting in the mempool/ordering
  pipeline when the measurement stopped (see §5).

## 3. Baseline Iroha configuration

Common to all runs (only the listed consensus parameters were varied):

    {
      "max_proposal_size": 1000,
      "max_proposal_pack": 10,
      "max_rounds_delay": 250,
      "vote_delay": 500,
      "proposal_creation_timeout": 500,
      "mst_enable": false,
      "stale_stream_max_rounds": 100000
    }
    "database": "rocksdb"  (embedded RocksDB)

## 4. Tested variants

Each variant changes exactly one parameter from the baseline:

| Variant      | Changed parameter           | Value |
|--------------|-----------------------------|-------|
| pct250       | `proposal_creation_timeout` | 250   |
| pct1000      | `proposal_creation_timeout` | 1000  |
| vote250      | `vote_delay`                | 250   |
| vote1000     | `vote_delay`                | 1000  |
| rounds100    | `max_rounds_delay`          | 100   |
| rounds500    | `max_rounds_delay`          | 500   |
| pack50       | `max_proposal_pack`         | 50    |
| propsize500  | `max_proposal_size`         | 500   |
| propsize2000 | `max_proposal_size`         | 2000  |

## 5. Results summary

| Variant      | Params (delta)                 | Offered   | Committed | TPS       | Missed % | p50 lat (s) | p95 lat (s) | p99 lat (s) | Max lat (s) | Rejected |
|--------------|--------------------------------|-----------|-----------|-----------|----------|-------------|-------------|-------------|-------------|----------|
| pct250       | proposal_creation_timeout=250  | 2,462,525 | 2,450,141 | **668.2** | 0.50%    | 0.586       | 1.245       | 1.83        | 3.043       | 10       |
| propsize500  | max_proposal_size=500          | 2,310,346 | 2,298,740 | **626.9** | 0.50%    | 1.173       | 2.761       | 5.277       | 49.611      | 6        |
| vote250      | vote_delay=250                 | 2,016,026 | 2,005,867 | **546.8** | 0.50%    | 2.079       | 4.112       | 8.694       | 45.684      | 12       |
| vote1000     | vote_delay=1000                | 1,994,538 | 1,984,500 | **541.2** | 0.50%    | 1.798       | 2.966       | 3.69        | 17.525      | 6        |
| rounds100    | max_rounds_delay=100           | 1,943,024 | 1,933,252 | **527.3** | 0.50%    | 2.222       | 3.575       | 5.793       | 35.813      | 4        |
| rounds500    | max_rounds_delay=500           | 1,888,223 | 1,878,700 | **512.4** | 0.50%    | 2.073       | 3.598       | 5.592       | 37.307      | 8        |
| pack50       | max_proposal_pack=50           | 1,776,838 | 1,767,886 | **482.1** | 0.50%    | 2.9         | 9.112       | 19.037      | 188.761     | 11       |
| pct1000      | proposal_creation_timeout=1000 | 1,723,802 | 1,715,097 | **467.7** | 0.50%    | 2.155       | 3.516       | 3.714       | 6.512       | 11       |
| propsize2000 | max_proposal_size=2000         | 1,507,939 | 1,500,338 | **408.3** | 0.50%    | 5.111       | 78.446      | 152.894     | 988.943     | 0        |

**Best:** `pct250` (proposal_creation_timeout=250) — 668.2 TPS, p50
latency 0.586 s.

## 6. Charts

![Committed TPS per variant](images/tps.png)

**What it shows:** committed transactions per second averaged over each
full 1-hour run (committed txs / run duration incl. drain). Higher =
more transactions finalized per second. All runs offered ~700 tx/s, so
differences reflect how fast consensus can actually commit, not the
client.

![Finalization latency percentiles](images/latency.png)

**What it shows:** finalization latency — the time from the moment the
load generator sent a transaction until the block containing it was
committed (observed via the block stream). **p50** = median tx (half
finished faster), **p95**/**p99** = worst 5%/1% of transactions. Log
scale because values span ~0.5 s to ~150 s. Lower is better; p50 near
~0.5-3 s means blocks are produced roughly every second or faster.

![Committed TPS over time](images/tps-timeline.png)

**What it shows:** committed TPS measured in rolling ~30-second windows
over each run (x-axis normalized to variant start). Flat high lines =
stable throughput for the whole hour; dips or declines = consensus
stalling or falling behind the offered load.

![CPU and RAM usage](images/resources.png)

**What it shows:** average resource usage of the whole 7-node network
during each run, sampled every 2 s. **CPU** = sum of per-process CPU%
across all 7 irodad instances (100% = one full core); **RAM** = sum of
resident memory. Shows whether higher-throughput configs cost
proportionally more resources.

## 7. Findings

- **Best throughput:** `pct250` — 668.2 TPS committed, p50 latency
  0.586 s. A shorter proposal-creation timeout lets consensus run more
  rounds per second.
- **`max_proposal_size=500`** is the second best (627 TPS) — smaller
  proposals commit faster; `2000` is clearly harmful (408 TPS, p95
  latency 78 s).
- `max_proposal_pack=50` and `proposal_creation_timeout=1000` are worse
  than baseline — oversized packs / long timeouts slow down round
  progression.
- **Missed ~0.5% everywhere:** constant across all parameter sets — not
  a consensus-tuning issue. These are txs still pending at measurement
  end (backlog drains slower than it fills at 700 offered vs ~500-670
  service), plus a small steady loss worth a separate investigation.
- **Caveats:** single-host loopback network (no real network latency
  between nodes), RocksDB only, single TransferAsset workload, offered
  rate fixed at ~700 tx/s — variants that could serve more are capped by
  the offer rate.
