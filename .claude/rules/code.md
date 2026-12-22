---
paths:
  - "src/**"
  - "scripts/**"
  - "notebooks/**"
  - "marimo_notebooks/**"
---

# Code

## What it is built on

| Tool | Used for | The rule it brings |
|---|---|---|
| **NumPy** / `random` (optionally PyTorch) | Numerics and random draws | Seed once per run, from the config, with the package's seeding helper (`seed_everything(cfg.training.seed)` in the example); in new code prefer an explicit `np.random.default_rng(seed)` passed down. |
| **pytest**, **ruff**, **ty** | Tests, lint and format (line length 88), type checks | See "Before every commit" in `AGENTS.md`. |

## Reuse before you write

<!-- template-example: the names below are the example's; rewrite for your package. -->

| You are about to write… | Use instead |
|---|---|
| `random.seed(…)`, `np.random.seed(…)`, `torch.manual_seed(…)` at the top of a script | `myproject.utils.reproducibility.seed_everything(cfg.training.seed)` |
| File reading from `data/raw` or `data/processed` in a script or notebook | `load_raw_data`, `load_processed_data` (extend them) |
| An epoch loop in a script | `Trainer.train` |
| A model class in a script or notebook | `src/myproject/models/` (`BaselineModel` as the pattern) |
| A literal learning rate, epoch count, seed or split fraction | a key in `configs/` (`training.lr`, `training.seed`, `configs/data/*.yaml`), overridden on the command line |
| A config dataclass written by hand | hydra-zen `builds(TheClass, populate_full_signature=True)` |
| A shell script that runs the steps in order | a stage in `dvc.yaml`, run with `dvc repro` |
| A loop calling `jupytext` / `nbconvert` to make `.ipynb` files | `scripts/convert_notebooks.py` (`pixi run notebooks-to-ipynb`) |
| `os.path.join`, string paths | `pathlib.Path` |
| A reference typed into a page | an entry in `references.bib`, cited with `[@key]` |

## The package: pure, typed, tested

- Reusable code lives in `src/<package>/`, one concept per subpackage; the public functions and classes have type hints and Google-style docstrings in the `python-style` layout (a one-line summary, the defining equation in Unicode, `Algorithm:` for a method, `Args:` with each name's meaning and symbol, `Returns:`, `Raises:`, `Examples:`) and appear in the capability index.
- Functions take plain arguments (paths as `str | Path`, numbers, arrays) and return values; they do not read configs, environment variables or global state, and do not write files unless that is their job and the path is an argument.
- Randomness comes from a seed or generator the caller passes, or from `seed_everything` called once by the entry point.
- Every public function or class has a test in `tests/`.

## House style: Python

`python-style` is the house style. Its general rules hold for the package, the scripts and the notebooks:

- Python 3.12+, `from __future__ import annotations` in every module, type hints on every public function, `X | None` over `Optional`, `pathlib.Path` for filesystem work, specific exceptions with `raise … from …`, ruff with line length 88.
- Every module opens with a docstring saying what it holds, in one or two sentences.
- Docstrings follow the layout in "The package: pure, typed, tested" above; `Examples:` gives two or three cases (typical, edge, composition), and `References:` names the paper (a `references.bib` key) when one defines the method.
- Comments go above the line, never beside it. A mathematical line has its Unicode equation above it (`# ŷ = W x + b`), a long function is split into stages with step headers (`# --- whiten ---`), and every other comment says why, not what.
- Names are descriptive (`posterior_precision`, not `Lam`); the symbol lives only in the equation comment.
- One operation per line, no nested calls that hide an intermediate result.
- One package base error; subclasses are named by what failed.
- Extract only real duplicates (code that must change together); code that merely looks alike stays separate.
- Configs: objects round-trip through `get_config()` / `from_config()` where they are configured, and Hydra / hydra-zen builds the run configs on top ("Configs" in `.claude/rules/pipeline.md`).

Its JAX/Equinox rules apply when the project uses JAX: logic under `src/<package>/_src/` with public modules that only re-export, jaxtyping with the shared dim vocabulary, einx instead of `axis=` / `.T` / `reshape` / `[:, None]`, lineax for solves, arrays in `eqx.Module`s with `__check_init__` and `eqx.error_if`, `key` keyword-only and last, no silent dtype casts, and the four tests per public forward function (closed-form oracle, hypothesis properties, gradient check, transform invariance).

**CLIs and scripts** use `cyclopts` for arguments and `loguru` for output; never argparse, click, typer, progress `print`s or stdlib `logging`. Hydra entry points (`scripts/train.py`, `train_zen.py`) keep Hydra's own command line. `scripts/capabilities.py` and `scripts/convert_notebooks.py` still use `argparse`; move them over when you next change them, adding `cyclopts` and `loguru` to `[tool.pixi.feature.dev.dependencies]` (or to `[tool.pixi.dependencies]` if a pipeline stage needs them).
