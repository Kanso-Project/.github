# Contributing to Kanso-Project

Thank you for helping improve the **Kanso-Project** Kodi ecosystem!

## Workspace Setup

Clone an individual repository standalone, or bootstrap the full multi-repo workspace via [`development.kanso`](https://github.com/Kanso-Project/development.kanso):

```bash
mkdir Kanso-Project && cd Kanso-Project
git clone https://github.com/Kanso-Project/development.kanso.git
python3 development.kanso/scripts/setup_workspace.py --clone-all
```

Place optional machine-specific notes (local test device IPs, Git signing preferences) in gitignored `AGENTS.local.md` rather than editing tracked `AGENTS.md` files.

## Branching & Channels
- **`main`**: Primary development branch (and release branch for universal `repo/` packs and single-branch add-ons).
- **`omega`**: Kodi 21 (Omega) maintenance & release branch (`X.Y.Z.omega.N`).
- **`piers`**: Kodi 22 (Piers) release branch (`X.Y.Z.piers.N`).

## Quality Gates
1. Keep all tests 100% offline/hermetic (zero live network calls during `pytest`/`unittest`).
2. Follow Kodi SWIG non-null type safety (`str(val or '')`, `int(val or 0)`), `InfoTagVideo` setters, and `waitForAbort()` responsive loops.
3. Keep all docs, skills, scripts, and changelogs portable (no local workstation paths or RFC 1918 LAN IPs).
4. Run `ruff check --select E9,F63,F7,F82,F811,F405,F541 .` and the repository test suite before opening a PR.
5. For `plugin.video.kanso`, run `python3 scripts/verify_all.py --fail-below 95 && python3 scripts/e2e_v630_suite.py`.
6. From a full workspace, run `python3 development.kanso/scripts/verify_kanso_ecosystem.py`.
