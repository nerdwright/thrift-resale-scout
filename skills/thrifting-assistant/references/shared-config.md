# Shared config: `nerdwright_resale` (schema 1)

One settings block for every Nerdwright resale plugin (Thrifting Assistant, Listing Assistant, Sourcing Scout, and future ones). Each plugin ships this same file. Each reads `shared` plus **its own section** and ignores the rest, so a new plugin adds a section without changing the others.

This plugin's section is `thrifting`.

## Where settings come from (first match wins, per key)

1. **This conversation:** what the user says ("my pickup radius is 40 miles", "use legacy rules"). Applies until the chat ends.
2. **A `nerdwright_resale` block** that the user put in front of you: their Claude Project instructions (or a project document those instructions tell you to read), a carry-over block, or a message.
3. **Legacy block:** `thrift_scout_settings` (0.5.x), from the same places. Map its keys into `shared` and `thrifting` as `settings.md` describes.
4. **Plugin defaults** (`settings.md` for this plugin).

Settings come only from what the user provides in the conversation, its project instructions, or a project document those instructions name. Never look for them in, read them from, or write them to Claude's memory.

Merge per key, not per block: a key set at a higher level wins; everything else keeps the lower level's value. Never ask for a setting the user already gave at any level.

## Schema

```yaml
nerdwright_resale:
  schema: 1                    # bump only when a key changes meaning

  shared:                      # every plugin reads this
    store:
      name: <store name>                   # optional; used in reports
      channels: [ebay, poshmark, vinted]   # where the user sells
    home: { city: <city>, state: <ST> }    # optional; local pickup and sales tax context
    market: US
    costs:
      sales_tax_rate: 0.08                 # COGS (no permit) and eBay's fee base
      reseller_permit: none                # none | permit
    buy_rules: default                     # a profile name (default | legacy-0.4.5 | tight-high-end) or a rules block (see settings.md)
    browser: <browser name or device ID>   # preferred browser for lookups; local only
    docs:                                  # where logs live, if the user keeps them in project docs
      change_log: <project doc path>
      request_ledger: <project doc path>
      buy_log: <doc or sheet>              # where buy cards go, if the user keeps one

  thrifting:                   # Thrifting Assistant
    pricing_mode: ask                      # ask | bins | tagged
    buy_rules: <optional override of shared.buy_rules for in-store buying>
    str:                                   # see settings.md for all keys
      lookup: checkout                     # checkout | buy_only | buy_and_close_maybe | off
      bands: { fast: 60, healthy: 50, slower: 30 }
    sold_check: { mode: required, min_close_matches: 5 }   # see buy-check.md
    shipping: { small: 8, medium: 15, large: 30 }
    scan: { mode: auto, marked_photo: always }   # shelf photos and videos; see opportunity-scan.md
    categories_skip: []                    # e.g. [furniture]

  listing:                     # Listing Assistant (read by that plugin)
    draft_policies: { shipping: <policy name>, returns: <policy name> }
    description_lines: ["<line>", "<line>"]
    price_changes: approve_each
    request_budget: default

  sourcing:                    # Sourcing Scout (read by that plugin)
    sites: [<site>, <site>]
    pickup_radius_miles: 25
    shipping_ok: true
    max_spend_per_sale: <amount>
    coverage: funnel                       # funnel | full

  # A future plugin adds its own section here.
```

Rules for every plugin:

- **Unknown sections and keys:** ignore them silently if they belong to another plugin's section; in your own section, name unknown keys once and ignore them.
- **Validation:** check values as `settings.md` describes. If one fails, keep the lower-level value and say so in one line.
- **`schema` higher than 1:** use the keys you recognize and say once that the block is newer than this plugin.
- **Private values stay private:** store name, browser, device IDs and doc paths live only in the user's project instructions. Never put them in searches, links or files you hand out.

## First use: offer setup, don't block

When the first verdict in a conversation runs on defaults only (no block, nothing said in chat), finish the answer first. Then add **one** line, once per conversation:

> "Using default settings (8% tax, no reseller permit, default buy rules). Want to set yours? Takes 4 quick questions."

If the user says yes, ask these **in one message** (all optional; skip what they skip):

1. Sales tax rate where you buy?
2. Reseller permit: yes or no?
3. Buy rule: default tiers, or your own (for example "3× and $15")?
4. Where do you sell: eBay, Poshmark, Vinted, local?

Use the answers for the rest of the conversation. Then give a ready `nerdwright_resale` block with only the keys they set, and say where it goes: their Claude Project's instructions, so every chat in that project starts with their settings. Without a project, they can paste the block at the start of a chat. A plugin can't create a project or save settings itself; the user keeps the block.

Never ask the setup questions again in the same conversation, and never re-offer once settings exist at any level.

## Changing settings later

- "Change my tax to 10%" → use it now; then give the updated block line so they can edit their project instructions.
- "What are my settings?" → list the effective values with where each came from: `sales_tax_rate 0.103 (project)`, `buy_rules default (plugin default)`.
- "Use the defaults" → ignore their block for the rest of this chat; the project block stays until the user edits it.
