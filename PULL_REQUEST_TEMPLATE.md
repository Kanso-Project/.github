## Summary
- What does this PR change and why?

## Channel Target
- [ ] `main` (development / universal)
- [ ] `omega` (Kodi 21)
- [ ] `piers` (Kodi 22)

## Verification Checklist
- [ ] `ruff check --select E9,F63,F7,F82,F811,F405,F541 .` passes
- [ ] Hermetic test suite passes (`verify_all.py --fail-below 95` or `pytest tests`)
- [ ] `addon.xml`, `changelog.txt`, and `news.txt` metadata updated if releasing
- [ ] Kodi 21 (Omega) and Kodi 22 (Piers) compatibility verified (SWIG coercion, `InfoTagVideo`, `waitForAbort`)
