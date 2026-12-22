# CLAUDE.md

@AGENTS.md

## Claude Code specifics

- **Template.** Passages marked `<!-- template-example: … -->` in the agent files and `.claude/rules/` describe the bundled example (`myproject`); after adopting the template, rewrite them from your own code (the `adopt-template` skill).
- **Personal skills** from [jejagents](https://github.com/jejjohnson/jejagents), when installed in `~/.claude/skills/`, set the house style: `python-style` for any Python, `eman-style-math` for any maths, `code-sketch` for pseudocode, `eman-prose-tech` for write-ups (with `write-up-results`), `derivation` / `derivation-myst` for derivations in the docs, `report` before `gh-issue`. Where a skill and the rules here disagree, the rules win.
- **Subagents** (`.claude/agents/`), both read-only, both used by `myproject-review`; run them on any diff that adds code, configs or pipeline stages, once, before the pull request:
  - `reuse-reviewer`: does the diff re-implement something in the package (`docs/api/capabilities.md`), a script, a config or a tool, or put reusable code in a script or notebook?
  - `reproducibility-reviewer`: seeds, hard-coded settings, incomplete DVC stages, leakage between splits, metrics written where nothing reads them, working-directory paths, results that cannot be regenerated.
- **GitHub.** GraphQL is blocked in Claude sessions, so issues, sub-issue and blocked-by links go through REST (`gh api repos/...`, as `link-gh-issues` and `.github/scripts/link-issues.sh` do). When the `gh` CLI is unavailable, use the GitHub MCP tools for the same operations (PRs, issues, review threads, check runs).
- **Commits.** No `Co-Authored-By: Claude` trailer and no "Generated with Claude Code" line, unless the maintainer asks.
