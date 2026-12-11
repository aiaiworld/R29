# CoreSelect / R29

Code and data for **CoreSelect: Global Gap Certificates for Event-Driven
Analytics Allocation**, snapshot `CCGrid_20261209_1410`.

## Six-file repository

Upload `README.md`, `reproduce.py`, `requirements.txt`, `requirements_solver.txt`,
`source.zip` and `data.zip` to the repository root. Leave the inner ZIPs zipped:
they hold plain Python source and experimental inputs/results. Each command
checks payload SHA-256, then extracts into a fresh workspace under `runs/`.
Use `python reproduce.py unpack` to inspect the source without executing it.
There is no paper, PDF, virtual environment or internal review documentation.

## Setup and commands

Use Python 3.13 and NumPy 2.2.4. In PowerShell:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe reproduce.py verify
.\.venv\Scripts\python.exe reproduce.py check
.\.venv\Scripts\python.exe reproduce.py replay
.\.venv\Scripts\python.exe reproduce.py tables
```

On Linux/macOS use `python3.13 -m venv .venv` and `.venv/bin/python`.
No GPU, administrator access or running 5G network is required. Do not use `-O`.

- `check`: eight packaging tests and 24 scientific test methods. Two scientific
  tests require HiGHS and are skipped if the optional solver is absent.
- `replay`: execute a 4,800-event diagnostic from all 40 frozen NPZ input streams,
  compare its saved summary exactly, and run a small synthetic pilot.
- `tables`: rebuild ten numeric table/plot fragments from saved summaries and
  compare them. This is not a fresh wall-time benchmark or per-event log audit.
- `solver-smoke`: optional 200-decision HiGHS pilot in a separate solver environment.

Read `run_report.json` and command logs in the printed workspace. The inner
workflow uses another isolated copy under its own `runs/`. Both levels preserve
the source ZIPs and saved references. Allow several minutes and disk space for
several copies. Exact runtime samples depend on host load and hardware.

## Inputs and full experiments

All algorithm, benchmark and test code is included, along with summaries,
protocols, environments and frozen solver inputs. Historical per-event CSV logs
are not included; their full original artifact is retained separately. Fresh
experiments regenerate logs, but cannot reproduce old machine timings exactly.

For primary public-input experiments, download RCAEval v2 from
https://zenodo.org/records/14590730. Required archive MD5 values:

```text
RE1-OB.zip  47cce26ed24140e8974e68f9db2a5e9c
RE1-SS.zip  d2b15cbd3bb3cf6ec5f3cc65f7fac225
RE1-TT.zip  48a26925ce47fd4bcfbedbae4f31475b
```

After `unpack`, enter the printed workspace and place archives in `data/`:

```text
python -B code/benchmark.py --output rerun/main --ob data/RE1-OB.zip --ss data/RE1-SS.zip --tt data/RE1-TT.zip
python -B code/benchmark.py --output rerun/repeat --ob data/RE1-OB.zip --ss data/RE1-SS.zip --tt data/RE1-TT.zip
python -B code/benchmark.py --output rerun/scaling --scaling
python -B code/aware_benchmark.py --output rerun/aware --ob data/RE1-OB.zip --ss data/RE1-SS.zip --tt data/RE1-TT.zip
python -B code/refinement.py --output rerun/refinement_matched --ob data/RE1-OB.zip --ss data/RE1-SS.zip --tt data/RE1-TT.zip
```

For tolerance runs add `--tolerance .0025` or `--tolerance .02` to the primary
command with a new output name. `code/stress.py` uses fixed `results/stress`;
rename that folder in a separate working copy before running it. Other runners
refuse existing output directories. To analyze fresh measurements, place them
at the matching `results/` paths in that separate copy only.

Primary seeds 11/23/37/51/67, sizes 48/192, 120 events; scaling seeds 11/23/37,
size 512, 80 events. Five repetition-1 CSV members per system are selected;
the first 60 rows normalize CPU and the next 120 drive constructed events.
Resource effects and costs are synthetic, not measured NWDAF service outcomes.

## Optional solver

Install `requirements_solver.txt` in a separate environment, not on top of
`requirements.txt`. Historical solver setup: Python 3.10.12, NumPy 2.2.6,
HiGHS 1.12.0 on Linux, AMD EPYC 9374F, eight visible CPUs. Base timings used
Python 3.13.0/NumPy 2.2.4 on Windows, Intel Core i3-12100. Neither was CPU-pinned.
Use one host for all policies; do not form cross-host timing ratios.

```text
python -m pip install -r requirements_solver.txt
python reproduce.py solver-smoke
```

For the full solver experiment, enter an unpacked workspace and run:

```text
python -B code/solver_study.py run --inputs results/solver_inputs --output rerun/solver_main
```

Set `OPENBLAS_NUM_THREADS=1`, `OMP_NUM_THREADS=1`. HiGHS uses one thread, seed 11,
10-second limit and converted gap tolerance `epsilon/(1+epsilon)`. The 40 frozen
inputs avoid downloads; regenerate with `solver_study.py prepare --output NEW`
plus the three archive arguments. `analyze_solver.py` requires raw solver logs
for its full audit; the `tables` wrapper performs only summary reconstruction.

## Limits and attribution

Range+ wins the budget-change regime; dense redraws remove the reuse advantage.
The certificate bounds a finite allocation model, not actual UE QoS.
RCAEval attribution: Luan Pham et al., WWW Companion 2025,
https://doi.org/10.1145/3701716.3715290; data version DOI
https://doi.org/10.5281/zenodo.14590730, recorded license CC-BY-4.0
(https://creativecommons.org/licenses/by/4.0/). Frozen inputs are derived data;
original archives are not redistributed. No endorsement is implied.
NumPy/HiGHS retain their own licenses; rights holders must select a license for
the original code. OpenAI ChatGPT/Codex assisted code, analysis and research
preparation; the authors retain responsibility. No independent reproduction
or artifact badge is claimed. Check venue anonymity before sharing a public repo.
