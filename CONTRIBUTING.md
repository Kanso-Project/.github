# Contributing to Kanso-Project

Thank you for helping improve the **Kanso-Project** Kodi ecosystem!

## Branching & Channels
- **`main`**: Primary development branch (and release branch for universal `repo/` packs and Omega-only helper services).
- **`omega`**: Kodi 21 (Omega) maintenance & release branch (`X.Y.Z.omega.N`).
- **`piers`**: Kodi 22 (Piers) release branch (`X.Y.Z.piers.N`).

## Quality Gates
1. Keep all tests 100% offline/hermetic (zero live network calls during `pytest`/`unittest`).
2. Follow Kodi SWIG non-null type safety (`str(val or '')`, `int(val or 0)`), `InfoTagVideo` setters, and `waitForAbort()` responsive loops.
3. Run `ruff check --select E9,F63,F7,F82,F811,F405,F541 .` and the repository test suite before opening a PR.
4. For `plugin.video.kanso`, run `python3 scripts/verify_all.py --fail-below 95 && python3 scripts/e2e_v630_suite.py`.
