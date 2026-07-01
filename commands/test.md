---
description: Write a failing test that reproduces a bug, then fix it
argument-hint: [describe the bug]
---

Bug: $ARGUMENTS

1. First write a test that reproduces this bug and fails for the right reason. Show me the failing output.
2. Then fix the root cause — grep every caller of the function you touch so sibling paths aren't left broken.
3. Re-run until the new test (and the existing suite) pass.
