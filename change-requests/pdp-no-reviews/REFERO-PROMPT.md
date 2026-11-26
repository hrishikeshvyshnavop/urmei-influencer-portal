# Refero pattern search: PDP with no ratings or reviews yet

Written 2026-11-26 for `T-61`. Same format as `change-requests/shop-personalization/REFERO-PROMPT.md`. Paste the prompt into a Claude session with the **Refero MCP** connected; the quick queries at the end are for Refero's own search box.

---

## Prompt

You're a senior product designer collecting Refero references for an e-commerce product page. Use the Refero MCP: run `refero_search_screens` once for each query below, open the strongest results with `refero_get_screen`, and report back. Search web first, then iOS and Android.

### What we're designing

URMEI is a K-beauty e-commerce store. Each product detail page (PDP) has a **Ratings & Reviews** section with:
- an overall score (for example "4.0 ★" with "10 Ratings & 3 Reviews")
- a 5-to-1 star breakdown shown as bars
- a carousel of review cards

**The edge case:** a newly launched product has **no ratings or reviews**. We need an empty state for that section that says "No reviews yet, be the first one to review."

**Constraints:**
1. **Only shoppers who bought the product can review it**, from their order. A shopper browsing the PDP usually can't review yet, so a "Write a review" button there would mostly lead nowhere.
2. **Showing "0.0" or "0 ratings" is out.** Shoppers read it as a bad or low-quality product, not a new one.
3. The empty state must not look broken or still loading.
4. Other places that show the rating also need a "no rating yet" treatment: the rating summary under the product title (currently "★ 4.2 (52)") and the ratings on product cards.

We have two options so far:
- **A:** our shopper empty-state pattern: an icon well with a star, "No reviews yet" and "Buy this product and be the first one to review it."
- **B:** the usual layout with a dash instead of the score, "Not rated yet", empty bars, and the message beside them.

### Find screens for these patterns

Search each pattern separately, one intent per query. Find 3–5 strong screens per pattern, each from a different product.

| # | Pattern | Search for | Why we need it |
|---|---|---|---|
| A | **Reviews section with no reviews** | "no reviews yet" on a product page; empty reviews section; "be the first to review" | The core empty state |
| B | **Rating summary with no score** | product title area with no rating; "new" or "no ratings yet" in place of stars; star summary without a number | Replacing "★ 4.2 (52)" without showing 0.0 |
| C | **Reviews only from verified buyers** | "verified purchase"; "only customers who bought this can review"; review button for buyers only | How others explain our purchase-only rule |
| D | **Prompt to review after purchase** | order details with "write a review"; "rate your purchase" card; review request after delivery | Where a buyer actually leaves a review |
| E | **"New" or "just launched" product label** | new arrival badge on a PDP; "new" tag on product cards; just launched label | Making no reviews read as "new", not "bad" |
| F | **Product cards with no rating** | product grid where some cards have no stars; how card height stays even | The cards in "Similar products" and "More from brand" |

**Good sources to check first:** Sephora, Ulta, Olive Young, YesStyle, Glossier, Amazon, Etsy, Shopify stores, Nykaa, Lookfantastic, Cult Beauty, Fenty Beauty, Allbirds, Apple Store, Zalando, ASOS.

### What to return

Return each screen exactly as `refero_get_screen` returns it: Platform, Page URL, Preview URL, ReferoURL, Page Types, UX Patterns, UI Elements, Fonts, Colors, Content (Description / Layout / Functions) and Site. Don't rewrite or shorten any field.

Group the screens under `## Pattern <letter>: <name>` and end each screen with `---`. Then add your own section to each screen:

```markdown
### Relevance to URMEI
- **Use**: <what to take from this screen for our empty state, in one or two lines>
- **Avoid**: <what clashes with our rules: no 0.0, review only after purchase, must not look broken>
```

After each pattern's screens, write a **Pattern summary**: the common solution, in two sentences.

Then finish with:
- **Top 5 screens overall**, with their links.
- **Verdict on our options:** which of A (empty-state pattern) or B (dash, empty bars) the references support, and why. Do references show empty star bars on a new product, or do they hide them?
- **Conflicts:** any reference that goes against our decisions, for example a "Write a review" button that anyone can use, or "0 reviews" shown openly.
- **Copy we could borrow:** short labels for "No reviews yet", "Buy this product and be the first one to review it", "Only buyers can review", a no-rating label for the title area, and a "New" tag.

**Rules:**
- Keep Refero's fields and tag names verbatim.
- The hex colours inside Description are AI guesses. Use the `Colors` field for real values.
- Don't invent screens, links, tags or copy. If Refero leaves out a field, leave it out too.
- If a pattern has no good matches, say so and list the queries you tried.
- Save the result as `change-requests/pdp-no-reviews/refero-screenspecs.md`.

---

## Quick queries (for Refero's search box)

- no reviews yet
- be the first to review
- empty reviews section
- product page ratings summary
- verified purchase review
- write a review order
- rate your purchase
- new arrival badge product page
- product card without rating
