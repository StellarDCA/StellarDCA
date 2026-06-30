# StellarDCA — Project Context Log

This file tracks every edit, decision, and development session across the
StellarDCA project. Update it at the end of every working session — newest
entry on top.

## Project structure

StellarDCA is split across four git repos, all under the `StellarDCA` GitHub org:

- **StellarDCA** (this repo) — root-level docs and cross-project context only.
- **dca-vault-contract** — Trustless DCA vault on Stellar Soroban, automated
  dollar-cost averaging with SDEX execution.
- **dca-vault-backend** — Schedule executor, price-history indexer, and
  portfolio API.
- **dca-vault-frontend** — Vault creation, dashboard, and portfolio UI.

Each subproject is committed and pushed independently, one repo at a time.

## Session log

### 2026-06-30

- Discovered the workspace already contained three initialized repos
  (`dca-vault-backend`, `dca-vault-contract`, `dca-vault-frontend`), each with
  a single `chore: initialize workspace` commit and a README stub, already
  pushed to `github.com/StellarDCA/*`.
- Initialized a root-level git repo at `StellarDCA/` to hold cross-project
  documentation. Decided **not** to make it a monorepo or set up submodules —
  the three subprojects keep independent history/remotes; the root repo only
  tracks top-level files.
- Added `.gitignore` at the root excluding the three subproject folders, so
  the root repo never tracks them as gitlinks.
- Added `.vscode/settings.json` (`git.scanRepositories`) so VS Code's Source
  Control activity bar surfaces all four repos (root + 3 subprojects).
- Created this `context.md` as the running project log.
- Created a new `StellarDCA/StellarDCA` GitHub repo for the root docs.
