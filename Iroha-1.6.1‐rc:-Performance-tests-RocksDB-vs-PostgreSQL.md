Tests of tag: https://github.com/baziorek/iroha1-cpp/releases/tag/1.6.1-rc1

Follow-up to [Performance tests of Iroha 1.6.1-rc1](Performance-tests-of-Iroha-1.6.1%E2%80%90rc1) (consensus parameter
sweep, RocksDB/7 nodes, custom baseline). This run uses the **official
Iroha 1.3.0 performance-test baseline config** and additionally covers
**PostgreSQL** (untuned + tuned) at 2/4/7 nodes.

Source report: `results/benchmark_report.html` (generated 2026-12-02).
irodad 1.6.1-rc1 (@56b7d035b2), CMake Release `-O3 -DNDEBUG`, no sanitizers.

---

# Iroha 1.6.1-rc1 — benchmark report: RocksDB vs PostgreSQL (2/4/7 nodes)

Workload: `TransferAsset` of `coin#test` between 200 funded accounts via
custom C++ load generator (iroha-lib gRPC), ~700 tx/s offered, 64 worker
threads, 1h per variant + drain. Baseline consensus config = official
Iroha 1.3.0 performance-test configuration. Ledger preserved across
variants of a run (KEEP_STATE); fresh ledger per topology/backend run.

## 1. Test environment

| Item | Value |
|------|-------|
| Server | Single bare-metal host: AMD EPYC 7502 (2×32-core, 128 hardware threads), 125 GB RAM, Rocky Linux 10.3, 15 TB RAID (md123) |
| Network | 2 / 4 / 7 validator nodes, full mesh over loopback (127.0.0.1) — **all on the same host**, not separate VMs. Results are optimistic vs. the multi-VM setup of official Iroha perf tests, but internally consistent for backend/topology/parameter comparisons. |
| Build | CMake Release (`-O3 -DNDEBUG`), no sanitizers |
| Storage backends | RocksDB embedded per node; **PostgreSQL 15** in a rootless podman container, one database per node (`iroha_node0..6`) + shared maintenance DB. `max_prepared_transactions=200` (required by Iroha for atomic block writes). Two PG configurations tested: **untuned** (alpine defaults: `shared_buffers=128MB`, `work_mem=4MB`, `max_connections=100`) and **tuned** (see §3b). |
| Client | Custom C++ load generator (iroha-lib GrpcClient), 64 worker threads, one process, ~700 tx/s offered |

## 2. Test scenario

- **Workload:** `TransferAsset` of `coin#test` between 200 pre-funded
  accounts (`user_0@test`…`user_199@test`), random src/dst pairs, unique
  description per tx.
- **Setup (once per run):** genesis block with N peers, domain/asset/accounts;
  admin mints coin supply and funds all 200 accounts.
- **Per variant:** restore baseline config → apply parameter overrides →
  restart all nodes (KEEP_STATE: ledger preserved, **mempool is not** —
  pending transactions are lost on restart) → readiness probe (one real tx
  must reach a terminal status; variant skipped on failure) → 1h sustained
  load @ ~700 tx/s + up to ~9 min drain/reconcile.
- **Metrics:** **TPS** = committed txs / total run duration; **latency** =
  send → commit block (via block stream), reported as p50/p95/p99;
  **missed** = txs in neither committed nor rejected/failed terminal state
  at measurement end — in practice almost entirely transactions still queued
  in the ordering pipeline. Under overload (offered 700 ≫ service
  ~85-670) "missed" is dominated by backlog, and those txs do not survive
  node restarts, so they represent real client-visible loss unless
  resubmitted.

## 3. Baseline configuration

### 3a. Official Iroha 1.3.0 performance-test config (used as baseline for all runs)

    {
      "max_proposal_size": 1000,
      "max_proposal_pack": 10,
      "max_rounds_delay": 250,
      "vote_delay": 500,
      "proposal_creation_timeout": 500,
      "mst_enable": true,
      "mst_expiration_time": 1440,
      "stale_stream_max_rounds": 5
    }
    "database": rocksdb | postgres (per run)

Notes for reviewers familiar with the codebase:

- The 1.3.0 config sets `proposal_delay: 1000` — that key no longer exists
  in 1.6.1. The effective proposal delay is now
  `proposal_creation_timeout × 2 = 1000 ms` — identical timing.
- **MST is alive in 1.6.1** — it is *not* a removed module. Transactions
  without full quorum signatures are held in ordering and wait for further
  signatures (`BatchesCache::insert` → `insertMSTCache` →
  `mergeSignaturesInBatch`; on quorum → `kEnoughSignaturesCollected`, on
  timeout → `kMstExpired`, surfaced to clients as `MST_PENDING` /
  `MST_EXPIRED` tx statuses). What is dead are only the **config knobs**:
  `mst_enable`/`mst_support`, `mst_expiration_time` and
  `max_rounds_delay` are still parsed into `IrohadConfig` but never read —
  `BatchesCache` is default-constructed with a hardcoded
  `expiration_range = 1440 min`, so MST cannot be disabled or re-timed via
  config (the official `mst_expiration_time=1440` coincides with the
  hardcoded value anyway — no effect on these results). Worth an upstream
  issue: either wire the config through or drop it from the loader.

### 3b. PostgreSQL server tuning

| Setting | Untuned (alpine default) | Tuned |
|---------|--------------------------|-------|
| shared_buffers | 128MB | 2GB |
| work_mem | 4MB | 32MB |
| effective_cache_size | 4GB | 8GB |
| maintenance_work_mem | 64MB | 512MB |
| max_connections | 100 | 200 |
| checkpoint_timeout / max_wal_size | 5min / 1GB | 15min / 4GB |
| wal_compression | off | on |
| random_page_cost / effective_io_concurrency | 4 / 1 | 1.1 / 200 |
| max_prepared_transactions | 200 | 200 |

Tuned values chosen for the 125 GB host; `max_connections` raised because
each irodad holds a pool of 10 connections (7 nodes ≈ 70 + headroom). Both
runs use the same per-node database layout.

## 4. Tested variants

Each variant changes exactly one parameter from the baseline:

| Variant | Changed parameter | Value |
|---------|-------------------|-------|
| baseline | — (official config) | — |
| pct250 | `proposal_creation_timeout` | 250 |
| pct1000 | `proposal_creation_timeout` | 1000 |
| vote250 | `vote_delay` | 250 |
| vote1000 | `vote_delay` | 1000 |
| rounds100 | `max_rounds_delay` | 100 |
| rounds500 | `max_rounds_delay` | 500 |
| pack50 | `max_proposal_pack` | 50 |
| propsize500 | `max_proposal_size` | 500 |
| propsize2000 | `max_proposal_size` | 2000 |

## 5. Headline results

| Backend | Nodes | Baseline TPS | Best variant | Best TPS | Baseline p50 (s) | Best p50 (s) |
|---------|-------|--------------|--------------|----------|------------------|--------------|
| RocksDB | 2 | 559.9 | pct250 | 666.6 | 1.30 | 0.61 |
| RocksDB | 4 | 560.6 | pct250 | 661.5 | 1.32 | 0.59 |
| RocksDB | 7 | 557.8 | pct250 | 645.3 | 1.46 | 0.65 |
| PostgreSQL (untuned) | 2 | 243.9 | baseline | 243.9 | 39.72 | 39.72 |
| PostgreSQL (untuned) | 4 | 138.5 | baseline | 138.5 | 65.47 | 65.47 |
| PostgreSQL (untuned) | 7 | 84.9 | baseline | 84.9 | 102.16 | 102.16 |
| PostgreSQL (tuned) | 7 | 220.5 | baseline | 220.5 | 51.22 | 51.22 |

## 6. Charts

![Committed TPS of the official-baseline config vs validator count](images/backend-tps-vs-nodes.png)

**What it shows:** committed TPS of the unmodified official-1.3.0-baseline
config vs validator count. RocksDB is flat (~560); untuned PostgreSQL
collapses with more nodes (244→85); tuned PG at 7 nodes reaches ~220.

![Peak committed TPS per topology (best parameter variant)](images/best-variant-per-topology.png)

**What it shows:** peak committed TPS per topology (best parameter
variant). pct250 wins on RocksDB everywhere; on untuned PG baseline is
best; on tuned PG pct250 nearly matches baseline.

![Every variant per topology, log scale](images/all-variants-log.png)

**What it shows:** every variant per topology, log scale. Missing bar =
variant skipped (probe failure: pg-4 propsize2000) or not run
(pg-7-tuned propsize2000; pg-7-tuned propsize500 killed by host reboot).

![Effect of postgres.conf tuning at 7 nodes](images/pg-tuning-effect.png)

**What it shows:** effect of postgres.conf tuning at 7 nodes. Baseline
improves ~2.6× (85→220 TPS); aggressive variants still collapse — the
bottleneck is the per-block commit path, not just buffer sizing.

![Same workload and variants as the previous benchmark](images/vs-previous-benchmark.png)

**What it shows:** same workload and variants as the earlier benchmark
([Performance tests of Iroha 1.6.1-rc1](Performance-tests-of-Iroha-1.6.1%E2%80%90rc1)), which used a custom baseline
config on RocksDB/7 nodes. The new RocksDB-7 numbers (official 1.3.0
baseline) are directly comparable per variant; PG series show the same
parameters on PostgreSQL.

![Official Iroha 1.3.0 release-test ATPS vs our baseline committed TPS](images/vs-official-1.3.0.png)

**What it shows:** official Iroha 1.3.0 release-test ATPS (separate VMs,
3-8 dedicated vCPU per node, ATPS = average over the middle 30 min of a
longer run) vs our baseline committed TPS (single host, shared CPU, 1h
incl. drain). Not directly comparable — shown for order-of-magnitude
context only. Notably our tuned-PG 7-node baseline (~220) lands close to
the official PG figures (~197-243), while untuned PG (~85-244) is below
them; RocksDB is in the same ballpark as official Config A/B.

![Additional overview chart](images/chart7.png)

![Additional overview chart](images/chart8.png)

## 7. Full results per run

TPS = committed / total run duration (incl. drain). Missed% = missed /
offered. Skipped variants are shown struck-through where data is absent.

### RocksDB, 2 nodes

| variant | committed | offered | TPS | missed % | p50 s | p95 s | p99 s |
|---------|-----------|---------|-----|----------|-------|-------|-------|
| baseline | 2,052,927 | 2,063,316 | 559.9 | 0.5% | 1.30 | 2.31 | 2.69 |
| pct250 | 2,444,276 | 2,456,634 | 666.6 | 0.5% | 0.61 | 1.01 | 1.40 |
| pct1000 | 1,700,767 | 1,709,392 | 463.8 | 0.5% | 2.08 | 3.44 | 3.56 |
| vote250 | 1,911,212 | 1,920,877 | 521.3 | 0.5% | 1.55 | 4.26 | 8.92 |
| vote1000 | 1,845,313 | 1,854,672 | 503.3 | 0.5% | 1.78 | 3.10 | 3.78 |
| rounds100 | 1,799,245 | 1,808,348 | 490.7 | 0.5% | 1.94 | 3.65 | 11.59 |
| rounds500 | 1,852,390 | 1,861,786 | 505.2 | 0.5% | 1.77 | 3.00 | 3.65 |
| pack50 | 1,739,786 | 1,748,597 | 474.5 | 0.5% | 2.29 | 11.69 | 18.79 |
| propsize500 | 2,272,955 | 2,284,448 | 619.9 | 0.5% | 7.74 | 155.07 | 532.18 |
| propsize2000 | 1,297,812 | 1,304,335 | 354.0 | 0.5% | 6.76 | 130.16 | 194.58 |

### RocksDB, 4 nodes

| variant | committed | offered | TPS | missed % | p50 s | p95 s | p99 s |
|---------|-----------|---------|-----|----------|-------|-------|-------|
| baseline | 2,055,704 | 2,066,109 | 560.6 | 0.5% | 1.32 | 2.30 | 2.71 |
| pct250 | 2,425,580 | 2,437,835 | 661.5 | 0.5% | 0.59 | 0.94 | 3.09 |
| pct1000 | 1,694,672 | 1,703,264 | 462.2 | 0.5% | 2.16 | 3.56 | 4.76 |
| vote250 | 1,922,291 | 1,932,015 | 524.1 | 0.5% | 1.69 | 16.04 | 74.83 |
| vote1000 | 1,888,585 | 1,898,162 | 515.1 | 0.5% | 1.93 | 3.12 | 3.73 |
| rounds100 | 1,841,043 | 1,850,381 | 500.8 | 0.5% | 2.40 | 29.21 | 50.54 |
| rounds500 | 1,834,620 | 1,843,914 | 500.4 | 0.5% | 1.91 | 3.08 | 3.39 |
| pack50 | 1,798,724 | 1,807,825 | 490.6 | 0.5% | 2.27 | 6.74 | 12.84 |
| propsize500 | 2,295,700 | 2,307,295 | 626.1 | 0.5% | 0.97 | 1.41 | 4.20 |
| propsize2000 | 1,525,531 | 1,533,261 | 416.1 | 0.5% | 3.51 | 7.97 | 10.43 |

### RocksDB, 7 nodes

| variant | committed | offered | TPS | missed % | p50 s | p95 s | p99 s |
|---------|-----------|---------|-----|----------|-------|-------|-------|
| baseline | 2,045,218 | 2,055,568 | 557.8 | 0.5% | 1.46 | 2.50 | 2.82 |
| pct250 | 2,366,079 | 2,378,015 | 645.3 | 0.5% | 0.65 | 2.00 | 3.31 |
| pct1000 | 1,865,088 | 1,874,556 | 508.6 | 0.5% | 2.19 | 3.39 | 3.56 |
| vote250 | 1,921,234 | 1,930,952 | 524.0 | 0.5% | 2.47 | 21.96 | 41.22 |
| vote1000 | 1,893,853 | 1,903,447 | 516.5 | 0.5% | 1.97 | 3.28 | 4.54 |
| rounds100 | 1,868,920 | 1,878,402 | 509.8 | 0.5% | 1.96 | 3.23 | 3.79 |
| rounds500 | 1,834,177 | 1,843,471 | 500.2 | 0.5% | 2.45 | 3.72 | 4.83 |
| pack50 | 1,773,159 | 1,782,144 | 483.6 | 0.5% | 3.01 | 10.43 | 27.44 |
| propsize500 | 2,230,186 | 2,241,455 | 608.0 | 0.5% | 3.21 | 14.61 | 37.28 |
| propsize2000 | 1,435,760 | 1,443,019 | 391.6 | 0.5% | 4.91 | 18.08 | 35.58 |

### PostgreSQL (untuned), 2 nodes

| variant | committed | offered | TPS | missed % | p50 s | p95 s | p99 s |
|---------|-----------|---------|-----|----------|-------|-------|-------|
| baseline | 952,125 | 2,517,408 | 243.9 | 62.2% | 39.72 | 112.34 | 762.96 |
| pct250 | 518,773 | 2,506,979 | 132.9 | 79.3% | 77.55 | 230.61 | 1346.02 |
| pct1000 | 450,233 | 2,487,162 | 115.3 | 81.9% | 90.27 | 321.12 | 1529.12 |
| vote250 | 380,237 | 2,485,211 | 97.4 | 84.7% | 108.89 | 378.34 | 2322.46 |
| vote1000 | 359,186 | 2,492,582 | 91.8 | 85.6% | 115.56 | 317.18 | 1845.26 |
| rounds100 | 334,677 | 2,465,498 | 85.7 | 86.4% | 118.56 | 380.54 | 1698.81 |
| rounds500 | 311,252 | 2,469,775 | 79.7 | 87.4% | 129.91 | 352.32 | 2130.00 |
| pack50 | 299,925 | 2,438,708 | 76.7 | 87.7% | 574.67 | 1134.52 | 1353.91 |
| propsize500 | 265,138 | 2,504,639 | 67.9 | 89.4% | 78.30 | 644.37 | 2380.50 |
| propsize2000 | 313,184 | 2,308,999 | 80.2 | 86.4% | 243.36 | 547.55 | 1783.22 |

### PostgreSQL (untuned), 4 nodes

| variant | committed | offered | TPS | missed % | p50 s | p95 s | p99 s |
|---------|-----------|---------|-----|----------|-------|-------|-------|
| baseline | 540,994 | 2,508,376 | 138.5 | 78.4% | 65.47 | 294.88 | 969.72 |
| pct250 | 280,831 | 2,465,401 | 71.9 | 88.6% | 155.43 | 529.95 | 908.74 |
| pct1000 | 192,231 | 2,382,951 | 49.2 | 91.9% | 207.65 | 470.51 | 1344.02 |
| vote250 | 170,186 | 2,320,416 | 43.6 | 92.7% | 237.02 | 447.26 | 1335.37 |
| vote1000 | 160,890 | 2,272,845 | 41.2 | 92.9% | 294.81 | 1395.95 | 2305.24 |
| rounds100 | 4,229 | 2,439,449 | 1.2 | 99.8% | 54.72 | 119.10 | 120.19 |
| rounds500 | 5,029 | 2,437,361 | 1.4 | 99.8% | 104.42 | 176.43 | 178.08 |
| pack50 | 6,168 | 2,372,138 | 1.7 | 99.7% | 106.93 | 183.16 | 185.82 |
| propsize500 | 20,310 | 2,327,551 | 5.5 | 99.1% | 237.65 | 471.62 | 787.24 |
| propsize2000 | — (skipped — probe failed) | | | | | | |

### PostgreSQL (untuned), 7 nodes

| variant | committed | offered | TPS | missed % | p50 s | p95 s | p99 s |
|---------|-----------|---------|-----|----------|-------|-------|-------|
| baseline | 331,673 | 2,485,013 | 84.9 | 86.7% | 102.16 | 384.37 | 798.36 |
| pct250 | 10,110 | 2,512,282 | 2.8 | 99.6% | 80.74 | 159.99 | 182.86 |
| pct1000 | 26,502 | 2,499,784 | 7.2 | 98.9% | 181.17 | 426.97 | 580.22 |
| vote250 | 14,104 | 2,509,632 | 3.8 | 99.4% | 181.51 | 399.42 | 447.80 |
| vote1000 | 30,306 | 2,490,346 | 8.3 | 98.8% | 266.17 | 511.45 | 715.55 |
| rounds100 | 14,163 | 2,505,428 | 3.9 | 99.4% | 146.82 | 320.93 | 353.91 |
| rounds500 | 7,063 | 2,511,578 | 1.9 | 99.7% | 154.92 | 237.53 | 241.70 |
| pack50 | 110,235 | 2,258,432 | 29.7 | 95.1% | 1075.67 | 2265.06 | 2705.71 |
| propsize500 | 175 | 2,510,349 | 0.0 | 100.0% | 17.04 | 17.16 | 17.17 |
| propsize2000 | 50,262 | 2,383,577 | 13.7 | 97.9% | 477.78 | 1071.66 | 1232.83 |

### PostgreSQL (tuned), 7 nodes

| variant | committed | offered | TPS | missed % | p50 s | p95 s | p99 s |
|---------|-----------|---------|-----|----------|-------|-------|-------|
| baseline | 861,321 | 2,518,049 | 220.5 | 65.8% | 51.22 | 349.48 | 1471.55 |
| pct250 | 834,087 | 2,517,658 | 213.6 | 66.9% | 50.89 | 306.40 | 1195.35 |
| pct1000 | 597,281 | 2,511,451 | 152.9 | 76.2% | 57.55 | 216.58 | 521.87 |
| vote250 | 271,840 | 2,502,324 | 69.6 | 89.1% | 140.13 | 366.17 | 779.48 |
| vote1000 | 242,611 | 2,502,102 | 62.1 | 90.3% | 156.35 | 391.05 | 901.79 |
| rounds100 | 219,915 | 2,495,308 | 56.3 | 91.2% | 175.09 | 523.49 | 897.67 |
| rounds500 | 199,672 | 2,484,674 | 51.1 | 92.0% | 196.04 | 717.45 | 1603.66 |
| pack50 | 144,235 | 2,330,008 | 7.5 | 93.8% | 739.22 | 1813.43 | 2223.21 |
| propsize500 | — (killed by host reboot) | | | | | | |
| propsize2000 | — (not run — host reboot) | | | | | | |

## 8. Comparison with previous benchmark

The earlier benchmark ([Performance tests of Iroha 1.6.1-rc1](Performance-tests-of-Iroha-1.6.1%E2%80%90rc1), Nov 27)
ran the same workload and the same 9 variants on RocksDB/7 nodes but with
a custom baseline: `max_proposal_size=1000, max_proposal_pack=10,
max_rounds_delay=250, vote_delay=500, proposal_creation_timeout=500,
mst_enable=false, stale_stream_max_rounds=100000`. Differences vs the
official 1.3.0 baseline used now: `stale_stream_max_rounds=100000` (vs 5)
and `mst_enable=false` (dead param anyway).

| Variant | Prev TPS | Prev p50 | RocksDB-7 TPS | Δ% | PG-7 untuned TPS | PG-7 tuned TPS |
|---------|----------|----------|---------------|-----|------------------|----------------|
| pct250 | 668.2 | 0.586 | 645.3 | -3.4% | 2.8 | 213.6 |
| pct1000 | 467.7 | 2.155 | 508.6 | +8.7% | 7.2 | 152.9 |
| vote250 | 546.8 | 2.079 | 524.0 | -4.2% | 3.8 | 69.6 |
| vote1000 | 541.2 | 1.798 | 516.5 | -4.6% | 8.3 | 62.1 |
| rounds100 | 527.3 | 2.222 | 509.8 | -3.3% | 3.9 | 56.3 |
| rounds500 | 512.4 | 2.073 | 500.2 | -2.4% | 1.9 | 51.1 |
| pack50 | 482.1 | 2.9 | 483.6 | +0.3% | 29.7 | 7.5 |
| propsize500 | 626.9 | 1.173 | 608.0 | -3.0% | 0.0 | — |
| propsize2000 | 408.3 | 5.111 | 391.6 | -4.1% | 13.7 | — |

Per-variant deltas between the two RocksDB-7 runs are within run-to-run
noise (±5-8%) except `propsize2000` and `pack50`, which vary more —
consistent with those variants operating near a collapse threshold where
small timing differences matter.

## 9. Comparison with official Iroha 1.3.0 release test

Official test (lf-hyperledger wiki, Release 1.3.0): each node on a
separate VM with dedicated vCPUs, ATPS = committed txs averaged over the
middle 30 min. Our test: single host, shared 128 threads across all
nodes, 1h runs including drain. The numbers are not directly comparable —
different hardware isolation, measurement window and client — shown for
order-of-magnitude sanity.

| Official config | Topology | RocksDB ATPS | Postgres ATPS | Our baseline TPS (same topology) |
|-----------------|----------|--------------|---------------|----------------------------------|
| Config A (7n × 3 vCPU, 2 GB) | 7 nodes | 395 | 197 | RocksDB 557.8; PG 84.9 (tuned: 220.5) |
| Config B (4n × 4 vCPU, 2 GB) | 4 nodes | 420 | 243 | RocksDB 560.6; PG 138.5 |
| Config C (4n × 8 vCPU, 5 GB) | 4 nodes | 930 | 236 | RocksDB 560.6; PG 138.5 |

## 10. Findings

- **RocksDB vs PostgreSQL:** RocksDB delivers ~3-6× higher committed TPS
  at every topology (7 nodes: 558 vs 85 baseline). PostgreSQL untuned
  degrades with node count (244→138→85 for 2→4→7 nodes) — per-node
  connection pools (10 conns each), per-block prepared transactions and
  WAL pressure compound.
- **PG tuning matters (~2.6×):** sane `postgres.conf` (`shared_buffers=2GB`,
  `work_mem=32MB`, `max_connections=200`, `wal_compression`) lifts the
  7-node baseline from ~85 to ~220 TPS — close to official-test PG
  numbers. Untuned alpine defaults are a worst-case, not representative of
  a real deployment.
- **Best consensus variant on RocksDB:**
  `proposal_creation_timeout=250` (pct250) wins at every topology:
  ~645-667 TPS (+15% vs baseline) with ~2-4× lower p50 latency
  (~0.6 s vs ~1.3-1.5 s).
- **PostgreSQL prefers conservative timings:** on untuned PG the baseline
  is best; tightening proposal/vote delays starves the slow commit path
  and collapses throughput to single digits. On tuned PG, pct250 nearly
  matches baseline — the faster commit path can finally keep up with
  aggressive round timing.
- **Harmful variants everywhere:** `max_proposal_size=2000` is the worst
  on RocksDB (~350-416 TPS, p95 latency tens of seconds) and
  `max_proposal_pack=50` is pathological on tuned PG (window TPS ~0-33,
  multi-thousand-second latencies, ~5 h drain).
- **Missed txs:** ~0.5% steady loss on RocksDB at all settings (separate
  issue worth investigating); on PG "missed" is dominated by backlog
  (offered 700 ≫ service TPS) — those txs are dropped on restart and
  would drain at the same service rate anyway, i.e. they are effectively
  lost for the client.
- **vs previous benchmark:** per-variant RocksDB-7 results reproduce
  within noise; ranking unchanged (pct250 best, propsize2000 worst).

**Caveats:** single-host loopback (no inter-node network latency), all
nodes share one 128-thread CPU, PG tuned config is one reasonable setting
not an exhaustive tuning exercise, single TransferAsset workload, offered
rate capped at ~700 tx/s so RocksDB variants that could go higher are
offer-limited.
