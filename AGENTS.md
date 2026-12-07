# AGENTS.md — software-factory-control-room

Derived, public history of the Software Factory (dated files). Nothing in this
repository is read by any decision; it is a record only.

## Rules for agents

- `.github/workflows/*.yml` files whose header says
  `SOURCE OF TRUTH: combsmith/.github/standards/...` are synced verbatim from
  the org template. Do not edit them here; change the template in
  `combsmith/.github` instead.
- First-party reusable workflow refs on moving channel tags
  (`combsmith/.github/...@<agent>/<channel>`) are intentional mutable refs.
  Do not pin them to a commit SHA.
- Treat history files as append-only records; do not rewrite past dated files.
- Org standards: https://github.com/combsmith/.github/blob/main/standards/agent-standards.md
