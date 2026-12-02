# Development session protocol

Adopted 2026-12-02 from the ИИсполнители main-development workflow (warning 4 / limit 6).
This is a work-unit counter, not a token counter or measurement of the actual context window.

- Start every new development chat at 0/6 with an independent session ID. Read this protocol, SESSION_HANDOFF.md, ROADMAP.md, UX.md, UPDATES.md and latest release notes from the current remote development branch.
- Increment exactly once after a coherent requested development stage has been implemented, committed and its available verification status recorded. Distinguish implemented/released from manually accepted. Do not mark missing acceptance as passed. Intermediate commits, reruns, build fixes, regression checks, repeated messages and fixes to the same stage do not consume additional units; other chats' work does not count.
- After each completed stage show a receipt: session ID, n/6, warning threshold 4, status OPEN/WARN/CLOSED, stage, commit, test/release state, remaining units.
- At 4/6 explicitly warn that two stages remain. At 6/6 close the session before taking new work: synchronize remote branch, record exact verified checkpoint, unresolved issues and continuation prompt in SESSION_HANDOFF.md. No new development task in the closed chat; hand off to a new one.
- Retrospective adoption in a long chat: reconstruct conservatively from known completed stages; if at least six are established, saturate at 6/6 and close. Never invent an exact historical total when the earlier context is incomplete.
- Work on develop/v0.4.0 until explicit stable-release integration authorization. Do not merge beta to main simply to close a chat. Verify remote commit and releases. Keep original user files and private guide materials out of public repository.
- Do not claim CI success or release before evidence. Windows-only beta is allowed if Windows and publication checks pass; disclose Mac failures. Preserve automatic update discovery on startup; no permanent update button.
