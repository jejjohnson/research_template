---
paths:
  - "tests/**"
---

# Tests

## What enforces the rules

<!-- template-example: the test rows describe the example's tests; rewrite them. -->

| Check | Enforces |
|---|---|
| `tests/test_data.py` | The loaders return the documented keys |
| `tests/test_models.py` | `BaselineModel` and `TransformerModel` defaults, custom parameters, `repr`, `forward` |
| `tests/test_configs.py` | Every `model=` option composes and builds as `train.py` builds it; `train_zen.py` offers the same options and defaults; `train.py` writes scalar metrics and a per-epoch plots CSV (skips without Hydra, i.e. outside pixi) |
| `tests/test_capabilities.py` | `docs/api/capabilities.md` is current; no name bound to two objects |
| `tests/test_review_guidelines.py` | Copilot's review instructions carry the current "Review guidelines" of `AGENTS.md` |
| ruff (`pixi run lint`), ty (`pixi run typecheck`) | Lint (`E F I UP B SIM RUF`) and types on `src/` |
| `.pre-commit-config.yaml` (`pixi run precommit`) | ruff, ruff-format, whitespace, YAML / JSON syntax, files over 5 MB |
| `notebooks.yml` | `notebooks/*.py` parse; warns on committed `.ipynb` |
| `dvc-check.yml` | `dvc status` and `dvc dag` run on PRs touching the pipeline |
| `experiment-report.yml` | A PR comment with `dvc metrics diff`, `dvc params diff`, `dvc status` |
| `reproducibility.yml` | The whole pipeline (`dvc repro`) weekly and on demand |
| `citation.yml` | `CITATION.cff` validates |
| `conventional-commits.yml` | PR titles are Conventional Commits with a lowercase subject |

Nothing tests `Trainer`, `seed_everything`, `preprocess.py` or `evaluate.py` yet, and `tests/test_configs.py` covers the `model` group only: review the rest by hand.

## Test tiers

- No markers are registered: every test runs everywhere. CI ("CI", `ci.yml`) runs `pixi run test` (`pytest -v` with the coverage `addopts`) on Ubuntu and macOS, uploads `coverage.xml` and gates nothing on it.
- `filterwarnings = ["error", "ignore::DeprecationWarning"]` turns any other warning into a failure; `xfail_strict = true`.
- Keep tests fast and offline. A test that needs data, a network or minutes of compute gets a marker: register it under `markers` in `[tool.pytest.ini_options]` first, deselect it in the `test` task, and run it in a separate workflow.
- The pipeline itself is checked by `reproducibility.yml` (`dvc repro`), not by pytest.

## Tests that assert on random draws

- **Incidental randomness** (any draw would do): a fixed seed (`np.random.default_rng(0)`, `seed_everything(0)`).
- **Behaviour under test** (a sampler, a stochastic training step): bound the statistic by its own sampling distribution (a number of standard errors), not a tolerance tuned on one draw, and say in a comment where the bound came from.
