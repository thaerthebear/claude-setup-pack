---
description: Review the current diff for real bugs and simplifications
---

Review my current uncommitted changes (`git diff`).

Focus ONLY on real problems, ranked by severity:
1. Correctness bugs and edge cases that will actually break.
2. Security issues (injection, secrets, missing auth/validation at trust boundaries).
3. Simplifications — code that could reuse something that already exists, or is over-engineered.

For each finding: file:line, one-line problem, and the fix. Skip style nits. If it's clean, say so.
