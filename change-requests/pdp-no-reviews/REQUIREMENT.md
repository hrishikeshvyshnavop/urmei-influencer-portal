# PDP: no reviews yet (new launch)

Task `T-61`. E-commerce portal (shopper PDP). Raised internally on 2026-11-26 as a missed edge case, not from a client message.

## Requirement

> Refer to the product's PDP page. The problem is that we missed an edge case: if a product is newly launched, there will be no reviews. We need an "Overall Ratings" section to serve as an empty state that says, "Ratings & Reviews: No reviews yet, be the first one to review." Note that this can only be done after the product is purchased.

Source PDP: K-Beauty Work file `BtZLL72dc5VxlwW45GLnQN`, Hrishi's Workspace, frame `9765:114276`.

## Decisions

- **No score is shown.** "0.0" or "0 Ratings & 0 Reviews" reads as a bad or cheap product, not a new one (2026-11-26).
- **Reviewing is for buyers only**, from their order. The PDP has no "Write a review" button; the empty-state copy says to buy first.
- **The empty state uses the shopper-side empty-state pattern** (wishlist, orders, no results on the "Final Presentation e-commerce" page): a 64px icon well (`4149:124004`, `Property 1=edgecase icon`) with a star, a `Body/body-lg-medium` title and a `Body/body-sm-regular` body, gap 10, centred, no card.
- **Copy:** heading "Ratings & Reviews", title "No reviews yet", body "Buy this product and be the first one to review it."
- The Reviews carousel (`Review List`) is hidden when there are no reviews.

## Figma

| What | Node | Notes |
| --- | --- | --- |
| `OVERALL Ratings` component set | `9769:3160` (💠Components › Review Breakdown `9507:2888`) | Was a single component `3936:34254`, now `State=Default` in the set; existing instances unchanged |
| `State=Empty (card)`: option A | `9769:3116` | Shopper empty-state pattern; the recommended option |
| `State=Empty (no score)`: option B | `9775:2844` | Dash for the score, "Not rated yet", empty bars, message to the right |
| PDP — New launch, no reviews — A (card) | `9769:106053` | Beside the source PDP; annotation on the ratings block states the purchase rule |
| PDP — New launch, no reviews — B (no score) | `9775:106657` | Below PDP A |

## Open

1. Option A or B? A is recommended (B's empty bars can read as a broken or loading page). Delete the other variant and its PDP copy once picked.
2. The product summary under the title still shows "★ 4.2 (52)" on both PDP copies. Hide it, or show "New" or "No reviews yet"?
3. Product cards already hide the rating when a product has no reviews (`Show rating` off, `T-60`).

## Log

- 2026-11-26: Empty variant added to `OVERALL Ratings`, PDP copy A built.
- 2026-11-26: Option B added; "0.0" swapped for a dash and "Not rated yet" after feedback that 0.0 reads as cheap.
- 2026-11-26: Refero research prompt written (`REFERO-PROMPT.md`).
- 2026-11-26: Option A rebuilt in the shopper empty-state pattern; body copy changed to "Buy this product and be the first one to review it."
- No code yet.
