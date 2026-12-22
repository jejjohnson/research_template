---
paths:
  - "configs/**"
  - "dvc.yaml"
  - "dvc.lock"
  - "scripts/**"
  - "data/**"
  - "results/**"
---

# Configs, pipeline and results

## What it is built on

Each tool brings a rule. Breaking one runs fine once on your machine and fails on the next run, the next machine or in CI.

| Tool | Used for | The rule it brings |
|---|---|---|
| **Hydra** + **OmegaConf** (`configs/`, `scripts/train.py`) | Every setting of a run, composed from config groups and overridden on the command line | No hard-coded hyperparameter, seed, split or path in a script; read it from `cfg`. Outputs the pipeline tracks go to fixed project-root paths (`get_original_cwd()`), not into Hydra's run directory. |
| **hydra-zen** (`scripts/train_zen.py`) | Configs generated from Python signatures (`builds`, `make_config`, `ZenStore`) | The structured config is built from the class it configures (`builds(TheClass, populate_full_signature=True)`), so the two cannot drift apart. |
| **DVC** (`dvc.yaml`, `.dvc/`, `.dvcignore`) | Data versioning and the pipeline from raw data to metrics | Every stage declares everything it reads (`deps`, `params`) and everything it writes (`outs`, `metrics`, `plots`); commit `dvc.lock` and `.dvc` pointer files, never the data. |

## Configs: every setting in `configs/`

- `configs/train.yaml` is the entry config; alternatives are config groups (`configs/model/`, `configs/data/`) chosen with `model=<name>` / `data=<name>` and composed through its `defaults` list.
- A script reads every value from `cfg`; a new hyperparameter is a new key, with its default in the YAML, never a literal in Python.
- A config group option must provide every key the script reads from that group (in the example, `train.py` builds `cfg.model` with `hydra.utils.instantiate`, so every `configs/model/*.yaml` names its class in `_target_` and lists that class's constructor arguments; `tests/test_configs.py` builds every option).
- Sweeps are Hydra multirun (`-m training.lr=0.001,0.01`); a sweep whose jobs write to the same fixed output path overwrites itself, so give each job its own output or use DVC experiments.
- The hydra-zen path (`scripts/train_zen.py`) generates its configs from signatures; keep the two entry points configuring the same objects.

## The pipeline: DVC stages declare everything

- Each stage in `dvc.yaml` has a `cmd` and lists as `deps` the script, the package code it imports and the data it reads; as `params` the config keys it uses (keys that exist in the params file — a Hydra defaults group such as `model` is not a key of `configs/train.yaml`; depend on the group file instead); as `outs` what it writes. An output path must not contain files git tracks: DVC refuses to reproduce such a stage (no `.gitkeep` inside an output directory; the stage's script creates the directory).
- Metrics are flat JSON dicts of scalars (final or summary values) under `results/metrics/`, declared with `cache: false`; per-epoch or per-step values are plots (CSV or JSON) under `results/figures/`; the script writes exactly the paths the stage declares, and notebooks read those shapes.
- Raw data enters with `dvc add` (commit the `.dvc` pointer) and leaves with `dvc push`; `dvc.lock` is committed after `dvc repro`. The template itself ships no `dvc.lock` (it has no data and no remote, so the lock would pin placeholder outputs nobody can pull); commit one after your first `dvc repro`.
- What DVC expects in git must not be gitignored: the `.dvc` pointers and the `cache: false` metrics files (without them in `HEAD`, `dvc metrics diff` has nothing to compare). `git check-ignore -v <path>` shows the rule that hides a file; keep the template's `!data/raw/*.dvc` and `!results/metrics/*.json` exceptions when you change `.gitignore`.

## Results: regenerable from a commit

- A number or figure in the docs or a paper comes from a pipeline output (or a notebook that reads one), never from a one-off session.
- Train / validation / test splits are made once, from config fractions and a seed, before any fitting; statistics used to transform data are fitted on the training split only.
