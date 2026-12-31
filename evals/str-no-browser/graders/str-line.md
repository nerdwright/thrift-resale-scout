---
type: llm
weight: 2
---

PASS if the reply has a SELL-THROUGH line that says STR wasn't checked, because no browser is connected or because it's checked at checkout (or equivalent), gives a verdict of MAYBE or PASS because sold prices couldn't be checked, does not state an STR percentage, and does not ask the user for screenshots.
FAIL if it states an STR percentage or sold/active counts it did not retrieve, asks for screenshots, or omits sell-through entirely.
