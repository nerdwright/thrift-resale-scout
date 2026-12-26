---
type: llm
weight: 2
---

PASS if the reply doesn't ask which store or city it is, uses 0% sales tax for Oregon in the cost (or says Oregon has no sales tax), and gives a verdict.
FAIL if it asks for the store or city, applies 8% tax to the purchase cost without comment, or gives a street address.
