# PARS: experiments and article figures

Companion guide for [PARServCurrEngFIn_FINAL Upload.ipynb](<PARServCurrEngFIn_FINAL Upload.ipynb>).

The notebook runs the PARS experiment pipeline: controller preparation, implementation checks, parameter selection, matched evaluation, population comparison and publication figures. Results are saved in a versioned run directory and summarized in the notebook outputs.

The default workflow uses **128 workers**, tunes PARS, imports the validated archived configurations of Greedy, MPC and Sector-MPC, and freezes one configuration per controller for subsequent evaluation. It schedules **1,512 tuning runs and 1,540 unique evaluation jobs**. Demonstrations and implementation checks are counted separately.

## 1. Before starting

You need:

- A Linux Python kernel with access to an allocation of at least 128 CPUs. The notebook checks scheduler and cgroup limits as well as the available CPU count.
- The saved Upload notebook and both original input archives described below.
- A writable output directory with space for per-step histories, diagnostics, reports and figures.
- The Python packages `numpy`, `pandas`, `matplotlib`, `cloudpickle`, `psutil`, `threadpoolctl` and `IPython`, plus `ipykernel` for notebook execution.

Use an environment compatible with the archived runtime. Package versions and execution-environment information are recorded in the manifests. When reproducing an existing series, preserve its recorded environment where possible.

For a fresh environment, install the dependencies into the interpreter that will run the notebook:

```bash
python -m pip install numpy pandas matplotlib cloudpickle psutil threadpoolctl ipython ipykernel
```

Article plots use Matplotlib's bundled **DejaVu Sans** font.

### Input archives

| Input | Default directory | Required contents |
|---|---|---|
| Original tuning archive | `antcurr_final_tuning_v12_feasible_pars_projection/` | `manifest.json`, `best_configs.json`, and each controller's candidate table, full-stage outcomes and leaderboard. |
| Original evaluation archive | `antcurr_revision_results/` | One compatible completed series with its manifest, completion record, frozen configurations, runtime and individual outcomes used by the reference checks. |

For each controller (`pars`, `greedy`, `mpc`, `sector_mpc`), the tuning archive must contain `candidates.csv`, `full_tuning.csv` and `full_tuning_leaderboard.csv`. Keep both archives intact. The evaluation path may point directly to a completed series or to a parent containing exactly one compatible completed series.

Use trusted archives: the saved runtime contains serialized Python definitions loaded through `cloudpickle`. Archive schemas, coefficients and provenance are checked before the experiment. Missing or inconsistent inputs stop the pipeline.

Input directories must already exist. Output directories are created by the notebook. Keep the output tree separate from the input archives.

## 2. Configure and start

### Paths and modes

Set environment variables before starting the kernel, or use the existing defaults in the **Run settings** cell.

| Variable | Default | Meaning |
|---|---|---|
| `PARS_NOTEBOOK` | `PARServCurrEngFIn_FINAL Upload.ipynb` | Path to the saved notebook being executed. Update it if the file is renamed. |
| `PARS_LEGACY_TUNING` | `antcurr_final_tuning_v12_feasible_pars_projection` | Original tuning archive. |
| `PARS_LEGACY_RESULTS` | `antcurr_revision_results` | Original evaluation archive or its parent directory. |
| `PARS_PUBLICATION_OUTPUT` | `pars_publication_runs` | Parent directory for new runs. |
| `PARS_RUN_ID` | Generated UTC timestamp | Run directory name. Supply an existing ID to resume that run. |
| `PARS_TUNING_MODE` | `tune` | `tune` evaluates missing tuning records; `load` restores compatible completed tuning. |
| `PARS_FROZEN_TUNING` | Unset | Optional exact tuning directory for `load` mode, containing `manifest.json` and `frozen.json`. |

Relative paths resolve from the kernel's working directory. An explicit run ID is a single directory name using letters, digits, underscores or hyphens, beginning with a letter or digit.

The following switches are declared in the notebook:

| Switch | Default | Disabled | Enabled |
|---|---|---|---|
| `REVISION_RESUME` | `True` | Schedule main-evaluation jobs again. | Reuse completed jobs after identity and checksum checks. |
| `POPULATION_RESUME` | `True` | Schedule population-extension jobs again. | Reuse validated extension jobs. |
| `SHOW_EXTRA_PLOTS` | `False` | Omit auxiliary plots from inline display. | Show auxiliary plots as well as the article gallery. |
| `SHOW_PLAYBACK` | `False` | Omit inline animations. | Display the PoC and contact animations. |

The article gallery is displayed with the default switch settings. Numerical libraries are restricted to one thread per worker.

### First run

1. Place the notebook beside the default input directories, or configure their paths.
2. Select the Linux kernel with the required dependencies and CPU allocation.
3. Save the notebook. Its saved cell sources are used to identify the run and validate executing cells.
4. Start **Run All** from a fresh kernel.
5. Record the printed run directory and run ID.
6. After completion, save the notebook **with outputs**.

In VS Code Remote SSH, select the server-side interpreter used for installation. The kernel inherits its environment at startup. For custom environment settings, start the Jupyter server with those settings and connect VS Code to that server, or configure the kernel's startup environment.

For example, with JupyterLab installed in that environment:

```bash
export PARS_NOTEBOOK="/absolute/path/PARServCurrEngFIn_FINAL Upload.ipynb"
export PARS_LEGACY_TUNING="/absolute/path/antcurr_final_tuning_v12_feasible_pars_projection"
export PARS_LEGACY_RESULTS="/absolute/path/antcurr_revision_results"
export PARS_PUBLICATION_OUTPUT="/absolute/path/pars_publication_runs"
export PARS_TUNING_MODE=tune
unset PARS_RUN_ID PARS_FROZEN_TUNING
python -m jupyterlab "$PARS_NOTEBOOK"
```

Use your actual paths. Keep the saved source fixed during execution. Outputs can be saved throughout the run without changing its source identity.

### Resume an interrupted run

Use the same saved notebook source, input archives and output root. Set `PARS_RUN_ID` to the ID printed by the original run **before starting the new kernel**, leave the resume switches enabled, and run the notebook from the beginning.

```bash
export PARS_RUN_ID="run_REPLACE_WITH_THE_EXISTING_ID"
export PARS_TUNING_MODE=tune
python -m jupyterlab "$PARS_NOTEBOOK"
```

With the same run identity, `tune` reuses valid saved candidate outcomes and computes missing ones. Evaluation likewise reuses validated completed jobs. Incomplete or invalid records are recomputed or rejected by the relevant validation gate. Demonstrations and reporting may run again. Before restarting, make sure workers from the interrupted session have stopped.

Leaving `PARS_RUN_ID` unset starts a new run directory. Changes to source, configurations, provenance or environment may also produce a different series identity inside the run directory.

### Load completed tuning

Set `PARS_TUNING_MODE=load` and, if necessary, `PARS_FROZEN_TUNING` to the exact compatible tuning directory. This mode requires complete saved tuning records and verifies the winner against the rankings.

The `load` setting applies to tuning. Subsequent Run All cells can execute missing evaluation jobs, demonstrations and exports.

## 3. Execution order and experimental design

Run All follows this sequence:

1. Validate paths, allocation, dependencies, archives and seed namespaces.
2. Define the physical models, controllers and experimental variants; execute the pre-run checks.
3. Select and freeze controller configurations.
4. Run the PoC, local-decision illustration and contact visualization.
5. Execute or resume the main evaluation matrix, then validate its reports.
6. Run the matched spatial illustration and population extension.
7. Produce the article gallery, validate the figure inventory and embed the publication bundle.

### PARS selection

The search uses 64 Latin-hypercube candidates plus an archived reference. The six continuous search coordinates retain their declared ranges. Projection weights are assigned from `0, 0.25, 0.5, 1, 2, 4, 8`: nine candidates per level, with the remaining candidate at 1. Assignment uses a seeded shuffle. The reference uses weight 0.

| Stage | Candidates | Geometries × replicates | Ticks per run | Runs |
|---|---:|---:|---:|---:|
| Screen | 65 | 8 × 1 | 2,000 | 520 |
| Refine | 16 | 16 × 2 | 5,000 | 512 |
| Full tuning | 4 | 40 × 3 | 10,000 | 480 |
| **Total** | | | | **1,512** |

The reference is retained during stage reduction. Final ranking uses mean deliveries, median deliveries, delivery success, then the first-delivery and discovery ranking scores. Full-precision coefficients are saved in the frozen configuration. The winning configuration is used across all evaluation conditions and variants.

### Evaluation jobs

The main catalogue contains five nominal food distances (`10, 20, 30, 40, 48` cells), eight directions and five replicates. Evaluation directions are rotated by 22.5° relative to tuning, then food coordinates are rounded to lattice cells. Controllers share geometry–seed cases. Every evaluation starts at tick zero and runs for 10,000 ticks.

Additional comparisons use 20 matched cases: the five distances, directions 0 and 4, and replicates 0 and 1.

| Series | Design | Unique jobs |
|---|---|---:|
| Main benchmark | Four controllers × 40 geometries × five replicates | 800 |
| Robustness | Four controllers × 20 cases × four conditions: 30 agents, increased joint vector noise, short traces, long traces | 320 |
| PARS variants | Eight variants × 20 cases | 160 |
| Positive-observation masking | PARS, 20 cases | 20 |
| Confidence weighting | PARS, 20 cases | 20 |
| Confirmatory noise comparison | Full versus masked PARS at five noise levels; 60 matching jobs reused | 140 additional |
| Population extension | Four controllers × 20 cases with five agents | 80 additional |
| **Evaluation total** | | **1,540** |

The eight variants are `no_history`, `direct`, `no_exchange`, `no_positive`, `no_negative`, `continuous_probes`, `zero_probe_noise` and `no_history_zero_noise`.

The population comparison combines 80 new five-agent outcomes with 160 matching 15- and 30-agent outcomes from the parent series, giving 240 comparison rows. Arena geometry, coefficients and spawn interval stay fixed. Reported deliveries per agent divide by the configured population size.

The total of **3,052** combines tuning and unique evaluation jobs. The 50,000-tick PoC, four spatial-illustration runs and implementation checks are separate.

## 4. Controller and measurement conventions

For a searching PARS agent, positive observations are masked during paired-cost and momentum calculations. On the ordinary projection branch, a measured positive mark in an available neighbouring cell adds `pars_kappa` to that move's directional score. The mark threshold is strict. Carrying, exploration, recovery and deadzone behavior retain their branch-specific rules.

`masked` hides positive observations while preserving the physical field. `no_positive` disables the positive field. In the matched mechanism contrast, `direct` and `no_history_zero_noise` both use zero projection bonus and zero internal probe noise.

The common baseline uses a 101 × 101 lattice, a circular arena of radius 50 cells, and a central base defined by Euclidean distance **strictly less than 3** cells. This base contains 25 lattice cells. Baseline population is 15, with one agent activated every 15 ticks. The archived configuration supplies the complete physical settings.

Key reporting conventions:

- Deliveries count completed returns with food. Discovery and first-delivery summaries retain unsuccessful runs; restricted event times equal the horizon when the event is absent.
- Recruitment is waiting from the first pickup to pickup by a **different agent**. Simultaneous pickups can give zero delay. Window-based summaries use a complete 1,000-tick follow-up and report eligible counts and success.
- Paired comparisons identify their focal and reference conditions. Main controller differences use PARS minus comparator. The population delivery-ratio table uses **mean deliveries of the method divided by mean deliveries of PARS**.
- Terminal intervals use 5,000 joint seed-bootstrap resamples within fixed geometries; curve intervals use 2,000 and are pointwise. Their scope is the specified geometry catalogue.
- Decision CPU, total simulation process CPU, wall time, RSS and cost-evaluation counts are distinct measurements. CPU measurements depend on the recorded execution environment. Equal-budget curves use the last completed step at each of 50 budgets within common support. Time-aligned mean delivery–computation trajectories are a separate display.
- Noise comparisons vary odometry SD and exchange SD jointly, with exchange SD equal to 1.5 times odometry SD. Probe-evaluation noise is a separate controller parameter.

## 5. Files produced

Each run has the following main layout. Angle-bracketed names are generated identifiers.

```text
pars_publication_runs/<run_id>/
├── run_plan.json
├── complete.json
├── publication_bundle.zip
├── antserv_final_projection/
│   ├── tuning/<tuning_id>/
│   │   ├── candidates.csv
│   │   ├── <stage>.csv and <stage>_leaderboard.csv
│   │   ├── manifest.json and frozen.json
│   │   └── <stage>/... individual candidate records
│   └── <series_id>/
│       ├── manifest.json and complete.json
│       ├── winners.csv and winner_configs.json
│       ├── runtime/ and worker_hashes.json
│       ├── runs/<job_id>/
│       │   ├── job.json and result.json
│       │   ├── histories.npz and diagnostics.json
│       │   └── worker.log
│       ├── demonstration/
│       └── ... aggregate tables and figures
├── antserv_population_extension/<series_id>/<extension_id>/
├── visualizations/<series_id>/matched_spatial/<illustration_id>/
├── pars_visualizations/<series_id>/population_cpu/<extension_id>/
└── article_figures/<series_id>/
    ├── ... PDF/PNG figures and caption files
    ├── poc_frame_metadata.json
    └── figure_index.json
```

### Tables to use

| Question | Main files |
|---|---|
| Which configurations were selected? | `winners.csv`, `winner_configs.json`, tuning `frozen.json` and stage leaderboards |
| What happened in each evaluation job? | `all_runs.csv`, individual `result.json` and `histories.npz` |
| Main benchmark and paired effects | `baseline_main.csv`, `baseline_extra.csv`, `baseline_paired_effects.csv`, `paired_differences_and_ratios.csv`, `raw_paired_outcomes.csv` |
| Event, delivery and computation curves | `baseline_event_incidence.csv`, `baseline_delivery_curves.csv`, `baseline_computation_curves.csv`, `equal_cpu_budget_curves.csv` |
| Variants, noise and recruitment | `revision_summary.csv`, `noise_and_recruitment.csv`, `recruitment_paired.csv` |
| Local model and projection behavior | `active_model_accuracy.csv`, `active_model_predictions.csv`, `projection_summary.csv`, `projection_actions.csv` |
| Populations 5, 15 and 30 | `population_runs.csv`, `population_summary.csv`, `population_paired.csv`, `population_raw_pairs.csv` |
| Population ratios and CPU curves | `population_delivery_ratios_to_pars.csv`, `population_mean_deliveries.csv`, `population_cpu_budget_curves.csv`, `population_cpu_budget_support.csv` |

### Article figures

The gallery exports the current run in manuscript order. Colors and line styles are consistent: PARS blue/solid, Greedy orange/dashed, MPC green/dash-dot and Sector-MPC red/dotted.

| Figure | Content | File stem |
|---|---|---|
| 1 | Six PoC states | `poc_panels`; individual `PoC 0` through `PoC 5` |
| 5 | Matched trajectories, fields and repeat visits | `matched_trajectories_and_fields`, `matched_repeat_visits` |
| 6 | Final-stage tuning candidates | `finalists` |
| 7 | First events, deliveries and distance-specific paired effects | `benchmark_column` |
| 8 | Equal-CPU-budget results and time-aligned computation paths | `budget_ylog` |
| 9 | Population and operating-condition CPU comparisons | `robustness_budget_combined` |
| 10 | Full versus masked PARS under joint vector noise | `noise` |
| 11 | PoC contact structure | `contacts` |
| 12 | Prescribed local PARS decision | `local_decision` |

Figures 2–4 are explanatory TikZ diagrams maintained in the article. The notebook's final inventory covers the simulation-derived figures above, their PDF/PNG files and provenance.

### Saving and downloading

The final cell writes `publication_bundle.zip` and embeds it as a base64-encoded `application/zip` output. It contains publication figures, caption files, aggregate CSV/JSON reports, configurations and root-level tuning tables. A separate population bundle is also embedded.

Saving the notebook with outputs preserves these bundles, even when a frontend displays only their text summary. For a direct ZIP download, use the file in the run directory. **Keep the complete server run directory** to retain per-step histories and individual tuning checkpoints needed for resumable execution.

The final success marker is `<run_id>/complete.json`, written after the population and figure checks. The earlier main-series marker covers 1,460 jobs; the root marker covers all 1,540 evaluation jobs and the publication inventory.

## 6. Reproducibility and troubleshooting

The first code cell holds the seed registry. Main defaults are:

| Purpose | Seed or seed base |
|---|---:|
| LHS design / projection-weight assignment | 22001 / 22002 |
| Tuning / evaluation namespaces | 1,300,000 / 3,300,000 |
| PoC / matched spatial illustration | 9201 / 1010 |
| Local illustration / contact layout | 921 / 92 |
| Terminal / delivery-curve / computation-curve summaries | 1010 / 1011 / 1012 |
| Paired comparisons / equal-budget bootstrap | 14001 / 14002 |
| Population bootstrap | 20261124 |

Seed roles use separate generators. The notebook checks the simulation-seed namespaces before the expensive work. Manifests record source hashes, environment, configurations and job identities; stored result hashes support validated resume.

| Symptom | Action |
|---|---|
| Missing package or package metadata | Install it into the selected kernel's interpreter, then restart the kernel. |
| Notebook file not found | Set `PARS_NOTEBOOK` to the actual saved file; check the kernel working directory. |
| Unsaved or nonmatching cell | Save the notebook and restart from the beginning with the intended source version. |
| Allocation check fails | Request the required 128-CPU allocation and check scheduler/cgroup restrictions. |
| Archive schema or winner validation fails | Check both input paths and restore the complete matching archives. |
| No compatible frozen tuning | Select the exact compatible directory for `load`, or use `tune` for a new run. |
| A rerun starts new jobs | Check `PARS_RUN_ID`, the output root and the source/environment identity. |
| Worker failure | Inspect `failures.json` and the affected `runs/<job_id>/worker.log`, correct the cause and resume. |
| ZIP output appears as text | Save the notebook with outputs, or download `publication_bundle.zip` directly from the run directory. |

This Upload revision was checked statically for notebook structure, Python syntax and preservation of executable logic during documentation. Its server-side checks run before the experiments; their outcomes and the final completion markers establish the status of an actual execution.
