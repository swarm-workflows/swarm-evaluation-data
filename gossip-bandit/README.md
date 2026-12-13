# Conference paper (gossip consensus + contextual bandit delegation): collected run data

Collector output for the frozen campaign (SwarmAgents tag `eval-freeze`, 0bceb349) and for the review
ablations (tag `eval-freeze-15`, d3755e2b). These are the per-run, per-job and per-decision tables that
every number in the paper is computed from. The per-cell summary, the figures and the scripts live in the
SwarmAgents repository under `docs/results/frozen-0bceb349/`.

| File | Contents | Unpacked |
|---|---|---|
| `collect-frozen.tgz` | `collect-frozen/<source>/{runs_wide,runs_tidy,config_agg,decisions,job_rtt,events_summary}.csv` for the 521 frozen runs, the RTT-bin tables (`e3a-*`), the real-workflow comparison (`t6`) and the collection logs | about 0.9 GB |
| `collect-review.tgz` | The same collector output for the 63 review-ablation runs: `partA` (Snow instance limit 64/256), `partB` (PBFT Mesh-180, larger send pool), `partC/<cell>` (arrival-rate sweep, limit 16), `sweep64/<cell>` and `sweep64p7` (sweep at limit 64), `control` (same-session control at 16) | about 0.2 GB |
| `collect-beta.tgz` | Collector output for the Snow re-run campaign `isc27-beta` (168 runs, 6-9 Dec 2026; SwarmAgents `75408167`, and `008d02e1` for Hier-990 and later cells) plus the P/S Hier-270 cell from `isc27-rerun`. See "The Snow re-run" below | about 0.6 GB |
| `collect-followup.tgz` | Collector output for the five follow-up campaigns of 9-12 Dec 2026 (117 runs): `isc27-tables`, `isc27-claim`, `isc27-rule`, `isc27-pp`, `isc27-sweep`, plus the per-tier job CSVs of the 18 Hier-990 runs of `isc27-tables`. See "The follow-up campaigns" below | about 0.35 GB |
| `raw-followup/raw-isc27-{tables,claim,rule,pp,sweep}.tgz` | The raw run trees of the same five campaigns: per run, the agent logs, `metrics.json`, `run_meta.json`, `rtt_matrix.json`, `arrivals.json`, the per-level job CSVs and the staged base config. Plots (`*.png`, `*.pdf`) are left out. `SHA256SUMS` beside them. See "The follow-up campaigns" below | about 14 GB (1.3 GB packed; `tables` alone is 9.4 GB) |
| `raw-beta/raw-isc27-{beta,rerun}.tgz` | The raw run trees of the Snow re-run campaign `isc27-beta` (168 runs) and of `isc27-rerun` (54 run directories), packed as `raw-followup/`, with retried attempts. `SHA256SUMS` beside them. See "Raw run trees (`raw-beta/`)" below | about 19 GB (1.7 GB packed) |
| `workloads.tgz` | The job sets the runs replayed: `replay-golden` (2,222 records, the source of every simulated set), the per-fleet sets `jobs_600` to `jobs_8000`, the job-mix-shift set, and the job records of the two mixed real-workflow sets. Its own `README.md` gives how each was built | about 115 MB |
| `workload-sources.tgz` | The rest of the former `runs-new/` tree: the raw Pegasus trace set `pegasus-trace-809` with its source profile, its per-file variant, the real-execution set `execution-golden`, and `build_golden.py`, which builds `replay-golden` from the two source sets. No result in the paper uses these directly. Four metadata files had a local source path shortened when archived | about 60 MB |

Produced on the deployment's database node by `evaluation/paper/collect_frozen.sh` and by
`evaluation/collect.py --root <campaign out-dir> --out <dir>`.

To rebuild the paper's tables and figures:

```bash
cd SwarmAgents
tar xzf ../swarmplus-evaluation-data/gossip-bandit/collect-frozen.tgz -C runs
.venv/bin/python evaluation/paper/build.py --manifest evaluation/paper/manifest_frozen.yml
.venv/bin/python evaluation/paper/fig_ablation.py   docs/results/frozen-0bceb349 /tmp/out
.venv/bin/python evaluation/paper/fig_f3_compact.py docs/results/frozen-0bceb349 /tmp/out
```

Not included: the code, inputs and container images of the three real workflows, and the raw run trees (agent logs, per-level job CSVs, `run_meta.json`, `rtt_matrix.json` per
run). They are on the database node under `/root/SwarmAgents/runs/frozen-0bceb349/` and
`runs/campaign-review-*-d3755e2b/`.

## The Snow re-run (`collect-beta.tgz`)

Every Snow number in the paper, the Hier-990 rows of both engines, and the extra PBFT cells come from this
campaign. The per-cell summary (`cells.csv`), the per-run validity flags, the exclusions and the map from
paper numbers to cells are in SwarmAgents under `docs/results/isc27-beta-75408167/`.

| Path in the archive | Contents |
|---|---|
| `isc27-beta/` | `evaluation/collect.py` over every run whose final outcome is `ok`: `runs_wide`, `runs_tidy`, `config_agg`, `decisions` (one row per delegation decision), `job_rtt` |
| `isc27-rerun-ps-hier270/` | The same for the 6 P/S Hier-270 runs, from campaign `isc27-rerun` |
| `rq4-exclusions/` | The three Hier-990 LinUCB runs re-collected without the job each excludes (4879, 3067, 3337) |
| `collect-e3/`, `collect-e3c/`, `collect-wd/`, `tc-wd/` | Profile flip, group outage, mix shift and work-day collections and time courses |
| `collect-rq5/` | Lost-worker and scheduler-outage cells |
| `t6-pbft/`, `t6-snow/` | Real-workflow execution-time comparison with Pegasus (`evaluation/t6_compare.py`) |
| `outcmp/` | sha256 of every staged output of the three PBFT and three Snow mixed real-workflow runs, used for the output comparison |
| `campaign_state.json`, `campaign-isc27-beta.out`, `*.log` | Campaign state and log, and the collection logs |

### Raw run trees (`raw-beta/`)

The raw run trees (agent logs, `metrics.json`, per-level job CSVs, `run_meta.json`, `rtt_matrix.json`
per run), as on the database node under `/root/SwarmAgents/runs/`. Plots (`*.png`, `*.pdf`) are left out.

| Archive | Unpacks to | Run directories | Packed | Unpacked |
|---|---|---|---|---|
| `raw-isc27-beta.tgz` | `campaign-isc27-beta/<cell>/runNN/` | 168 in 56 cells | 1.04 GB | 12 GB |
| `raw-isc27-rerun.tgz` | `campaign-isc27-rerun/<cell>/runNN/` | 54 in 19 cells | 0.68 GB | 7.7 GB |

- `isc27-beta`: every run's final outcome is `ok`. Four runs were retried, and the earlier attempts
  are kept as `runNN.attempt<k>/` where the driver left a directory (6 in all):
  `e6-hier30-snow-mixed` run01 to run03 (staging token or workflow bundle missing, or interrupted)
  and `e1-hier270-snow-analytic` run03 (`agent_dup_race`).
- `isc27-rerun` is the campaign that `isc27-beta` replaced. The paper uses only its six P/S Hier-270
  runs (`e1-hier270-ps-analytic` and `-poisson7`). Of its 55 run records, 52 ended `ok`. The other
  three are `e8-hier990-snow-analytic` run01 (`ok_on_cap`) and run02 (`gate_failed`) and
  `e1-hier90-snow-linucb-shared` run02 (`interrupted`). Four runs of `e2-hier270-pbft-ucb1` and
  `e2-hier270-pbft-linucb-shared` were retried, and 24 attempt directories are kept.
- `campaign_state.json` in each tree gives the outcome of every attempt, and its `.bak-*` copies are
  the state before a manual correction. `campaign.log` is the driver's log.
- Before packing, both trees were searched for private keys, API keys and the literal value of the
  staging token, with no match. The driver logs of the real-workflow cells show the token only as a
  shell variable reference.

## The follow-up campaigns (`collect-followup.tgz`)

Five campaigns run after the Snow re-run, 9-12 Dec 2026, each with 3 runs per cell. For `isc27-tables`,
`isc27-claim` and `isc27-rule`, the per-cell summaries, the validity flags and the map from paper
numbers to cells are in SwarmAgents under `docs/results/isc27-{tables,claim,rule}-077990ba/`.
`isc27-pp` and `isc27-sweep` are in `docs/results/isc27-pp/` and `docs/results/isc27-sweep/`.

| Path in the archive | Runs | Contents |
|---|---|---|
| `isc27-tables/` | 36 | Flat Mesh-90/120/180 under Poisson arrivals at 3 jobs/s, both engines, and Hier-990 with the engine set per tier: P/S and S/P under burst, and all four combinations under Poisson arrivals at 10 jobs/s |
| `isc27-claim/` | 15 | Snow with the vote disabled (claim-only): Mesh-90 burst, Hier-90 and Hier-270 under burst and Poisson arrivals |
| `isc27-rule/` | 24 | The fixed delegation rule in place of the bandit, with the failure rate kept per job type and per group, Hier-90 and Hier-270, both engines |
| `isc27-pp/pp2/` | 21 | PBFT at both tiers, re-run on the re-run's code: Hier-30, Hier-90 and Hier-270 analytic under burst, Hier-90 and Hier-270 under Poisson arrivals (3 and 7 jobs/s), Hier-270 LinUCB, and the Hier-90 lost-worker cell (`e7f`) |
| `isc27-pp/pp3/` | 6 | The same campaign: the Hier-30 partition cell (`e6`) and the Hier-90 scheduler-outage cell (`e7c`) |
| `isc27-pp/ppq/` | 3 | An earlier collection of the first cell of that campaign (`e0-hier90-pbft-analytic`), taken while it was running. `pp2/` holds the same cell |
| `isc27-pp/pp/` | 1 | One pilot run at Hier-90 under Poisson arrivals (`pilot-poisson-26cbbf1d`), not a campaign cell |
| `isc27-sweep/` | 18 | Arrival-rate sweep at Hier-90: Poisson arrivals at 2, 4 and 5 jobs/s, both engines |
| `hier990-tier-jobs/<cell>/<run>/` | 18 | `level0_jobs.csv`, `level1_jobs.csv`, `level2_jobs.csv` and `run_meta.json` of every Hier-990 run of `isc27-tables`. `docs/results/isc27-tables-077990ba/tier_stages.py` computes the wait, decision and hand-off time of each tier from these |
| `logs/` | | `campaign_state-<campaign>.json`, the campaign logs (`campaign-<campaign>.out`) and the collection logs |

Each collection is `evaluation/collect.py` over hardlinked copies of the final run directories:
`runs_wide`, `runs_tidy`, `config_agg` (absent where no parameter varies), `decisions` and `job_rtt`.
The `campaign` and `root` columns therefore name the copy (`tables-root`, `claim-root`, ...), not the
campaign.

Notes:

- In `isc27-tables`, the three `e10-mesh180-pbft-analytic-poisson3` runs ended on the 3,600 s runtime
  limit. Their completion is `jobs_completed` over `jobs_offered`, since `completion_pct_of_seen` is
  measured against the jobs the run had seen when it stopped.
- The description of `ppq/` and `pp/` is read from the cell names and the collection times. No note
  made at the time records it.

`isc27-pp` and `isc27-sweep` are summarised in SwarmAgents under `docs/results/isc27-pp/` and
`docs/results/isc27-sweep/`.

### Raw run trees (`raw-followup/`)

One archive per campaign, each unpacking to `campaign-isc27-<name>/<cell>/runNN/`, as on the database
node under `/root/SwarmAgents/runs/`. They hold what the collector output does not: the agent logs
(read by `docs/results/isc27-tables-077990ba/snow_instances.py`) and the per-level job CSVs (read by
`tier_stages.py` and `group_load.py`).

| Archive | Runs | Packed | Unpacked |
|---|---|---|---|
| `raw-isc27-tables.tgz` | 36 | 874 MB | 9.4 GB |
| `raw-isc27-rule.tgz` | 24 | 170 MB | 1.9 GB |
| `raw-isc27-pp.tgz` | 27 | 160 MB | 1.6 GB |
| `raw-isc27-claim.tgz` | 15 | 67 MB | 0.8 GB |
| `raw-isc27-sweep.tgz` | 18 | 56 MB | 0.6 GB |

- Beside each run directory are the driver's log of that run (`runNN.log`) and, for the partition and
  outage cells of `isc27-pp`, the companion's log and record (`runNN.companion.log`,
  `runNN.partition.json`). No run of these campaigns was retried.
- Each Mesh-120 run directory of `isc27-tables` holds 30 agent logs left from the previous run of the
  campaign, beside the 120 of its own. `snow_instances.py` skips them by start time.
- Before packing, the trees were searched for private keys, API keys and the staging token, with no
  match. A later search for the literal value of the token also found none.

The raw run trees of the frozen campaign and the review ablations are still not included.
