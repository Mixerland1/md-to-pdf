# Session handoff — 2026-12-02

Session: mdpdf-dev-20261202-retro
Counter: 6/6 (warning 4, limit 6), CLOSED.
Counter introduced retrospectively. At least six coherent stages are documented in the current conversation: metadata and table controls (b8), save confirmation (b9), inline import and rounded/vector welcome surfaces (b10–11), compact formatting toolbar and embedded preset editor (b12), Phantom preset and painter SVG (b13), desktop UX/import/installer (b14). Updater repair b15 is follow-up to the desktop stage; do not increment twice. Earlier stages are not reconstructed precisely. No claim that all visual changes were manually accepted.

## Verified checkpoint
Repository Mixerland1/md-to-pdf, branch develop/v0.4.0.
Code commit a5241c2275ea17ffc4bf0cc7b94944b472cd356c.
Stable main d0583f37a5593db4355c75e28c3b07f0a5c36090 unchanged.
Beta 15 published (release v0.4.0b15, target a5241c2); Windows Setup.exe, portable Windows x64 ZIP and SHA256SUMS.txt present.
Tests workflow 45797329990: success.
Desktop workflow 45797329813: Windows success, publish success, both macOS jobs failure; overall failure. Do not present as all-platform PASS.
Beta 14 published, but its Linux GUI smoke workflow failed on a test timing issue; b15 Tests workflow passes.
Windows installer tested by CI; no manual proof that user's local installation/update completed. User reported portable update from Beta 13 restarted Beta 13. Exact local cause unconfirmed. Beta 15 improves environment cleanup, move retries, startup version acknowledgment and rollback logging. Old portable updater cannot be fixed retroactively by source changes alone.

## Next step
First establish user's actual installed/running version and whether Setup.exe is used. If still running 13, recommend the published Beta 15 installer once rather than relying on the old portable updater. Check installed path, shortcut target, and local logs if needed; avoid deleting old copy until user documents and settings are safe. Beta 15 install URL:
https://github.com/Mixerland1/md-to-pdf/releases/download/v0.4.0b15/MD-to-PDF-Windows-Setup.exe
Then manually accept Beta 14/15 UX: exact centered card, Ctrl+wheel, folder opens welcome and can return, icons/tooltips, moving rays along tracks, PDF/DOCX/XLSX/XLS/CSV import, installer in Program Files and desktop shortcut. Preserve user source files. PDF OCR and legacy DOC unsupported; Excel cached values; Word semantic text/tables import rather than faithful layout. Phantom preset and painter are awaiting real-document visual acceptance. Mac build remains unresolved; prioritize user's Windows workflow.

## New chat prompt
Continue MD to PDF project (Mixerland1/md-to-pdf). Read current remote develop/v0.4.0, docs/SESSION_PROTOCOL.md, docs/SESSION_HANDOFF.md, docs/ROADMAP.md, docs/UX.md, docs/UPDATES.md and current release notes. Do not rely on stale checkpoint if branch has advanced. Start a new independent development session at 0/6; warn at 4/6, close at 6/6; count completed stages only, not intermediate fixes, checks or reruns. Check actual GitHub tests and releases. Last confirmed published release is Beta 15, with Windows and publication PASS, Tests PASS, Mac failures. Prior user reported Beta 13 restarted after updating; local cause not confirmed. First verify local installation and update behavior, then continue acceptance/fixes based on user feedback. No beta merge into main without explicit stable integration approval. Keep the compact interface and startup-only update discovery. Do not publish private documents. At closure save handoff and continuation prompt.
