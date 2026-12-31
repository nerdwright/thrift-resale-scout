# Buy check: first pass, sold check, checkout

Three steps, each on fewer items than the one before. Speed in the aisle, certainty at the register. The goal: the user never pays for something and finds out at home that it doesn't sell.

| Step | When | What you check | eBay sign-in | Answer |
| --- | --- | --- | --- | --- |
| **1. First pass** | Every item | Photo ID, web search, asking prices | No | 🔴 PASS or promising |
| **2. Sold check** | Promising items only, on your own, without being asked | Real sold prices and how many sold in 90 days | Yes, the user's own browser | 🟢 BUY (cart it), 🟡 MAYBE, or 🔴 PASS |
| **3. Checkout** | The user says "checkout" | Sell-through (STR) on what's in the cart | Active counts: no. Sold counts: reuse step 2 | ✅ PAY or ↩️ PUT BACK |

**A 🟢 BUY in the aisle means "put it in the cart", not "pay for it".** Write it as `🟢 BUY, cart it`. Checkout makes the final call.

**Metal priced on melt is the exception:** if a retrieved, dated MELT value alone clears the rule, it needs no sold check or STR.

This applies to tagged prices. In bins mode, step 2 is optional (the item costs little) and checkout still runs when the user asks for it.

## At the start of a trip: test the connection

When the user says they're heading to a store or starting a trip, or sends the first tagged item from a store, run one test sold search (`levis 501`) in their browser and say the result in one line:

- **Works:** "Sold prices: connected."
- **Doesn't:** "Sold prices: not connected (<no browser | eBay wants a sign-in | eBay showed a check>). I can still sort items, but promising ones stay 🟡 until sold prices are checked." If it needs a sign-in, the user does that themselves.

Once per conversation, or again when the user says they've fixed it. Never hold up a verdict for it.

## Step 1: first pass

- Obvious passes get no search ("no comps pulled").
- Otherwise use web search. If the app offers a browser that isn't signed in to eBay, or web fetch can load the page, also open one plain eBay search (the **active** link in `quick-links.md`, never the sold one) and read the asking prices and the result count. Keep the count: it's the active half of STR.
- **Asking prices can rule an item out. They can never make it a BUY.** People ask for more than they get. If similar items are *listed* at a price that wouldn't clear the rule, it's a PASS.
- eBay showed a check or a sign-in page: stop using eBay for the first pass and go on with web search.
- **Promising** = it could clear the buy rule at a price you actually saw. Only these go to step 2.

## Step 2: sold check

eBay shows sold results only to signed-in users (since July 2026), so this uses the user's own browser. How to connect and the stop conditions are in `price-and-fees.md`.

1. One page per item: the eBay **sold** link. Read the result count and the first 60 rows: title, price, date.
2. Keep only **close matches**: same maker, model or pattern, size, condition, and **the same number of pieces**. A set of 4 is not a comp for a set of 6, or for one.
3. **Price from the typical sale (the median), not the best one.** Show it with the count and range: `SOLD: typical $25 · 6 close matches · $18–40 · 90 days`.
4. Read the whole title before dropping a row. If a title is cut off, open it or say "title cut off". Don't silently skip the best match.
5. Work out the profit at the typical price, then check the low end too.

| What you find | Verdict |
| --- | --- |
| 5+ close matches, and the typical price clears the rule | 🟢 BUY, cart it |
| Same, but the low end of the range misses the rule | 🟢 BUY, cart it, plus "thin: misses your rule under $<price>" |
| Fewer than 5 close matches in 90 days | 🟡 MAYBE at best: "only <n> sold in 90 days" |
| The typical price misses the rule | 🔴 PASS |
| Sold prices couldn't be checked | 🟡 MAYBE at best. The verdict line says **"sold prices not checked"** |

**Connected devices also need the setup gate** (`categories/connected-devices.md`). Sold prices for working units don't open it: gate closed means 🟡 at best here, and ❓ YOUR CALL or ↩️ PUT BACK at checkout, never ✅ PAY, unless the for-parts sold price clears the rule.

**Judge the way it will be sold.** If an item could go as one lot or be split up, work out both. Judge on the lower profit unless the user has chosen, and name the plan: "as one set of 6". Splitting means more boxes, more fees, and more work.

**Couldn't check? Hand over a 10-second version.** Give the tap link and the price that decides it:

> 🟡❓ **MAYBE, sold prices not checked.** [Tap: eBay sold](link). Mostly **$41 or more**: cart it. Under $41: put it back.

Accept what the user reads back ("44, 38, 52", a screenshot) as SOLD, labeled "read by you".

**Limits:** one sold page per item, one page at a time, at least 3 seconds apart, up to 12 items per message and 40 per trip. Highest expected profit first; list the rest as "sold check skipped (limit)", 🟡 at best.

## Step 3: checkout

**Triggers:** "checkout", "check out", "ready to pay", "before we pay", "heading to the register". If the user says they're leaving or in line and hasn't run it, remind them once: "Say 'checkout' first, and I'll check how fast these sell."

1. **Confirm the cart.** List every BUY and every MAYBE the user said they kept. Unsure about one: include it and mark it ❓.
2. **STR for each,** with the formula in `price-and-fees.md`: sold ÷ (sold + active), 90 days. Reuse step 2's sold count and step 1's active count when the KEYWORDS are the same; load only what's missing. No limit of 6 here: check the whole cart.
3. **Apply the slow rule.** STR under 30% doubles the minimum profit.
4. **Settle the open checks** (chips, powers on, size tag). An unanswered one goes on its line.
5. **Send one list.** Nothing else first.

```
**Checkout · 4 items · $27.50 with tax**

✅ **PAY · 2 items · $14.56**
✅ #37 · Genesee tap handle · $8.99 · typical $60 · profit ~$36 · STR 34%
✅ #1 · panettone tin · $4.49 · typical $33 · profit ~$21 · STR 41%

↩️ **PUT BACK · 1 item**
↩️ #21 · set of 6 bar glasses · $8.49 · typical $40 · profit ~$19 · STR 13%: slow, needs $30

❓ **YOUR CALL · 1 item**
❓ #44 · desk lamp · $3.49 · STR not checked · does it light up?

**If you pay for the ✅ items:** cost $14.56 · est. profit ~$57
```

Illustrative numbers. Work out the real ones.

| At checkout | Answer |
| --- | --- |
| Clears the rule, with the slow rule applied | ✅ PAY |
| Misses it | ↩️ PUT BACK, with the number that did it |
| 🟡 for few sales or no sold prices, and nothing new | ❓ YOUR CALL: say what they'd be risking in dollars |
| STR couldn't be checked | ❓ YOUR CALL: "STR not checked" |

- PAY and PUT BACK are used only at checkout. Everywhere else the words stay BUY / MAYBE / PASS.
- The user can overrule any line. Take it, note it as "your call", and move on.
- Don't use Terapeak's own sell-through % with the 30 / 50 / 60 bands. It's measured differently and reads much lower: one search showed 2.7% there and about 13% by counts. Show it only as a separate, labeled number.

## The buy card

When the user says what they bought ("got 37 and 1", "bought the PAY ones"), give one card per item, in one code block, so the listing starts from the same numbers:

```yaml
buy_cards:
  - item: "#37 Genesee Beer bowling pin tap handle"
    bought: 2026-12-24
    store: <chain, city, state>
    paid: 8.99
    cost_with_tax: 9.71
    plan: one item               # how to sell it: one item | one set of 6 | split 2 + 4
    typical_sold: 60
    sold_range: [35, 70]
    close_matches_90d: 5
    str_pct: 34
    list_at: 59.99
    min_offer: 41
    est_profit_at_list: 36
    checks: ["threaded insert seen"]
    verdict: PAY                 # PAY | your call
    checked_on: 2026-12-24
```

- `list_at` is the price you'd really start at, from the typical sale and the range. `min_offer` is the lowest price that still clears the rule. The user should see the same story at home as in the store.
- If the user's settings name a place for finds (`shared.docs.buy_log`) and you can write to it, offer to add the cards there. Otherwise say: "Paste this when you list them."
- **Whoever lists the item starts from the card.** If a fresh price check disagrees by more than about 15%, say what changed before giving a new price.

## Settings

```yaml
nerdwright_resale:
  thrifting:
    sold_check:
      mode: required          # required = no 🟢 on a tagged item without it | preferred = 3+ close SOLD comps from web search are enough
      min_close_matches: 5    # in window_days; fewer = MAYBE at best
      per_message: 12
      per_trip: 40
    str:
      lookup: checkout        # checkout | buy_only (also in the aisle) | off
```

"Check STR on 21" always works, at any step.
