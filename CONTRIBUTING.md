# Contributing to Kanso-Project

Thank you for helping improve the **Kanso-Project** Kodi ecosystem!

- **Contributor Quickstart & Governance:** [`development.kanso/README.md`](https://github.com/Kanso-Project/development.kanso/blob/main/README.md) · [`development.kanso/AGENTS.md`](https://github.com/Kanso-Project/development.kanso/blob/main/AGENTS.md)
- **Project Board & Backlog:** [`Kanso-Project Management` (Project #2)](https://github.com/orgs/Kanso-Project/projects/2)
- **Security Disclosures:** See [`SECURITY.md`](SECURITY.md) — use Private Vulnerability Reporting for real vulnerabilities.

## Workspace Setup

Clone an individual repository standalone, or bootstrap the full multi-repo workspace via [`development.kanso`](https://github.com/Kanso-Project/development.kanso):

```bash
mkdir Kanso-Project && cd Kanso-Project
git clone https://github.com/Kanso-Project/development.kanso.git
python3 development.kanso/scripts/setup_workspace.py --clone-all
```

Place optional machine-specific notes (local test device IPs, Git signing preferences) in gitignored `AGENTS.local.md` rather than editing tracked `AGENTS.md` files.

## Issue Forms, PR Linkage & Kanban Flow

- Use the org-wide Issue Forms (`01-bug-report`, `02-feature-request`, `03-concern-telemetry`, `04-scraper-broken`) so native **Issue Types** and **Org Issue Fields** populate cleanly on [Project #2](https://github.com/orgs/Kanso-Project/projects/2).
- Link pull requests to tracked issues using `Closes #N` / `Fixes #N` for standard bugs and features.
- For PRs fixing **`Concern`** telemetry issues awaiting live `PRODUCTION_CONFIRMED` device verification (`audit_onn_logs.py`), use **`Refs #N`** instead of `Closes #N` so GitHub does not auto-close the issue before live confirmation.

## Branching & Channels

- **`main`**: Primary development branch (and release branch for universal `repo/` packs and single-branch add-ons).
- **`omega`**: Kodi 21 (Omega) maintenance & release branch (`X.Y.Z.omega.N`).
- **`piers`**: Kodi 22 (Piers) release branch (`X.Y.Z.piers.N`).

## Quality Gates

1. Keep all tests 100% offline/hermetic (zero live network calls during `pytest`/`unittest`).
2. Follow Kodi SWIG non-null type safety (`str(val or '')`, `int(val or 0)`), `InfoTagVideo` setters, and `waitForAbort()` responsive loops.
3. Keep all docs, skills, scripts, logs, and changelogs portable (no local workstation paths, tokens/cookies, or RFC 1918 LAN IPs).
4. Run `ruff check --select E9,F63,F7,F82,F811,F405,F541 .` and the repository test suite before opening a PR.
5. For `plugin.video.kanso`, run `python3 scripts/verify_all.py --fail-below 95 && python3 scripts/e2e_v630_suite.py`.
6. From a full workspace, run `python3 development.kanso/scripts/verify_kanso_ecosystem.py`.
