# AGENTS.md

Standing instructions for **every** coding agent working in this repository (Claude Code, Copilot, Codex, Gemini, …). This is the single source of truth: `CLAUDE.md` and `.github/copilot-instructions.md` point here. Rules that matter only for some files are in `.claude/rules/`: see "Rules by path".

> **Template note.** This repository is a GitHub template for research projects. Passages that describe the bundled example (the `myproject` package, its configs, its DVC stages, its notebooks) start with an HTML comment `<!-- template-example: … -->`; after adopting the template, rewrite each of them from your own code (the `adopt-template` skill walks through the whole adoption). List them with `grep -rnE '(<!--|#) template-example:' --exclude-dir=.git --exclude-dir=.venv --exclude-dir=.pixi .`. Everything without the marker is a rule for every project made from the template.

## What this repo is

<!-- template-example: describes the example project; rewrite from your code. -->

A reproducible research project: an installable Python package holds the reusable code, thin scripts run it, Hydra configs hold every setting, a DVC pipeline ties data, code, configs and results together, notebooks explore and report, and MyST docs write it up. Experiments, notebooks and the docs are built on the package, so **the package is the project's library of primitives**: a loader, a model or a training step written once there is reused everywhere, and anything a script or a notebook needs twice moves into it.

| Path | Owns |
|---|---|
| `src/myproject/data/loading.py` | `load_raw_data(data_dir)`, `load_processed_data(data_dir)` (placeholders: return dicts, raise `FileNotFoundError` for a missing directory) |
| `src/myproject/models/baseline.py` | `BaselineModel(hidden_size, num_layers)` with `forward(x)` |
| `src/myproject/models/transformer.py` | `TransformerModel(d_model, nhead, num_layers)` with `forward(x)` (a placeholder) |
| `src/myproject/trainers/trainer.py` | `Trainer(model, lr, epochs).train(train_data, val_data=None)` → `{"train_loss": [...], "val_loss": [...]}` |
| `src/myproject/utils/reproducibility.py` | `seed_everything(seed)`: seeds `random`, NumPy and, when installed, PyTorch (deterministic cuDNN) |
| `scripts/` | Entry points: `preprocess.py`, `train.py` (`@hydra.main` over `configs/train.yaml`), `train_zen.py` (the same models and settings with hydra-zen configs; prints the history, writes no pipeline outputs), `evaluate.py`, `convert_notebooks.py` (jupytext → `.ipynb`), `capabilities.py` (the capability index) |
| `configs/` | Hydra configs: `train.yaml` (defaults `model: baseline`, `data: small`; `training.*`, `logging.*`), `model/{baseline,transformer}.yaml` (each names its class in `_target_`), `data/{small,full}.yaml` |
| `dvc.yaml` | The pipeline: `preprocess` (`data/raw` → `data/processed`) → `train` (final losses → metrics `results/metrics/train_metrics.json`; per-epoch losses → plot `results/figures/loss_curve.csv`) |
| `data/{raw,processed,external}/`, `results/{metrics,figures,tables}/` | DVC-managed data and outputs: gitignored except the `.gitkeep` files, `.dvc` pointers and the `cache: false` metrics JSON; `data/processed/` is the `preprocess` stage's output and is created by it |
| `notebooks/` | Jupytext percent-format `.py` notebooks (`01_eda.py`, `02_results.py`) |
| `marimo_notebooks/` | marimo notebooks (`01_exploration.py`) |
| `docs/`, `myst.yml`, `references.bib` | MyST documentation (notes, tutorials, API pages, capability index) and its bibliography |
| `CITATION.cff` | How to cite the project |

`scripts/evaluate.py` writes `results/metrics/eval_metrics.json` but is not a DVC stage yet; `configs/data/*.yaml` and `training.batch_size` / `val_interval` are not read by any script yet.

### Boundaries

These hold for every project made from the template:

- **Dependencies point one way: scripts and notebooks → package.** The package never imports a script, Hydra, DVC or a notebook. It takes plain arguments (numbers, paths, arrays), not a `DictConfig`, so it can be tested and reused without a config.
- **Side effects live in scripts.** Reading configs, choosing paths, writing metrics and figures happen in `scripts/`; the package computes. A function that a script and a notebook both need belongs in the package.
- **Data and results never go into git.** They are DVC outputs or `dvc add` pointers; `.gitignore` keeps `data/*` and `results/*` out.
- **No GeoML-stack library is a dependency of the template.** A project that builds on one (gaussx, pyrox, xtremax, …) lists it in `UPSTREAM` in `scripts/capabilities.py` so its API joins the capability index.

## Rules by path

Claude Code loads a rule file when it opens a matching file. With any other agent, read the file before you change anything on its paths.

| Before you change… | Read | It holds |
|---|---|---|
| `configs/**`, `dvc.yaml`, `dvc.lock`, `scripts/**`, `data/**`, `results/**` | [`.claude/rules/pipeline.md`](.claude/rules/pipeline.md) | Configs, The pipeline, Results |
| `src/**`, `scripts/**`, `notebooks/**`, `marimo_notebooks/**` | [`.claude/rules/code.md`](.claude/rules/code.md) | Reuse before you write, The package, House style: Python |
| `tests/**` | [`.claude/rules/tests.md`](.claude/rules/tests.md) | What enforces the rules, Test tiers, Tests that assert on random draws |
| `docs/**`, `notebooks/**`, `marimo_notebooks/**`, `myst.yml`, `references.bib`, `CITATION.cff`, `README.md` | [`.claude/rules/docs.md`](.claude/rules/docs.md) | Notebooks, Docs and citation, Building the site, Prose and diagrams, Maths notation |

## Reuse before you write

Before writing a loader, a model, a training step, a metric or a helper — in the package, a script or a notebook — find out whether it exists:

1. **Search the capability index.** [`docs/api/capabilities.md`](docs/api/capabilities.md) lists every public name in the package, once, with a one-line summary. It is generated (`pixi run capabilities`) and checked by `tests/test_capabilities.py`, so it is current.
2. **Search the scripts and configs**: an entry point may already do it (`scripts/`), and a setting may already exist (`configs/`).
3. **If it is missing, add it to the package** in the subpackage that owns the concept (data loading, models, training, utilities), with a test, not inline in the one script or notebook that needs it today.
4. **One object, one name.** Two modules never export the same name for different things (`tests/test_capabilities.py`); a deliberate exception goes into `ALLOWED_SHARED_NAMES` in `scripts/capabilities.py` with its reason.

The table of what to use instead of the usual hand-written code is in [`.claude/rules/code.md`](.claude/rules/code.md), under the same heading.

## Recipes

The step-by-step recipes for the common jobs are the skills in `.claude/skills/<name>/SKILL.md`, plain Markdown that any agent can follow; the read-only reviewers are in `.claude/agents/`. `adopt-template` turns a fresh copy of the template into your project. The maintainer's personal skills ([jejagents](https://github.com/jejjohnson/jejagents)) carry the house style in full; where one disagrees with a rule here, the rule wins.

A research project is not a library other projects build on, so the template ships no downstream plugin or `llms.txt`; the skills are for work inside the project.

## Working in the repo

pixi is the one environment manager and task runner. Its manifest is the `[tool.pixi.*]` tables in `pyproject.toml`, and `pixi.lock` is the lockfile of record. Everything runs through `pixi run <task>`, here and in CI. Never `pip install` or `conda install` into an environment, and never run the system Python: a dependency goes into `[tool.pixi.dependencies]` (or a feature), and into `[project] dependencies` too when the package imports it, and the lock is regenerated.

```bash
pixi install                          # the default environment (-e <env> for another)
pixi run install-hooks                # pre-commit hooks, once per clone
pixi task list                        # every task with its description
pixi run test                         # pytest -v with coverage (what CI runs)
pixi run test-fast                    # pytest -v -o addopts=   (no coverage)
pixi run lint                         # ruff check .   (entire repo; what CI runs)
pixi run format                       # ruff format . && ruff check --fix .
pixi run format-check                 # ruff format --check .
pixi run typecheck                    # ty check src/  (what CI runs)
pixi run check                        # lint + format-check + typecheck + test
pixi run precommit                    # pre-commit on every file
pixi run capabilities                 # regenerate docs/api/capabilities.md
pixi run preprocess                   # also: train, train-zen, evaluate
pixi run train training.lr=0.01 model=baseline   # Hydra overrides
pixi run dvc repro                    # the whole pipeline (dvc repro <stage>: one stage + upstream)
pixi run dvc status                   # what changed since dvc.lock
pixi run dvc dag                      # the stage graph
pixi run dvc add data/raw/<file>      # track a raw file (commit the .dvc pointer)
pixi run dvc push                     # upload data (dvc pull downloads); needs a remote
pixi run dvc metrics diff             # compare metrics with the last commit
pixi run notebooks-to-ipynb           # notebooks/*.py → .ipynb (local only)
pixi run docs                         # myst build --html into _build/html (what pages.yml runs)
pixi run -e docs docs-serve           # myst start (live preview)
pixi run -e jupyterlab lab
pixi run -e marimo marimo-edit
```

Extra arguments after a task name go to its command (`pixi run test-fast tests/test_models.py -k baseline`); the GitHub tasks take positional arguments (`pixi run gh-sub 7 "42 43 44"`, `pixi run gh-block 44 43`).

`[tool.pixi.dependencies]` pins `python` below 3.14: Hydra 1.3 does not run on Python 3.14 (`ValueError: badly formed help string` from argparse). Lift the pin (and re-lock) only once the Hydra release in `pixi.lock` supports it.

Run one test with `pixi run pytest tests/test_models.py::test_baseline_model_init -v -o addopts=`.

### Before every commit

While you work, run the tests of what you changed, once. Before the pull request, run the checks below once, from the repo root, and fix every failure. While you fix one, re-run only what failed; do not repeat a check that passed on the same files. For a bug that is hard to reproduce or a risky change, check as much as you need to.

1. `pixi run check`: lint (the **entire** repo, including `tests/` and `scripts/`; notebooks are excluded by the ruff config), format check, types and the tests, with zero failures.
2. After changing a public name in the package: `pixi run capabilities`.
3. After changing `dvc.yaml`, a stage's script or its configs: `pixi run dvc status` and `pixi run dvc dag`, and `pixi run dvc repro` for the stages you touched (commit `dvc.lock`).
4. After changing a dependency: `pixi lock` and commit `pixi.lock`.
5. After changing `docs/`, `myst.yml` or `references.bib`: `pixi run docs`.

If a check cannot run where you are, say which one and leave it to CI.

## How to work

- State your assumptions. If a request has several readings, name them; if something is unclear, stop and ask; say so when a simpler approach exists.
- Do what was asked, with the least code that solves it, in the style of the file you are in. If you notice other work worth doing, list it at the end and leave it alone.
- A bug fix or a feature comes with the test that would have caught it.

## Review guidelines

Every reviewer reads this section: the geostack plugin's `review` skill and its seven reviewers, this repository's own reviewers in `.claude/agents/`, Codex, and GitHub Copilot, which gets a copy in `.github/instructions/code-review.instructions.md` (`pixi run review-guidelines` writes it; a test fails when it is stale). When a review misses something that a later review or a person catches, add it here with the PR linked.

### Stack-wide checks

The same in every repository of the stack; the plugin's reviewers hold the full checklists.

- Reuse: nothing the diff adds re-implements a name in this repository, its dependencies or a lower layer of the stack.
- Behaviour: no caller gets a different result unless the PR says so; edge cases (empty, length one, `None`, batch shapes, dtypes, `jit` / `vmap` / `grad`) are handled.
- Numerics: the code matches its maths term by term, uses the stable forms (`logsumexp`, `log1p`, solves over inverses), and keeps gradients finite.
- Tests: each new name, branch and error has a test that would fail on a wrong answer, checked against a known value, and light enough for every push.
- Docs: docstrings, comments and pages say what the code does, in the `style-python` and `style-math` styles, and the PR body's claims are true of the diff.
- Style: names, typing, module layout, errors and JAX idioms match the neighbouring code; nothing a linter already reports.
- API and boundaries: a removed or renamed public name is marked breaking; imports point down the stack; every import is declared.

### Research checks

The same in every project made from the research template; `.claude/agents/reproducibility-reviewer.md` holds the full checklist.

- Settings: every value a script uses comes from `cfg`, with its default in `configs/`; no literal hyperparameter in Python.
- Seeds and splits: randomness comes from a seed the caller passes; splits are made once, before any fitting, and nothing fitted sees the test split.
- Pipeline: a changed stage lists in `dvc.yaml` every script, module, config key and input it reads and every path it writes.
- Results: a number or figure in the docs or the PR body comes from a pipeline output or a notebook that reads one, and the PR says which.

<!-- template-example: one bullet under each heading below shows the form; replace them with this project's own. -->

### Commands a reviewer may run

- `pixi run check` runs lint, format, types and the tests; a single file runs with `pixi run pytest tests/test_<module>.py -o addopts=`, and `pixi run dvc status` shows which stages a change leaves stale.

### Conventions no linter sees

- Every `configs/model/*.yaml` names its class in `_target_` and lists that class's constructor arguments, because `train.py` builds the model with `hydra.utils.instantiate` (`tests/test_configs.py`).

### Known traps

- A DVC stage whose output directory holds a git-tracked file (a `.gitkeep`) cannot be reproduced; the stage's script creates the directory instead.

### Do not flag

- Lint in `notebooks/` and `marimo_notebooks/`: ruff skips them on purpose, and CI only checks that the jupytext notebooks parse.

## Git, commits and pull requests

- **Never** push to or merge into `main` / `master` unless explicitly told to ("push to main", "merge to main"). Work on a feature branch and commit locally; never run `git push` unless asked. "Merge the branch" means push the feature branch, not merge into `main`. Confirm before any action that affects a shared branch.
- Commit messages and PR titles follow [Conventional Commits](https://www.conventionalcommits.org/) (`<type>[optional scope]: <description>`) with a lowercase subject; `conventional-commits.yml` validates PR titles. Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. Breaking changes use `!` and a `BREAKING CHANGE:` footer.
- **No AI attribution.** No `Co-Authored-By:` trailer for an AI on any commit and no "Generated with …" line in a PR description, unless the maintainer asks for one; keep human co-authors' trailers.
- **PR descriptions are for a human who did not watch the work:** why first, a small before/after table (for an experiment, the metrics before and after), what stays the same, one or two bullets on how it was tested. Label behaviour as "Today (bug): …" and "After this PR: …". Link review comments rather than naming reviewers.
- Write one `Closes #N` line per issue.
- Releases are cut by release-please (`release-please-config.json`: one Python package at `.`, tags `<package-name>-vX.Y.Z`, the version bumped in `pyproject.toml`); don't bump versions by hand. A release is a natural point to archive results (Zenodo DOI, `CITATION.cff`).
- **Never replace or remove an existing PR title or description.** An agent called for a small follow-up tends to write a fresh description scoped to its own work and silently discard the rest: read the existing description first, treat it as the base, and only append checklist items or update their status.
- Code review follows [`CODE_REVIEW.md`](CODE_REVIEW.md); issues follow the label taxonomy and epic model in [`CONTRIBUTING.md`](CONTRIBUTING.md) (`pixi run gh-labels`, `gh-sub`, `gh-block`, `gh-show`).
- After you fix a review comment, resolve its thread. Fix it in code and push the fix first; do not post a reply. Don't resolve threads you didn't address. Where GraphQL is refused (Claude's cloud sessions), use the GitHub tools the session offers for review threads.

## Plans

Plans and scratch design notes go in `.plans/` (gitignored, never committed); track work in GitHub issues (`docs/templates/wave-backlog.md` drafts a whole wave of them).
