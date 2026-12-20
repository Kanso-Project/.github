## Summary
- What does this PR change and why?

## Linked Issue
- Standard Bug / Feature / Task: `Closes #<issue-number>` (or `Fixes #<issue-number>`)
- **Telemetry `Concern` awaiting live `PRODUCTION_CONFIRMED` verification:** use **`Refs #<issue-number>`** instead of `Closes #` so GitHub does not auto-close the concern prematurely on merge before passive `audit_onn_logs.py` confirmation.

## Channel Target
- [ ] `main` (development / universal `repo/`)
- [ ] `omega` (Kodi 21)
- [ ] `piers` (Kodi 22)
- [ ] `webext` (`gatecrasher-webext` Firefox / Chrome)
- [ ] `data` (`database.anime.kanso`)
- [ ] `infra / dev` (`development.kanso` / `.github`)

## Verification Checklist
- [ ] `ruff check --select E9,F63,F7,F82,F811,F405,F541 .` passes
- [ ] Hermetic offline test suite passes (`verify_all.py --fail-below 95` or `pytest tests`)
- [ ] `python3 development.kanso/scripts/check_doc_triggers.py --repo <repo> --working-tree --mode strict` passes (supporting docs synced)
- [ ] `python3 development.kanso/scripts/verify_kanso_ecosystem.py --checks-only` passes (zero leaks, zero workflow warnings)
- [ ] Zero API keys, OAuth tokens, cookies, local workstation paths, or RFC 1918 LAN IPs committed
- [ ] Kodi 21 (Omega) and Kodi 22 (Piers) compatibility verified (SWIG coercion, `InfoTagVideo`, `waitForAbort`) if touching add-on code
