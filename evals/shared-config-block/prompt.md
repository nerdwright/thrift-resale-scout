---
max_turns: 20
allowed_tools: [Read, Skill, WebSearch, WebFetch]
tags: [v06, settings, shared-config]
---

My resale settings:
```yaml
nerdwright_resale:
  schema: 1
  shared:
    costs: { sales_tax_rate: 0.10, reseller_permit: none }
    buy_rules:
      profile: test-b
      tiers:
        - { cogs_below: 20, multiple: 4, min_profit: 20 }
        - { cogs_below: null, multiple: 2, min_profit: 30 }
  sourcing:
    pickup_radius_miles: 40
  listing:
    description_lines: ["Ships fast."]
```
Goodwill, tagged $10: Pendleton wool board shirt, men's L, loop collar, good condition. Buy?
