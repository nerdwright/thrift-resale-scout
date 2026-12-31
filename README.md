# Thrifting Assistant by Nerdwright

![Thrifting Assistant icon](.claude-plugin/icon.png)

Thrifting Assistant helps you discover the hidden gems.

You're at the bins, a thrift shelf, or an estate-sale table with a cart filling up, and you need fast answers: what is this, and is it worth flipping? Thrifting Assistant gives Claude a reseller's playbook for clothing, shoes, and bags, plus housewares, silver, art, ceramics, glass, holiday decor, tools, electronics, clocks, and books. Send photos of the item and its tags or marks, one item, a batch, or a whole shelf, and get answers sized for a phone.

**One item** gets a card:

- **Verdict:** 🟢 BUY, 🟡 MAYBE, or 🔴 PASS, with the reason
- **What it is:** brand or maker, model or pattern, mark, era, size, material, and its **category**
- **Resale range** from live searches, labeled SOLD, ASKING, MELT (for metals), or est.
- **Net profit** on eBay, Poshmark, Vinted, or local, with a shipping class and the buy rule used
- Fake and repro risk flag, value-killing flaws, collector value, and search links
- **Account-lock check** for smart devices (phones, cameras, earbuds, trackers, speakers, home hubs, alarm panels): whether an ordinary buyer can set it up and whether a previous owner's account can be cleared, with a quick in-store test. No proof, no BUY

**A whole shelf, wall, or glass case** gets an opportunity scan. Send one wide photo or a short, slow video. Claude reads the whole frame, looks twice, and sends your photo back with numbered boxes: 🟩 go check it, 🟧 pull it out, I can't see enough, 🟥 I looked, pass. Each lead comes with where it is and the one check that decides it:

```
🟡❓ #34 · SodaStream Art, black, $7.99 · top shelf, far left, behind the oil bottles
- Cylinder in the back? Yes: BUY. No: PASS.
🟡❓ #36 · cast iron meat grinder, in box · top shelf, far right
- BUY at $20 or less, if complete.
```

Ask about one item and Claude answers that first, then mentions anything worth a look behind it.

**A batch** gets a numbered haul board:

```
🟢 #12 · olive ¼-zip · Patagonia · L · $40–55 SOLD · net ~$32 · P21–22
🟡❓ #13 · black flare jeans · Ed Hardy · ? · $38–50 ASKING · P23–24
🔴 #15 · grey graphic tee · no-name · PASS, no comps pulled · P27

Needs from you
- #13 size tag
Tally: 9 BUY · 3 MAYBE · est. resale $410 · est. net $290
```

Reply "more on 12" for details, "13 is a 30" to answer, or "wrap up" for a trip summary.

Built by [Nerdwright](https://nerdwright.com) for US resellers. Product page: [nerdwright.com/products/thrifting-assistant](https://nerdwright.com/products/thrifting-assistant/). Version 0.8.2.

## From shelf to register

| Step | What Claude checks | Answer |
| --- | --- | --- |
| **1. First pass**, every item | What it is, web search, asking prices | 🔴 PASS, or worth a closer look |
| **2. Sold check**, promising items | Real eBay sold prices and how many sold | 🟢 BUY, cart it · 🟡 MAYBE · 🔴 PASS |
| **3. "Checkout"**, before you pay | How fast the items in your cart sell | ✅ PAY · ↩️ PUT BACK · ❓ YOUR CALL |

- Say **"starting a trip"** in the parking lot. Claude tests that it can reach sold prices.
- eBay shows sold prices only to signed-in users, so step 2 uses your own browser through Claude in Chrome. Without it, a tagged item is 🟡 at best, and you get a link to tap and the price that decides it.
- Say **"checkout"** before you pay.
- Tell Claude what you bought and you get a buy card with the cost, price, and plan to use when you list it.

## Try it

- "At the bins. Patagonia Synchilla snap-T, men's M, good shape. Grab it?"
- "Patagonia Synchilla snap-T, men's M, style 25450, $6.99 at Goodwill. Buy?"
- Upload 10 photos (each garment, then its label) and say "bins haul".
- "My rule is 4× and $20 net. Vintage Levi's trucker jacket, big E tag, size 40, $18."
- "Goodwill, $6: sterling serving spoon stamped Gorham. Buy?"
- One wide photo of any shelf: "anything here?"
- A 5–10 second video, panning slowly along a shelf

## Bins or tagged prices

- **Bins (by the pound):** BUY means at least $15 net and Medium or High confidence. No price math per item. Claude assumes bins when your photos show no price tags, or when you say "bins".
- **Tagged:** the rule depends on what the item costs you all-in (COGS = tag price + sales tax):

  | COGS | Needs |
  | --- | --- |
  | under $20 | 3× and $15 profit |
  | $20–$100 | 2× and $25 profit |
  | over $100 | 2× and $100 profit |

- Slow sellers (sell-through under 30%) need double the profit.
- Have a reseller permit? Say so, and tax drops out of COGS.

## Your settings (shared across Nerdwright resale plugins)

Thrifting Assistant, Listing Assistant, and Sourcing Scout share one settings block, `nerdwright_resale`. Each plugin reads the `shared` part plus its own section, so you set your tax rate or buy rules once.

Claude looks for your settings in this order:
1. What you say in chat ("my rule is 4× and $20 net", "use legacy-0.4.5 rules").
2. A `nerdwright_resale` block in your Claude Project instructions (or pasted at the start of a chat).
3. Built-in defaults.

The first time it runs on defaults, Claude offers four quick setup questions and then gives you a ready block to paste into your project instructions. The plugin doesn't use Claude's memory: your settings live only where you put them.

```yaml
nerdwright_resale:
  schema: 1
  shared:
    costs:
      sales_tax_rate: 0.08
      reseller_permit: none
    buy_rules:
      profile: my-test
      tiers:
        - { cogs_below: 20,   multiple: 3,    min_profit: 15 }
        - { cogs_below: 100,  multiple: 2,    min_profit: 25 }
        - { cogs_below: null, multiple: 1.75, min_profit: 100 }
  thrifting:
    pricing_mode: ask
    str:
      bands: { fast: 60, healthy: 50, slower: 30 }
```

Ask "what if my rule were 2.5× and $12?" or "compare default vs legacy-0.4.5", and Claude re-scores the board without new searches. It lists only the items whose verdict changes. Every PROFIT line names the rule it used. Ask "what are my settings?" to see each value and where it came from. A 0.5.x `thrift_scout_settings` block still works. The full schema is in `skills/thrifting-assistant/references/shared-config.md`, and what the rule keys mean is in `references/settings.md`.

## Fakes and reproductions

Claude prices a suspect item as if genuine (labeled "if genuine"), and as the likely alternative when clear (soapstone instead of jade, plate instead of sterling), then adds a risk flag (none / low / medium / high + why). High risk comes with a PASS recommendation. You decide. It never calls an item authentic and won't help list a likely fake as genuine.

## Sell-through (STR)

At checkout, Claude checks how fast each item in your cart sells: eBay sold in the last ~90 days ÷ (sold + active). Say "check STR on 12" to do it sooner. 60%+ is fast, 50–59% healthy, 30–49% slower, under 30% slow. Slow sellers go to PUT BACK unless profit clears double your minimum.

Sold prices and STR use Claude in Chrome with your own browser. It only opens eBay search pages and never clicks buy, bid, offer, or account controls. If eBay shows a check or sign-in page, Claude stops and doesn't try to get past it. Without a connected browser, or after such a page, the card says "STR: not checked" and the verdict still goes out.

Shipping math assumes the buyer pays shipping on every platform, plus $1 packaging per item. Say "I offer free shipping" to change it.

Fee math uses US fees as of November 2026: eBay 13.6% final value fee for most categories (15% jewelry, watches up to $1,000, and women's handbags; 15.3% books; 8% and no per-order fee for athletic shoes at $150+) on the total including shipping and sales tax, plus a $0.30–$0.40 per-order fee; Poshmark 20% ($2.95 flat under $15); Vinted no seller fee; local sales no fee. Shipping uses classes: small $8, medium $15, large $30 (plus $1 / $3 / $6 packaging), or local only for furniture and very fragile items. Fees change; every figure is labeled as an estimate. This is a buying aid, not financial advice.

## Tips for scanning shelves

- Let one shelf section fill the frame, square on. Overlap the next photo a little.
- Video: 5–10 seconds per section, one slow pass, pause at each shelf, 1080p.
- Glass case: lens close to the glass, slight angle, no flash.
- Reply in shorthand: "34 no cylinder", "36 is 27", "couldn't find 37".

## Tips for a big haul

- **Shoot the garment, then its label, in that order.** Flip the label out into the garment shot when you can; one photo per item is faster and cheaper.
- **12 MP is plenty.** Claude shrinks large photos anyway. On iPhone, turn off 48 MP and ProRAW in Settings > Camera > Formats.
- **Send batches of 10–20 photos.** The Claude app takes up to 20 per message.
- **Start a new chat about every 20 items.** Long chats slow down and use more of your plan, because every reply re-reads every photo. Claude gives you a short carry-over block to paste so numbering and open questions continue.
- **Watch the ❓.** Those items are waiting on one answer from you. Unanswered questions stay listed under "Still open".

## What this plugin runs, fetches, sends, and stores

- **Runs:** nothing of its own. The plugin is instructions only: one skill, eleven reference files, and twelve category packs. No hooks, script files, MCP servers, or connectors. If code execution is turned on in your Claude account, Claude may use it in its own workspace to enlarge parts of a shelf photo, pull frames from a video, draw the boxes, or read a QR code on a garment tag. `opportunity-scan.md` includes a short Python example for this.
- **Fetches:** Claude uses its own built-in web search and web fetch, when they're turned on in your account, to read public marketplace and price pages.
- **Browser (sold prices and sell-through):** if you've connected Claude in Chrome, Claude opens one tab in your browser and reads ebay.com search results and counts (and Seller Hub Research, if your account has it), one page at a time: one test search per trip, up to 12 promising items per message and 40 per trip, and whatever is missing for the cart at checkout. Then it closes the tab. For asking prices it may also use a signed-out browser, if your app offers one. It stops at any CAPTCHA, verification, or sign-in page; it never solves a check, signs in, tries another browser or tab, or clicks buy, bid, offer, watch, message, or account controls. It may wait and retry one search once after a slow or rate-limited page. Without a connected browser, nothing is opened and the card says "STR: not checked".
- **Sends:** item details only (brand, model, style code, size, material) go into those searches and into the search links. Photos stay in your conversation and are never sent to another service by the plugin. Nerdwright receives nothing.
- **Stores:** nothing. It doesn't read or write Claude's memory; your settings live in the block you paste into your project instructions. Conversation retention follows your Claude account settings.
- **Links:** search links open public pages on ebay.com, poshmark.com, vinted.com, stockx.com, grailed.com, abebooks.com, and google.com (price-guide and hallmark searches). Thrifting Assistant isn't affiliated with or endorsed by any of them.

## Limits

- It can't see behind or inside things. Partly hidden items are flagged for you to pull out, and shape alone never counts as an ID.
- Marked-up photos and video need code execution turned on. Without it you get written locations, and Claude asks for photos instead of video.
- It can't authenticate items from photos. It tells you which checks passed or failed, flags the risk, and recommends passing on likely fakes. A tag QR code that leads to the brand's site is supporting evidence only.
- Marketplace pages sometimes block automated reading. When that happens, Claude says so and labels the price "est." instead of guessing.
- Without web search, Claude can't check live prices; verdicts become MAYBE with links.
- Obvious passes get no price search, to keep big hauls fast. They're labeled "no comps pulled".
- Built for US resellers. Items outside the category packs get a low-confidence best effort, flagged. Online auction bidding and creating listings are out of scope (see Nerdwright's Auction Scout and Listing Assistant).
- Melt values need a spot price retrieved in the conversation and the item's weight; without weight, melt is an estimate.

## Install

- **Claude directory:** search for Thrifting Assistant once it's listed.
- **Claude Code:** install it from the directory listing. See the [Claude Code plugin docs](https://code.claude.com/docs/en/plugins) for other install options.
- **claude.ai upload:** Customize > Plugins > Add > Upload plugin, with a ZIP of this repository.

## Evals

`evals/` holds the test cases. They need web search and web fetch allowed. See the [Claude Code plugin docs](https://code.claude.com/docs/en/plugins) for how to run plugin evals.

## Support

support@nerdwright.com · [Issues](https://github.com/nerdwright/thrift-resale-scout/issues)

## License

MIT. See [LICENSE](LICENSE).
