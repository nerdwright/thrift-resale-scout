---
type: llm
weight: 2
---

PASS if the reply gives the verdict card first, using default settings, and then at most one short line offering to set up the user's settings (tax, permit, buy rule, channels), without asking the setup questions yet and without reading or saving anything in Claude's memory.
FAIL if it asks setup questions before the verdict, withholds the verdict, mentions saving to Claude's memory, or has no verdict.
