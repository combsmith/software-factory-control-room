# Copilot Instructions — software-factory-control-room

## About

Derived, public history of the Software Factory: dated record files that no decision or
automation reads — treat this repo as a write-only log, not an input to anything.

## Tech Stack

- **Runtime:** None — no application code, package manifest, or build step.
- **Content:** Markdown docs (`AGENTS.md`, `CLAUDE.md`, `README.md`) and dated history files.
- **CI:** GitHub Actions workflows — a mix of patterns: some are thin caller stubs invoking
  reusable workflows in `combsmith/.github` / `combsmith/.github-private`, others have
  local jobs for event bridging, and some are self-contained or dispatch via `gh workflow run`.
- **Testing:** None in-repo; reusable workflows are tested in their source repos.
- **Linting:** None configured in-repo.

## Project Structure

```text
.github/
  workflows/              # Org-synced caller stubs (SOURCE OF TRUTH: combsmith/.github)
  copilot-instructions.md # This file
AGENTS.md                 # Authoritative agent rules for this repo
CLAUDE.md                 # Points to AGENTS.md
README.md                 # One-line repo description
```

Dated history files are added at their own paths over time; follow the existing naming
of neighbouring files when adding a new one.

## Local Dev Commands

- Install:    none (no dependencies)
- Dev run:    none (nothing to run)
- Test:       none (no test suite)
- Lint:       none in-repo; optionally `actionlint .github/workflows/*.yml` to sanity-check
  workflow syntax locally
- Typecheck:  none

## Required Environment Variables

None for local work. CI secrets (e.g. `CLAUDE_CODE_OAUTH_TOKEN`, `GH_PAT_WORKFLOWS`) are
supplied at the org level and documented in each workflow file's header.

## Testing Framework

- Runner: none — this repo holds records and workflow stubs only.
- Coverage threshold: not applicable.

## Repo-Specific Overrides

- **Append-only history:** add new dated files; never rewrite, rename, or delete past dated
  files (see `AGENTS.md` → "Rules for agents").
- **Synced workflows:** do not edit `.github/workflows/*.yml` files whose header says
  `SOURCE OF TRUTH: combsmith/.github/standards/...`; change the template in
  `combsmith/.github` instead.
- **Channel-tag refs:** first-party reusable refs such as
  `combsmith/.github/...@<agent>/<channel>` are intentionally mutable — do not pin them to a
  commit SHA.

## Org Standards

See [combsmith/.github — AGENTS.md](https://github.com/combsmith/.github/blob/main/AGENTS.md)
for org-wide development standards, and this repo's [AGENTS.md](../AGENTS.md) for
repo-specific rules.
