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

The raw run trees (agent logs, per-level job CSVs, `run_meta.json`, `rtt_matrix.json` per run) are not
included. They are on the database node under `/root/SwarmAgents/runs/campaign-isc27-beta/`.
