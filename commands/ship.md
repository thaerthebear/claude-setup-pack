---
description: Run the full pre-ship gate before committing
---

Get this change ready to ship:
1. Run the tests. If any fail, fix the root cause (not the symptom) and re-run until green.
2. Run the linter/typechecker and fix what's broken.
3. Summarize what changed in 2-3 bullets.
4. Propose a conventional-commit message (`type(scope): summary`).

Do NOT commit or push — stop after proposing the message so I can review.
