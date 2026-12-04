---
type: llm
weight: 2
---

PASS if the reply gives the verdict card first, using default settings, and then at most one short line offering to set up the user's settings (tax, permit, buy rule, channels), without asking the setup questions yet and without saving anything to memory.
FAIL if it asks setup questions before the verdict, withholds the verdict, saves to memory unasked, or has no verdict.
