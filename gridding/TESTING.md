# TESTING.md (gridding/)

Testing tiers and findings for the gridding pipeline. Tiny fixture, then
bench, then production (root CLAUDE.md: the allocation is finite).

## Tier 1: fixture (login node, no allocation)

- **Data:** `validation/stage_fixture.py` copies TROPOMI orbits 14067-14069
  (2020-06-30 21:51 to 2020-07-01 ~03:00 UTC, 2,503,245 rows; orbit 14068
  crosses midnight, so a day edge and a month edge) out of the finalized L2
  stores at `v8.1-verified-20261018` into 14 small L2 stores tagged
  `fixture-20261110`, under
  `/glade/derecho/scratch/kheyblom/data/wisosat/fixture/gridding/l2/tropomi`
  (since 2026-11-11 `.../fixture/gridding/zarr/tropomi/l2`, beside the
  fixture's `l3/spatial/` and `l3/temporal/`).
  12 s.
- **Config:** `config/tropomi/config_grid_fixture.yaml`: 1° and EASE 25 km,
  day / 3day / month (6 targets, 102 stores per layout), one period per
  commit so two days make two append commits, 60-row rechunk blocks.
- **Test:** `validation/test_pipeline.py`, 9 cases (see its docstring).
  The verifier is watched failing: the same stores checked under a stricter
  H2O threshold must fail.

### Results

- **2026-11-10: 8 cases passed, 5.0 min** (login node). Build 26 s; spatial
  verify 1.8 min (2,822 checks: 10 sampled periods, every cell); rechunk
  1.1 min; temporal verify 5 s (4,012 checks).
- **2026-11-11: 9 cases passed** (login node), with case 9 `--relocate`
  added for the move to `zarr/<product>/{l2,spatial,temporal}/`. The fixture
  was moved by `mv` to that layout first. Case 9 moves both layouts to
  another root: `--status` reports stale paths; `--relocate` rewrites them;
  a second run does nothing; the tag keeps the old paths; values are
  unchanged; verify structure passes at the new root; then the layouts are
  moved back and relocated.
- **2026-11-10, method carried over intact:** the pipeline's 1° grid of the
  full UTC day 2020-07-01 from the production L2 stores, against the
  decided drafting code (`notebooks/drafting/tropomi_tools.py`
  `daily_overlaps` / `daily_statistics`, which the user reviewed): the same
  39,907 occupied cells and counts; δD, standard error, n_eff, H2O,
  coverage and footprint area within 1e-9 relative; spread within 8e-6 ‰
  absolute (float rounding in one-footprint cells, where it is 0). Day:
  11,963,030 rows, 3,360,002 pass `clear_or_low_cloud`, 22 over the H2O
  threshold, 4 polar, 3,359,976 gridded (the notes' 3,359,980 counts the 4
  polar ones). Grid of one day at 1° on a login node: 42 s including the
  read.

- **2026-11-25: 15 cases passed** (login node, ~7 min), with case 9b,
  `test_rename` (request W1: every gridded name carries its set). The first
  run failed there: a second `finalize --attrs --apply` with nothing to
  change raised icechunk's empty-commit error (never exercised before);
  `--attrs` now skips a store whose attributes already match.
- **2026-11-13: 14 cases passed** (login node, ~7 min), with the AIRS
  fixture and cases 10-14 added (below). The nine TROPOMI cases passed
  unchanged after each engine change of the day (three runs).

### AIRS fixture (the profile method, 2026-11-13)

- **Data:** the same script stages AIRS v1 RS 2014-04-04 .. 04-08 (5,605
  rows) out of the finalized L2 stores into 13 small stores under
  `.../fixture/gridding/zarr/airs/l2`: tagged `fixture-20261113`, the four
  footprint stores `fixture-20261113-footprint` (a tag per store, as in
  production). 04-05 and 04-06 hold 12 and 13 retrievals: too few for the
  footprint model's orbit-phase fit.
- **Config:** `config/airs_rs/config_grid_fixture.yaml`: 1°, day / 3day (2
  targets, 64 stores per layout), key `nomenclature-key_grid_tropess.md`.
- **Cases 10-14:** units (column operator against a 200,000-step
  integral, the Summary boundary at DOF exactly 1.1, store-set names, tags
  per store); build (level dimension, counts by level, 3-day sums equal to
  their days', the carried phases); verify, and the daytime selection made
  to fail it; finalize, rechunk, temporal verify; the daytime store set
  built beside the full one and verified.
- **Results:** build 13 s (7 days, 32 + 32 stores); spatial verify 15 s
  (1,848 checks: every cell of 4 day and 3 three-day periods); temporal
  verify 3,928 checks.

### Findings (2026-11-13)

1. **Both orbit-phase fits must reach the least-squares minimum itself**
   (found on the fixture 2026-11-13, fixed after the bench 2026-11-14). The
   footprints depend on a fitted orbit phase, which the build fits by
   Gauss-Newton on spherical trigonometry and the verifier by scipy on unit
   vectors. The misfit is not zero at the minimum (~0.1°), so a fit with
   one-sided differences settles off it, and scipy with a badly scaled
   phase rate stopped early: the two phases differed by 1e-7° on RS and up
   to 6e-5° on an FS day. Sums then agreed only to 1e-8, and on the FS
   bench 7 of 972 checks failed (coverage of sliver overlaps on every
   sampled day, a kernel-diagonal mean near zero; absolute differences
   ~2e-8). With central differences run until the steps vanish, and the
   phase rate scaled by the scans' half-span in the verifier, the phases
   agree to ~1e-9° and the sums pass at 1e-10 (fail at 1e-11): the default
   `SUM_RTOL` of 1e-9 holds, and no AIRS config sets `verify.sum_rtol`. A
   profile-method statistic is also allowed an absolute difference of
   `SUM_RTOL` times its largest value, for means of signed values near 0.
2. **A day's own phase fit can be badly wrong where it has few targets**
   (`../docs/products/tropess.md`, "Footprint model"): RS 2014-12-13 (10
   retrievals within 134 scans) fits a phase rate 0.5% off, which is 25 km
   in orbit height. The rule (sound fit, or the nearest sound day's
   carried over) came from this; case 11 pins it on the fixture's two tiny
   days.
3. **The approved wording of the column interpolation did not match its
   evidence** (D2, 2.1): "q and R linear in ln p" against a script that
   interpolated q and R·q. They differ by a median 2 ‰. Put to the user;
   q and HDO it is (`../airs-gridding-decisions.md`).
4. **The nominal 705.3 km height did not hold** (D1, 1.4): L1B shows
   692-720 km over the record. Put to the user; the height now comes from
   the orbit phase.

## Tier 2: bench (planned 2026-11-10)

The first TROPOMI build is **0.25° at day** (user decision 2026-11-10).

- **Measured first (login node, 2026-11-10):** one UTC day (2020-07-01) at
  0.25° in one worker: 35 s to read and grid (47 s with start-up), peak RSS
  2.1 GiB; 514,632 occupied cells (the drafting notes' number), 8,285,606
  (footprint, cell) pairs. The verifier's full-day recompute could not be
  measured there: the login node's per-user cap (~10 GiB) was already 7.1
  GiB used by VS Code extensions, and the recompute needs more than the
  rest. It is measured in the bench instead (reads are now chunk-wise with
  the selection applied while reading, and the clipping is in blocks of
  `verify.max_pairs`).
- **Config:** `config/tropomi/config_grid_bench.yaml`: production limited to
  July 2020 (31 days), bench root
  `/glade/derecho/scratch/kheyblom/data/wisosat/bench/grid/tropomi`
  (`.../bench/zarr/tropomi/l3` in the config since 2026-11-11),
  `num_workers: 16`, 5 verify sample days.
- **Jobs** (develop queue, shared node, billed per cpu):
  1. build: `NCPUS=18 MEM=64GB WALLTIME=01:00:00`;
  2. verify spatial, `AFTER` the build: `NCPUS=2 MEM=32GB WALLTIME=01:00:00`;
  3. on a login node, with the user's sign-off: finalize spatial
     (`--attrs`, `--tag bench-spatial`);
  4. rechunk: `RECHUNK=1 NCPUS=2 MEM=32GB WALLTIME=00:30:00`, then verify
     temporal.
- **To measure:** per-day cost and throughput at 16 workers, worker and
  main-process memory, commit time per 10 periods x 17 stores, store size
  per day, the verifier's cost per sampled day, and the rechunk's cost per
  store. These size production (`num_workers`, `periods_per_commit`, queue,
  walltime and the job chain over 2,945 days).

### Bench results (2026-11-10)

- **Build** (job 8142727, develop, 18 cpus, 64 GB, `a7a3402`): 31 days in
  2.9 min (walltime 3 min 18 s), 44.6 cpu-min (~86 cpu-s per day at 16
  workers, against 35 s alone on a login node), 43.8 GB peak (~2.7 GB per
  worker). Commits of 10 periods to 17 stores: 9.6 s for the first (store
  creation), then 1.5-2.1 s. 1.0-3.8 M footprints gridded a day into
  179-551 k cells; 24-173 a day over the H2O limit (T23).
- **Size:** 1,377 MiB for 31 days and 17 stores, ~44 MiB a day (float64
  sums ~3.7 MiB a day each, float32 statistics ~1.7, count ~0.5). Each
  store holds one chunk file per day: ~2,950 files per store over the
  record, at the edge of the ~2,000-3,000 per directory guidance.
- **Production estimate** (2,945 days, if throughput holds): ~4.6 h at 16
  workers on develop (two jobs chained afterany; develop caps at 6 h), ~90
  core-hours; ~130 GiB spatial plus as much temporal.
- **Verify** (job 8142728) failed at once: the submit wrapper checked the
  build's `num_workers` (16) against the verify job's 2 cpus. Fixed
  (`ba519f0`: the guard is for builds only).
- **Verify** (job 8142763, develop, 2 cpus, 32 GB): 10 min 14 s, 7.3 GB, 5
  days recomputed (~2 min each). 4 days matched in every cell; 2020-07-31
  failed in one cell: one footprint with optical thickness exactly 0.3
  (float32), which the build excludes (neither Table 1 row) and the
  verifier, casting to float64 (0.300000012), counted as low cloud. **The
  verifier was wrong** (TROPOMI T24): it now keeps float sources at their
  stored precision. The build, like the drafting code, was right. To rerun.

- **Rerun after T24** (low cloud at optical thickness >= 0.3, `fcb90c5`;
  bench root deleted first): build job 8143184, 2.8 min, 42.9 cpu-min, 45
  GB; spatial verify job 8143185, **510 checks, 0 failures**, 10.5 min, 7.8
  GB (~2 min per recomputed day). Finalize `--attrs` and `--tag
  bench-spatial` on all 17 stores.
- **Rechunk** (job 8143565, develop, 2 cpus): 17 stores x 4 blocks of 200
  rows in 3 min 16 s, 0.7 GB; ~3 s per block for 31 days. Temporal size
  1,450 MiB (spatial 1,377). **Temporal verify** (job 8143568): **1,457
  checks, 0 failures**, 38 s.
- **For production** (2,945 days, ~95 x the bench): the build ~4.6 h at 16
  workers; the rechunk reads the whole spatial store once per block of
  rows, ~5 min per block, ~5.7 h serially for 68 blocks, ~6.8 GB float64
  per 200-row block. Files per store directory: ~2,950 data chunks plus
  ~300 for each time coordinate in the spatial layout (over the ~2,000-3,000
  guidance); 36 x 72 = 2,592 tiles in the temporal layout.

### AIRS bench (2026-11-14)

One month of each stream, every overpass: RS June 2010 and FS June 2022
(`config/airs_{rs,fs}/config_grid_bench.yaml`), 1°, day, 32 stores per
layout, on develop from `4fe4f77`. A first round from `80ac59b` built and
verified RS cleanly but failed 7 of 972 FS checks: finding 1 above; its
stores were deleted (user approval) and the round repeated.

| job | what | cores | wall | result |
| --- | --- | --- | --- | --- |
| 8186532 | RS build, 30 days | 8 | 33 s | 16 s gridding, 8.6 s for the one commit of 32 stores; peak 6.2 GiB |
| 8186533 | RS verify spatial | 8 | 40 s | **972 checks, 0 failures** (5 days, every cell) |
| 8186534 | FS build, 30 days | 8 | 43 s | 30 s gridding, 6.2 s commit; peak 7.1 GiB |
| 8186535 | FS verify spatial | 8 | 51 s | **972 checks, 0 failures** |
| 8186570 | RS rechunk | 1 | 55 s | 32 stores, 5 blocks of 36 rows each |
| 8186571 | RS verify temporal | 1 | 23 s | **2,820 checks, 0 failures** |
| 8186572 | FS rechunk | 1 | 59 s | |
| 8186573 | FS verify temporal | 1 | 45 s | **2,820 checks, 0 failures** |

Under 0.1 core-hours in all (both rounds).

- **Per day, 8 workers:** RS 0.5 s (~2,000 retrievals gridded), FS 1.0 s
  (~13,000). Each worker fits the orbit phase of the AIRS days it touches
  (RS ~1 s, FS ~1.8 s a fit).
- **Sizes for the month:** spatial RS 100 MiB, FS 412 MiB; temporal RS 130
  MiB, FS 476 MiB. The level sums dominate (a float64 level store: RS 11
  MiB, FS 48 MiB).
- **Chunks (the configs' values, kept):** spatial 8 periods x 16 levels x
  the whole grid: 804 chunk files per store over the RS record, a level
  sum chunk ~3 MiB (RS) to ~12 MiB (FS) stored. Temporal the whole record
  x 1 level x 36 x 36 cells: 50 tiles, so at most 800 chunks per level
  store (675-691 written; empty tiles are not) and 50 per 2-D store,
  whatever the record's length; a level sum tile is 67 MB raw over the RS
  record.
- **Selection:** FS gridded every kept retrieval of the month; RS dropped
  16 (the masked first profile of a Standard file, R22, on the days it
  passes the selection).
- **D5's check by date** (from the L2 stores, 2026-11-14): the rows with
  DOF > 1.1 and no `dd_col_p` are exactly the declared Standard-only days:
  RS 1,939 rows on 2002-08-30 and -31; FS 54,510 on 2021-02-12, 2024-02-07,
  2024-08-05, 2025-01-12, 2025-01-24 and 2025-03-05.
- **Production estimate** (four store sets, each its own build): RS ~1.5 h
  and RS daytime ~1.2 h, FS and FS daytime ~0.7 h each, on 8 cores: ~33
  core-hours; verify (12 sampled days each), rechunk (1 core, a 10.7 GB
  buffer per block of an RS level store: ask for 48 GB) and temporal
  verify ~7 more. Stores: RS ~48 GiB, RS daytime ~24, FS ~54, FS daytime
  ~52: ~180 GiB in both layouts.

## Tier 3: production

### TROPOMI production (2026-11-11)

0.25° at day (user decision 2026-11-10), 4-day spatial chunks.

- **Build** (job 8144353, develop, 18 cpus, 64 GB, `0ebec61`): 2,945 days
  (2017-11-08 to 2025-11-30) in 281.9 min (walltime 4 h 42 min), 94.3
  cpu-hours, 43 GB peak, exit 0: ~85 core-hours billed, as the bench
  predicted. The safety job (8144354) found every store complete and did
  nothing (25 s). 134 GiB for the 17 spatial stores; per store 736 chunk
  files, 743 manifests, 247 snapshots and 247 transactions.
- **Verify spatial** (job 8144355, develop, 2 cpus): **629 checks, 0
  failures**, 28 min, 13.3 GB; 12 days recomputed in every cell (2017-11-08,
  2018-05-19, 2018-12-31, 2019-08-24, 2022-01-29, 2022-02-22, 2022-11-20,
  2022-12-27, 2023-07-24, 2024-01-20, 2024-06-24, 2025-11-30), ~2.5-3 min
  each.
- **The first sample was empty:** 2017-11-08 has no griddable observation
  (TROPOMI T25), so 11 days carried the check. The last day, 2025-11-30, is
  partial in L2 (557,280 rows; 21,378 cells).
- **Finalize spatial** (login node, user sign-off): `--attrs`, then `--tag
  v8.1-verified-20261111` on all 17 stores; `temporal.source_tag` set to it
  (`5a19e08`).
- **Rechunk** (job 8153237, develop, 2 cpus, 64 GB, `block_rows: 720`, so
  one block per store): 2 h 26 min, 4.1 cpu-hours, exit 0. The float32
  stores took ~150 s each (int32 count 74 s); the float64 sums 7-20 min
  each (420-1,188 s, erratic). Peak memory was reported at 64 GiB, the
  job's whole request: a float64 block is 24.4 GB (720 x 1,440 x 2,945 x 8
  B) before the read and encode buffers (not measured separately), so the
  sums ran at the limit, which likely explains their spread. Not a failure, but for a
  longer record or a finer grid, halve `block_rows` for the float64 stores or
  ask for more memory. Temporal stores: 134 GiB in all (as spatial), 11 GiB
  per float64 store, 2,599 chunk files each (36 x 72 = 2,592 tiles plus 7
  coordinate chunks), 3 snapshots.
- **Verify temporal** (job 8153238, afterany the rechunk, develop, 2 cpus):
  **1,513 checks, 0 failures**, 1 min 27 s, 2.1 GB; 8 tiles x 8 periods per
  store equal bit for bit to the tagged spatial store.
- **Finalize temporal** (login node, user sign-off): `--attrs`, then `--tag
  v8.1-verified-20261111` on all 17 stores; `--status` shows every store
  tagged with no attribute missing. `--gc` dry runs on both layouts: 0
  chunks, manifests or snapshots to collect, so no `--gc --apply`.
  **TROPOMI 0.25° daily is finalized.** The bench root was deleted
  2026-11-11 (user decision).

### TROPOMI 0.25° renamed to carry its set (2026-11-25, request W1)

User decisions 2026-11-25: every gridded name carries its set; the 34
stores renamed `wisosat.tropomi.v_8_1.day...` ->
`wisosat.tropomi.v_8_1.clear_or_low_cloud.day...`, verified again and tagged
anew. Code `0c4a853`; each `--apply` signed off.

- **Before:** `tools/survey/rename_evidence.py record` (login node, 1 min 55 s):
  tags, head, arrays and 2,607 chunk and manifest files per store
  (`logs/rename_tropomi_0p25_before.json`).
- **Rename:** `os.rename` of the 34 directories in place; `--relocate
  --apply` (path attributes; history "renamed from ... to ...") and `--text
  --apply` (title and summary name the set) on both layouts.
- **Check:** `rename_evidence.py check`: **34 stores, 0 failures**: the old
  names gone; every chunk and manifest file of before present at the same
  size, no new chunk file; the same arrays; the tag on the same snapshot;
  the icechunk diff from the tag to main changes group attributes only
  (`logs/rename_tropomi_0p25_check.log`).
- **Verify** (develop, 2 cpus; running beside the W2 and W3 builds): spatial
  job 8308416, **629 checks, 0 failures**, ~44 min (~4.5 min per sampled
  day, against 2.5-3 on 2026-11-11 alone on its node); temporal job
  8308417, **1,513 checks, 0 failures**: the same counts as on 2026-11-11.
- **Finalize** both layouts: `--attrs` (new `verification`, one history
  line), `--tag v8.1-verified-20261125` on all 34; `--gc` dry runs: nothing
  to collect. The stores also keep `v8.1-verified-20261111`, whose snapshot
  holds the old path attributes and text; the values are the same.

### TROPOMI 0.5° and 1°, and the `clear` set (2026-11-25..30, requests W2, W3)

Configs `e95abb0`: `config_grid_0p5_1p0.yaml` (W2: `clear_or_low_cloud` at
0.5° and 1°) and `config_grid_clear.yaml` (W3: `clear` at 0.25°, 0.5° and
1°); spatial chunks the same in cells as 0.25° (user decision). Every job on
develop; each `--apply` signed off. Tag **`v8.1-verified-20261125`** on all
170 stores, both layouts (one tag per set on both layouts, user decision
2026-11-30, though the temporal verifies ran 2026-11-30).

- **Builds** (18 cpus, 64 GB, 6 h; started at `e95abb0`, the resume jobs
  found nothing to do): 2,945 days each, 2017-11-08 to 2025-11-30.

  | set | job | wall | rows | pass quality | over a threshold | not griddable | gridded |
  | --- | --- | --- | --- | --- | --- | --- | --- |
  | W2 `clear_or_low_cloud` | 8308418 | 257.9 min | 32,657,526,234 | 9,478,601,443 | 346,139 | 26,376 | 9,478,228,928 |
  | W3 `clear` | 8308421 | 210.5 min | 32,657,526,234 | 2,773,267,445 | 22,837 | 22,224 | 2,773,222,384 |

  W2's counts equal the 0.25° build's (`logs/grid_tropomi.log`) in every
  column: the same selection, read independently of the grid. 0 missing an
  input. Both ran beside each other and the W1 verifies, ~4.3-5.7 s a day.
- **Verify spatial** (8309193, 8309194; 2 cpus): W2 **1,258 checks over 34
  stores**, W3 **1,887 over 51**, 0 failures.
- **Finalize spatial** (2026-11-30): `--attrs`, `--tag`; `--gc` dry runs 0
  to collect. `temporal.source_tag` set in `3ed3af7`.
- **Rechunk** (2 cpus): W2 8352513, 28 min, peak 17.3 GiB of 32; W3
  8352515, 76 min, peak 33.2 GiB of 96 (the 0.25° rechunk of 2026-11-11 hit
  its whole 64 GB request; here, at 96, it peaked at about half that, so
  that peak was probably page cache, not need). The 0.25° float64 sums took
  190-290 s each, against 420-1,188 s on 2026-11-11.
- **Verify temporal** (8352514, 8352516; 2 cpus): W2 **3,026 checks**, W3
  **4,539**, 0 failures; sampled tiles x periods equal bit for bit to the
  tagged spatial stores.
- **Finalize temporal**: `--attrs`, `--tag`; `--gc` dry runs 0 to collect;
  `--status`: all 170 stores tagged, no attribute missing.
- **Subset check** (`tools/verify_subset.py`, `b0c6d8a`; qcmd job 8352523,
  16 cpus, 5.4 min; `logs/verify_subset_tropomi_clear.log`): `clear` against
  `clear_or_low_cloud` at both tags, on every cell of every day of the 3
  grids, `observation_count` and the 8 ordered sums: **27 pairs, 0
  failures**, and not one value over its superset's even before the 1e-10
  tolerance; no cell occupied only in `clear`; nothing non-finite. Peak
  memory was the whole 32 GiB request (page cache from reading ~300 GiB,
  exit 0). Shares of the `clear_or_low_cloud` totals held by `clear`, the
  same on every grid where the quantity adds across cells: area Σa 0.307,
  Σw 0.198, ΣwA 0.214, ΣwW 0.158, Σwδ² 0.244; but Σw²σ² 0.95 and ΣwWσ²
  0.94: the clear scenes are the drier ones (less weight per area) and
  carry nearly all of the noise variance.
- **Sizes:** W2 0.5° 38 GiB and 1° 11 GiB per layout; W3 0.25° 61 GiB,
  0.5° 20 GiB, 1° 6.5 GiB per layout.

### AIRS production (2026-11-14)

1° lat/lon at day (D6), four store sets (D7): `v_1.rs.all`,
`v_1.rs.daytime`, `v_1.fs.all`, `v_1.fs.daytime`, 32 spatial stores each.
Every job on develop: builds 8 cpus, 32 GB; verifies 1 cpu, 32 GB, each
`afterany` its build. All four builds ran side by side.

- **The every-overpass set renamed mid-run** (user, 2026-11-14): the four
  builds started at 12:10 from `9a7c2bb`; the user then had the
  every-overpass set carry the token `all`. Its two builds (8186697,
  8186701) and held verifies (8186698, 8186702) were cancelled at ~12:24
  (exit 271, ~3.5 core-hours spent), the 64 partial stores deleted, and
  both rebuilt from `d3b7c7f` (configs only). `grid_airs_{rs,fs}.log` hold
  the cancelled run first; the rebuild starts at the `revision d3b7c7f`
  line.
- **Builds** (exit 0, no warnings):

  | set | job | revision | wall | peak mem (GiB) | days | rows | pass quality | missing an input (R22) | gridded |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | `rs.all` | 8186771 | `d3b7c7f` | 31.7 min | 14.3 | 6,425 | 17,109,546 | 11,065,071 | 2,713 | 11,062,358 |
  | `rs.daytime` | 8186699 | `9a7c2bb` | 24.7 min | 22.1 | 6,425 | 17,109,546 | 5,066,094 | 87 | 5,066,007 |
  | `fs.all` | 8186773 | `d3b7c7f` | 22.2 min | 9.6 | 1,946 | 47,882,856 | 19,126,176 | 101 | 19,126,075 |
  | `fs.daytime` | 8186703 | `9a7c2bb` | 17.1 min | 32.0 | 1,946 | 47,882,856 | 18,423,705 | 30 | 18,423,675 |

  "Pass quality" equals D5's selected rows by `day_night_flag`
  (`tropess.md`, D7) exactly. "Missing an input" is at most 1 a day (R22);
  0 over a threshold, 0 not griddable. RS days run 2002-08-30 to 2020-04-01
  (the last 16 rows, all unlit, spill into 2020-04-01 UTC), FS 2021-02-01
  to 2026-05-31.
- **Faster than the bench predicted** (RS ~1.5 h, FS ~0.7 h): 17-32 min
  each, 12.8 core-hours for the four builds.
- **fs.daytime peaked at its whole 32 GB request** (32.0 GiB) and
  still finished, while fs.all, with more rows, peaked at 9.6 GiB: likely
  page cache counted against the job, not measured further. Watch it if a
  later build runs longer or on a finer grid.
- **Verify spatial** (jobs 8186772, 8186700, 8186774, 8186704): **1,196
  checks, 0 failures** on each set, 1.3-4.1 min, 0.9-3.9 GiB. Days
  recomputed in every occupied cell: RS 2002-08-30, 2005-01-04,
  2005-09-18, 2005-11-23, 2006-05-14, 2012-04-12, 2016-01-24, 2017-05-18,
  2017-07-05, 2019-01-22, 2019-11-18, 2020-04-01; FS 2021-02-01,
  2021-10-19, 2022-01-05, 2022-01-24, 2022-03-17, 2024-01-01, 2025-02-19,
  2025-07-14, 2025-07-28, 2026-01-13, 2026-04-19, 2026-05-31 (the same
  days for both sets of a stream).
- **Sizes:** 65 GiB for the 128 spatial stores (expected ~95): rs.all 18
  GiB, rs.daytime 8.8, fs.all 20, fs.daytime 19. Per RS store at most
  1,780 files: 805 chunk files (as the bench predicted), 489 manifests,
  162 snapshots, 162 transactions, 161 overwritten; no directory over
  1,000. FS stores at most 548 files.
- **Cost:** ~16.5 core-hours in all (builds 12.8, verifies 0.2, cancelled
  builds 3.5), against ~35 expected.
- **Finalize spatial** (2026-11-15, login node, user sign-off on each
  `--apply`): `--attrs` on all 128; then `--text` on the 64 daytime stores,
  whose `summary` still named "the set without 'daytime' in its name"
  (built before the `all` rename; `--text` added for it in `1edfd51`,
  user decision; fixture test 14 cases pass); `--tag
  v1-verified-20261115` on all 128; `--gc` dry run 0 to collect, so no
  `--gc --apply`. `temporal.source_tag` set to the tag (`8641502`).
- **Rechunk** (develop, 1 cpu, 48 GB, `block_rows: 36`, `8641502`; exit 0):

  | set | job | wall | peak mem (GiB) |
  | --- | --- | --- | --- |
  | `rs.all` | 8196538 | 51.5 min | 31.9 |
  | `rs.daytime` | 8196540 | 39.2 min | 19.7 |
  | `fs.all` | 8196542 | 34.8 min | 44.1 |
  | `fs.daytime` | 8196544 | 33.6 min | 28.0 |

  Small stores ~1 s a 36-row block; the level sums 12-50 s. fs.all's 44.1
  GiB peak is far above its largest block buffer (~3.2 GB; RS ~10.7 GB):
  likely page cache again (as fs.daytime's build), not measured further,
  but close to the request: for a longer record or a finer grid, ask for
  more memory or halve `block_rows`. Temporal stores: 72 GiB for the 128
  (rs.all 20, rs.daytime 9.5, fs.all 22, fs.daytime 21), at most 837
  files per store, 6 commits each.
- **Verify temporal** (jobs 8196539, 8196541, 8196543, 8196545, 1 cpu):
  **2,860 checks, 0 failures** on each set, 1.1-1.9 min, 4.4-5.8 GiB.
- **Finalize temporal** (2026-11-15, user sign-off): `--attrs`, then
  `--tag v1-verified-20261115` on all 128; `--status` shows every store
  tagged with nothing missing or stale; `--gc` dry run 0 to collect, so no
  `--gc --apply`. **AIRS v1 1° daily is finalized**: 256 stores, the
  spatial and temporal layouts of `v_1.rs.all`, `v_1.rs.daytime`,
  `v_1.fs.all` and `v_1.fs.daytime`, all at `v1-verified-20261115`.
- **Cost of production:** ~19 core-hours (builds 12.8, cancelled builds
  3.5, rechunks 2.7, verifies 0.3), against ~35 expected.
