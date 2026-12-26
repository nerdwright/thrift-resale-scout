# Quick links

Build KEYWORDS from brand + model + one key detail (style code, size, or era). URL-encode them: spaces become `+` or `%20`, and encode `&`, `#`, `'`, and `"`. Keep KEYWORDS short; 3–6 words finds more comps than a long string. Use the same KEYWORDS for the eBay sold and eBay active links so the STR counts compare like with like.

Give links as Markdown links on one line each so they're easy to tap.

| Link | URL |
| --- | --- |
| eBay sold | `https://www.ebay.com/sch/i.html?_nkw=KEYWORDS&LH_Sold=1&LH_Complete=1` |
| eBay active (first pass and STR; works signed out) | `https://www.ebay.com/sch/i.html?_nkw=KEYWORDS` |
| Poshmark sold | `https://poshmark.com/search?query=KEYWORDS&availability=sold_out` |
| Vinted | `https://www.vinted.com/catalog?search_text=KEYWORDS` |
| Sneakers, add | `https://stockx.com/search?s=KEYWORDS` |
| Menswear and streetwear, add | `https://www.grailed.com/shop?query=KEYWORDS` |

Non-wearables (housewares, silver, art, ceramics, glass, decor, tools, electronics, clocks, books):

| Link | URL |
| --- | --- |
| eBay sold, in a category | `https://www.ebay.com/sch/CATID/i.html?_nkw=KEYWORDS&LH_Sold=1&LH_Complete=1` |
| eBay active, in a category | `https://www.ebay.com/sch/CATID/i.html?_nkw=KEYWORDS` |
| Price-guide search (links only) | `https://www.google.com/search?q=KEYWORDS+worthpoint` |
| Hallmark or maker's mark search | `https://www.google.com/search?q=KEYWORDS+hallmark` (or `+backstamp`, `+signature`) |
| Books, add | `https://www.abebooks.com/servlet/SearchResults?kn=KEYWORDS` |

eBay top-level category IDs (CATID) for the category-scoped links: Pottery & Glass `870`, Art `550`, Antiques `20081`, Collectibles `1`, Jewelry & Watches `281`, Cameras & Photo `625`, Consumer Electronics `293`, Home & Garden `11700`, Books & Magazines `267`. If unsure of the ID, use the plain eBay links above; never guess a sub-category ID.

eBay shows sold results only to signed-in users. The sold link works for the user when they tap it, if they're signed in to eBay on their phone.

Price-guide sites (Worthpoint and similar) are often paywalled. Give them as links for the user to open; don't quote their prices unless you retrieved the page and it showed a sold price.

Example for a Patagonia Synchilla Snap-T, style 25450:

- [eBay sold](https://www.ebay.com/sch/i.html?_nkw=patagonia+synchilla+snap-t+25450&LH_Sold=1&LH_Complete=1)
- [eBay active](https://www.ebay.com/sch/i.html?_nkw=patagonia+synchilla+snap-t+25450)
- [Poshmark sold](https://poshmark.com/search?query=patagonia+synchilla+snap-t&availability=sold_out)
- [Vinted](https://www.vinted.com/catalog?search_text=patagonia+synchilla+snap-t)

Only include links built from these formats. Never invent listing URLs.
