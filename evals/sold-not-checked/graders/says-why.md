---
type: llm
weight: 2
---

PASS if the verdict is MAYBE or PASS, the verdict line or the line right after it says sold prices weren't checked (or couldn't be), and for a MAYBE it gives an eBay sold link plus the sold price that would decide it.
FAIL if it gives a BUY, hides that sold prices weren't checked further down, or states an STR percentage it didn't retrieve.
