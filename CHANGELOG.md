# Changelog

## 0.8.2 — 2026-12-30

**Save after every batch:** when the user's settings name a trip log, each batch is saved as it happens, passes included.

- Why: saving waited for "wrap up" or a chat handoff, so a long store chat reached dozens of items with nothing saved.
- New `references/trip-log.md`: results first, one record per chat, each reply kept word for word with the value believed at each step, and a plain saved / not saved line.
- With no trip log named, nothing changes.
- Eval: `trip-log-each-batch`.

## 0.8.1 — 2026-12-30

**Setup gate:** a connected device can't be a BUY until there's proof a new owner can set it up.

- Why: a smart home hub was correctly flagged "LOCK: unknown", then called BUY anyway because it was cheap and looked unused. It turned out to need an installer account.
- `connected-devices.md`: asks two questions (can an ordinary buyer set up this model, and is this unit free?), lists what opens the gate, and allows no exceptions for price or condition.
- New 🟣 **pro-only** tier: Alloy / SmartRent hubs and Alarm.com panels. Hubs, alarm panels, smart locks, and landlord or installer gear are now in scope.
- Powering on, going online, a ping, and a factory reset are named as not proof.
- A general 2-minute in-store check, listing wording for unverified devices, and a Field results table.
- Evals: `account-lock-pro-only`, `account-lock-unlisted`.
- `buy-check.md`: good sold prices don't open the gate, and checkout doesn't either.

## 0.8.0 — 2026-12-26

**Shelf to register in three steps:** quick in the aisle, certain before paying. From a field miss: a 🟢 BUY on a set of 6 glasses rested on two sold prices from web search, with sell-through "not checked". At home the typical price was lower and they barely sell.

- New `references/buy-check.md`:
  1. **First pass:** photo ID, web search, and signed-out eBay asking prices. Asking prices can rule an item out, never in.
  2. **Sold check:** promising tagged items get one eBay sold page in the user's browser, without being asked. Typical price, not the best one. Under 5 close matches in 90 days is MAYBE at best.
  3. **Checkout:** STR on the whole cart, then one ✅ PAY / ↩️ PUT BACK / ❓ YOUR CALL list.
- **No 🟢 on a tagged item without real sold prices.** Can't check? 🟡 with a tap link and the price that decides it.
- 🟢 on tagged items now reads "BUY, cart it".
- **Connection test** at the start of a trip.
- **Buy card** after paying, so the listing starts from the same numbers.
- Lots that could be split are judged on the lower profit.
- STR moves from every aisle BUY to checkout (`str.lookup: checkout`; `buy_only` brings the old behavior back). Sold and active counts are reused.
- Terapeak's own sell-through % is no longer compared with the STR bands; it's measured differently.
- New `sold_check` settings and `docs.buy_log`.
- Evals: `sold-not-checked`, `checkout-slow-seller`, `trip-start`; `str-no-browser` updated.

## 0.7.1 — 2026-12-25

**Knows the store:** works out the store and city before asking.

- New `references/store-location.md`: what the user said, then the photos (price tags and signs), then the device's location if the app offers it, then one question.
- Uses the store's city for sales tax, including when travelling.
- Never uses the current location for an earlier trip. Keeps only store, city, and state.
- Carry-over blocks include the store.
- Eval: `store-from-tag`.

## 0.7.0 — 2026-12-25

**Opportunity scan:** find the things the user didn't notice. From two days of field trials with wide shelf photos and short videos.

- New `references/opportunity-scan.md`. Decides focus vs. scan from the photo; looks at enlarged tiles twice (name everything, then hunt for hidden, sideways, boxed, and misplaced items); uses the category packs' Value drivers as the watch list.
- **The photo always comes back marked up:** green = go check, orange = pull it out, I can't see enough, red = I looked, pass.
- **One deciding check per lead**, with what each answer means, and a price ceiling when the tag can't be read.
- **Also spotted:** a focus photo gets its answer first, then up to 3 finds from the background.
- **Video:** the sharpest frame from each part of a slow pan.
- Honesty rules from field misses: shape isn't identity, tags can belong to the neighbor, never claim to see behind something.
- Tracks whether it pays: leads, checked, bought; `found_by` for trip logs.
- New `scan` settings. Shelf photos no longer use the haul board; piles, carts, and box lots still do.
- Evals: `shelf-scan`, `focus-with-background`, `scan-partial-item`; `holiday-shelf` accepts the new layout.
- Also in this release: shared settings (0.6.0) and the site-wording fixes (0.5.2) below. They were written earlier and first shipped here, together with this version.
- The generated project paste is gone from the repo; the plugin is the only copy of the rules.

## 0.6.0 — written 2026-12-03, released 2026-12-25

Shared settings across Nerdwright resale plugins.

- New `references/shared-config.md`: the `nerdwright_resale` block (schema 1) with a `shared` section that every Nerdwright resale plugin reads (store, channels, home, market, tax, reseller permit, buy rules, browser, doc paths), plus one section per plugin (`thrifting`, `listing`, `sourcing`). The same file ships in each plugin. A plugin reads `shared` plus its own section and ignores the rest.
- Lookup order, merged key by key: chat → `nerdwright_resale` block in the project instructions → legacy `thrift_scout_settings` → defaults. The plugin never reads or writes Claude's memory (directory policy §1G).
- First-use setup: when a verdict runs on defaults only, Claude answers first, then offers 4 optional questions once per conversation, then gives a paste-in project block.
- "What are my settings?" lists each effective value and where it came from.
- `settings.md`: rule keys documented in the `nerdwright_resale` layout, with the legacy key mapping. 0.5.x blocks keep working.
- STR browser choice reads `shared.browser`. Carry-over block includes the tax rate.

## 0.5.2 — written 2026-11-30, released 2026-12-25

Directory policy fix ("Instructions to bypass site defences" on 0.5.0). 

- Full-text audit of every file for wording that could read as getting around a site's checks.
- Comps: no longer "uses" results from another eBay country site when ebay.com doesn't serve them; a retrieved result is only labeled with its site. A page that doesn't load or shows a check is not reached another way.
- STR lookups load one page at a time in one tab; never parallel tabs.
- README "What this plugin runs, fetches, sends, and stores" now describes the browser sell-through lookup and its stop rule.
- Removed `instructions/thrifting-assistant-project.md` (the generated Claude Project paste, ~84 KB, a full copy of the skill) from the plugin. It's maintained outside the plugin repo now.

- STR stop conditions: on a CAPTCHA, verify, or sign-in page, stop STR for the rest of the board and report "STR: not checked".
- README and skill describe the browser lookup by what it reads, not by its effect on eBay's checks.

## 0.5.1 — 2026-12-22

From a field mistake: a Blink camera was called a BUY on the advice that a reset clears the previous owner. It doesn't; the camera stayed registered to someone else's account.

- **New add-on pack `references/categories/connected-devices.md`:** account-lock tiers by brand, each checked against the maker's own help pages on 2026-12-22, with the source named. 🔴 hard lock (Apple Activation Lock devices, AirPods/AirTag Find My, Blink, Wyze Cam Outdoor v1/v2, SimpliSafe, Tile, Samsung SmartTag, enterprise-enrolled Chromebooks, eufy, Tuya-based cameras, Arlo) · 🟡 transferable (Ring takeover with up to 15-day wait, Nest-app cameras up to 60 days, Android FRP, Samsung Reactivation Lock) · 🟢 reset clears (Google Nest speakers, displays, Chromecast, thermostat; Amazon Echo, Kindle, Fire; Sonos; Meta Quest; HomePod and Apple TV; consoles, with ban caveat; Fitbit, Garmin) · ⚪ unknown (iRobot, SmartThings appliances, company Windows laptops).
- **Rule:** every connected device names its lock tier in WATCH-OUTS (`LOCK: …`) and on the haul board (`· LOCK hard`). Hard or unknown and not proven unlocked in the store → priced at locked / for-parts comps; BUY only if that clears the buy rule. Never say a reset removes a previous owner's account unless the pack says so for the brand.
- **In-store checks:** scan the QR sticker in the brand app's Add device flow (Blink shows "already registered" at this step), read the setup screen on phones, tablets, and Chromebooks.
- Router, electronics pack, identify and core-pricing question tables, haul board, and SKILL.md working rules point to the new pack.
- **Evals:** `account-lock-camera` (Blink, must not promise a reset fixes it) and `account-lock-reset-ok` (Nest Mini, must not over-block).

## 0.5.0 — 2026-11-27

Broadens the scope from wearables to general thrift and estate goods, and makes the buy rules a setting you can tune.

- **Category packs** in `references/categories/`: wearables, silver & metals, watches & jewelry, art & prints, ceramics & glass, holiday decor, electronics/cameras/clocks, household/cookware/tools, books & ephemera, Asian art & textiles, furniture (local only). Every pack uses the same six headings (ID cues, Fakes & repros, Value drivers, Value killers, Comps, Channel & ship) so other Nerdwright plugins can reuse them. `categories/README.md` routes items to a pack; no match falls back to a general workflow at Low confidence.
- **Shared core** (`references/core-pricing.md`): comp labels now include **MELT** and **est. MELT** (weight × purity × dated spot), eBay fees by category re-checked 2026-11-27 (13.6% most; 15% jewelry, watches up to $1,000, and women's handbags; 15.3% books; $0.40/$0.30 per order), local and specialist channels, shipping classes (small / medium / large / local; framed art, glass, and ceramics never small), COGS, and the reseller-permit setting.
- **Tiered buy rules by COGS** (tagged mode): < $20 3× and $15 profit · $20–$100 2× and $25 · > $100 2× and $100. Profit = net − COGS. COGS includes sales tax unless you have a reseller permit. Slow STR doubles the minimum profit. Bins mode is unchanged: $15 minimum net.
- **User-configurable rules** (`references/settings.md`): a `thrift_scout_settings` YAML block (project instructions, carry-over, or chat) sets tiers, profit basis, bins minimum, STR bands and slow factor, tax, permit, and shipping costs. Built-in profiles `default`, `legacy-0.4.5`, and `tight-high-end`. "What if…" and "compare A vs B" re-score a board without new searches. PROFIT always names the rule used.
- **Price, then flag:** likely fakes and repros are priced as if genuine (labeled), with a risk flag (none / low / medium / high + reason) and a PASS recommendation at high risk. Still never calls anything authentic and never helps list a likely fake as genuine. New non-wearable traps (jade vs soapstone, "Tiffany", export silver marks, Lladró lookalikes, luxury watches, prints sold as originals, Murano labels).
- **Single-item card:** new CATEGORY line, MELT inside RESALE for metals, SHIP CLASS and the rule inside PROFIT, BEST CHANNEL (was BEST PLATFORM), RISK in WATCH-OUTS.
- **Haul mode:** shelf, box-lot, and estate-table photos are itemized, counted twice with both counts stated, priced per unit or per set explicitly, and tallied by item net; a lot verdict only when items sell together.
- **Identify:** a general workflow for every category (category → every photo → marks → maker → era → material → condition).
- **Quick links:** category-scoped eBay links, price-guide and hallmark search links (links only), AbeBooks for books.
- **Description** now covers non-wearables and excludes listing requests and auction links (Listing Assistant and Auction Scout).
- **Behavior changes vs 0.4.5:** tagged multiples are measured against COGS (tag + 8% tax by default), and the minimum is profit (net − COGS) rather than net payout, so items near the 3× / $15 line can move from BUY to MAYBE. Use the `legacy-0.4.5` profile to reproduce 0.4.5 verdicts.
- **Evals:** 12 new cases (silver melt, jade vs soapstone, holiday shelf, Seiko watch, framed print, untested camera, reseller permit, Levi's regression, bins housewares, list-this handoff, settings what-if, settings block). Existing graders accept COGS-based multiples; the Jordan case now also checks it was priced and flagged.
- **Project instructions** (`instructions/thrifting-assistant-project.md`) regenerated for 0.5.0.

## 0.4.5 — 2026-11-20

From the first live STR test at the bins.

- **STR for BUY items only.** Quick filtering first; MAYBE and PASS items never get an STR lookup (`STR –`). Fast STR no longer lifts a MAYBE.
- **One pair of searches per item** (sold + active, same keywords). No second, broader search; sold under 5 is shown as "thin" and doesn't change the verdict. Keeps bulk hauls fast.

## 0.4.4 — 2026-11-20

Brings the plugin in line with the Thrifting project instructions (v0.4.1–v0.4.3) and adds fixes from the first live browser test.

- **Sell-through (STR)** in `references/price-and-fees.md`: STR = sold ÷ (sold + active), last ~90 days on eBay. Bands: 60%+ fast, 50–59% healthy, 30–49% slower, < 30% slow. Slow STR drops BUY to MAYBE unless net ≥ 2× the minimum; fast STR can lift a thin-comps MAYBE. New SELL-THROUGH line on the single-item card and `STR n%` on haul-board lines.
- **Automatic STR lookup through Claude in Chrome** for BUY items (and MAYBEs STR could flip), up to 6 per board, in one tab that's closed afterward. Stops on any CAPTCHA, verify, or sign-in page and never solves them. Only eBay search and Seller Hub Research pages.
- **Browser choice:** when several browsers are connected, ask once, list the user's named preferred browser first, and keep it for the conversation. (Changed in 0.5.2: see above.)
- **Uncommon sizes:** note when 2XL+, petite, or tall makes up a bigger share of active than sold listings.
- **Formula guard:** explicitly never sold ÷ active (reads ~10 points high).
- **Buyer-paid shipping on every platform** (was seller-paid on eBay). eBay's fee now includes shipping (−0.147 × shipping); $1 packaging per item on all platforms; $10 estimate for bulky items. Worked examples updated.
- **Quick links:** eBay active link alongside eBay sold, using the same keywords.
- **Project instructions** are now generated from the plugin: `instructions/thrifting-assistant-project.md`, generated from the skill files. The plugin is the one source of truth.
- **Evals:** new `str-no-browser` case.

## 0.4.0 — 2026-11-15

From the first field test: about 90 items across a Value Village rack and a Goodwill bins haul.

- **Pricing mode.** Settles bins (by the pound) vs. tagged prices once per conversation. Bins is assumed when photos show no price tags. Bins verdicts use minimum net only: no tag-price questions, ceilings, or multiples.
- **Haul board** for batches (new `references/haul-mode.md`): one numbered line per item with 🟢 BUY / 🟡 MAYBE / 🔴 PASS, ❓ when waiting on the user, color and garment type, brand, size, resale and evidence label, net, and photo numbers (P1, P2… across the conversation). Details on request ("more on 12"). Optional tap-to-expand cards where the app supports interactive widgets.
- **Questions:** only ones that would change the verdict, collected in one "Needs from you" list. Unanswered ones carry forward under "Still open".
- **Running tally**, a new-chat nudge about every 20 items with a paste-in carry-over block, and a "wrap up" trip summary (today's items only, one deliverable, garment photos when available).
- **Search tiers:** no search for obvious passes ("no comps pulled"), one quick search for likely buys, deeper sold-comp checks for $40+, collectible, fake-risk, or close calls.
- **Comp hygiene:** prefer ebay.com, say when sold comps came via another eBay site, drop or flag outliers under ~30% of the median. A price not retrieved in the conversation is "est.", never SOLD.
- **No unsourced facts** about brands, eras, or companies in verdict notes.
- **Same-item detection** for front/back and reversible photos; ask about ambiguous price tags; restate dictation slips in one line.
- **Tag QR codes:** one decode attempt when code execution is available, then a flat, no-flash retake. Supporting evidence only.
- **Fixed verdict vocabulary** (BUY / MAYBE / PASS) everywhere, including summaries.
- **Scope** now names hats, bags, belts, swimwear, and kids' clothing. New hats and youth-sizing guidance.
- **README:** haul tips (shooting order, 12 MP, batch size, new chats), QR disclosure.
- **Evals:** three new cases (bins-mode, haul-board, reversible-one-item); verdict regexes accept the new color emoji.

## 0.3.0 — 2026-11-14

First Claude plugin release. Ported from the Thrift Scout v0.2 ChatGPT project (`nerdwright/gpt-plugin-archive/thrift-assist`).

- Packaged as a skills-only Claude plugin named Thrifting Assistant by Nerdwright (`nerdwright-thrifting-assistant`): one skill, four references.
- Fees revalidated for November 2026. eBay's final value fee now counts sales tax in the fee base (net multiplier 0.853, was 0.864); athletic shoes at $150+ use 0.914.
- Buy rule (3×, $15 net), shipping labels, and tax rate are user-overridable in conversation.
- Added rack mode (one line per item), no-web-search fallback, out-of-scope handling, privacy and memory rules, and counterfeit handling (PASS, no listing help).
- Added `evals/` with five cases.
