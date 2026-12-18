# Final checklist: before 8:59 AM WAT (07:59 UTC), Sat 19 Dec 2026

## 1. Repo hygiene (PowerShell, in the project folder)
- [ ] `git status`: `.venv`, `.openminion`, `reports`, `__pycache__` are **not** listed (they're in `.gitignore`)
- [ ] No key anywhere: `Select-String -Path *.py,*.md,docs\*,examples\*\* -Pattern "gsk_","AIza","AQ\."` prints nothing
- [ ] `python -m pytest -q` shows **16 passed**
- [ ] `python phishcheck.py samples --offline` shows 3 phishing, 1 likely safe

## 2. GitHub repo `theguynextd0r/phishcheck` (public)
- [ ] Pushed; README renders; the `examples/run-07-groq-all-four/` links open
- [ ] Demo video link pasted into README (replacing `TODO: paste the link`) and pushed again

## 3. Demo video (1-5 min)
- [ ] Follows `docs/DEMO_SCRIPT.md`; **no API key visible**
- [ ] Uploaded (YouTube Unlisted or Drive "anyone with link"); the link opens in a private/incognito window

## 4. OpenMinion bonus
- [ ] Searched existing issues for "structured_timeout_seconds" / "auto_fact_extraction timeout": none found
- [ ] Issue opened from `docs/upstream/ISSUE_afe_timeout.md` (replace the repro link if needed)
- [ ] Fix PR opened against **`dev`** from your fork, with the patch from `docs/upstream/0001-fix-afe-timeout-hint.patch` and the body from `docs/upstream/PR_afe_timeout.md` (fill in `#<ISSUE_NUMBER>`)

## 5. Hackathon PR
- [ ] Repo confirmed on Discord (expected: `cortensor/community-projects`)
- [ ] Folder `tools/phishcheck/` added from branch `dev-theguynextd0r`, PR opened with the body from `docs/SUBMISSION.md` part B
- [ ] All `VIDEO_LINK` / `ISSUE_LINK` / `FIX_PR_LINK` placeholders replaced

## 6. DoraHacks
- [ ] "Submit Build" on https://dorahacks.io/hackathon/2418 with the text from `docs/SUBMISSION.md` part A
- [ ] Links: repo, video, hackathon PR, issue, fix PR
- [ ] Submitted **before 8:59 AM WAT**; screenshot of the confirmation saved

## 7. Afterwards
- [ ] Rotate (delete and recreate) the Groq key if it was ever shown anywhere
