# Product card rating: requirement and work log

Recorded 2026-11-19. Status: **Figma component updated in the K-Beauty Work file (components); the library still has to be published so the e-commerce pages pick it up. No code.** Tracked as `T-60` in `TRACKER.md`.

## Source

Client thread in the K-Beauty Project file `jjLjjHCNlAAusOC5rnqhNr`, comment `#2012696975` on the PDP frame `13698:299748` (page `1303:37860`), 2026-11-18 ([link](https://www.figma.com/design/jjLjjHCNlAAusOC5rnqhNr/K-Beauty---Project?node-id=13698-299748#2012696975)):

- **Client (Nelson Seh):** "can we show the review ratings on all product listing pages? Right now, review ratings are only visible on the product details page. It would be helpful for buyers to quickly scan ratings when browsing and searching for products across the site."
- **Our designer (Neethu KU):** ratings were tried on the cards before and removed as crowded; agreed to bring them back on all product listing cards.
- **Client:** try the rating below the price; what to show for new products with no ratings?
- **Our designer:** other platforms (Nykaa, Tira Beauty, Fenty Beauty) show nothing when there are no reviews; mock-ups attached (rating below price, and a card with no review).
- **Client:** leaning to below the price, since the rating is optional and that leaves fewer gaps in the product info. **Our designer:** agreed: below the price, so a missing rating doesn't change the card's structure. **Client:** "ok, let's go with that then."
- **Our designer:** no rating on the Campaign Spotlight cards (`FeaturedCampaignCard`), the structure doesn't fit; the rest of the product cards get the rating at component level. The client gave it a 👍.

## Decisions

1. Rating sits on its own row **directly below the price**: filled star, rating (`4.2`), review count in grey (`(52)`).
2. **No reviews → no rating row.** Nothing is shown in its place.
3. **Campaign Spotlight (`FeaturedCampaignCard`) gets no rating.**
4. Done **at component level** so every page using the card updates from the library.

## Work log

All in the K-Beauty Work file `BtZLL72dc5VxlwW45GLnQN`, page 💠Components `3197:24124`, section Product Card `9505:2826`, component set `3345:28749` ([link](https://www.figma.com/design/BtZLL72dc5VxlwW45GLnQN/K-Beauty---Work-file?node-id=3345-28749)).

**2026-11-19**

1. **Rating row** added to all 7 variants, under `Price`: library `star` icon (16px, filled with the PDP rating's orange colour variable), `Rating value` and `Review count` in `Body/body-sm-regular`, colours bound to `typography/color/secondary/1000` and `/700`, 4px gap.
2. **New component properties:** `Show rating` (boolean, default on; turn off for a product with no reviews), `Rating` (text, `4.2`), `Review count` (text, `(52)`).
3. **Removed** the old hidden rating row (`Frame 66`, number before the star, above the price) from the two Small variants: it was the earlier "crowded" attempt.
4. **Naming and properties cleaned up** (`workflows/figma-refine` Workflow 3), no visual change:
   - Set renamed `ProductCard` → `Product card`, with a description.
   - Variants: `size=lg|md|sm, state=…` → `Size=Large|Medium|Small, State=Default|Out of stock|With campaign`.
   - Properties renamed only (ids kept, so placed cards keep their settings): `Show badge` (Large), `Show badge row`, `Show tag`, `Show close button` (Medium and Small).
   - 95 layers renamed in Sentence case, the same in every variant: Product image, Image container, Out of stock label, Badge row, Close button, Product info, Product details, Brand name, Name and price, Product name, Price, Current price, Original price and saving, Original price, Saving, Rating, Add to bag button, Campaign media, Product overlay, Product thumbnail.
5. **Product name in Title Case:** the Product name text uses the Title Case text format, so names typed on placed cards also show in Title Case. The brand line stays uppercase.
6. **Arranged** the set as a grid: columns Large, Medium, Small; rows Default, Out of stock, With campaign; 20px padding, 40px gaps; layer order to match (Large / Default stays first, the default when dragged in). The section grew to fit with its 80px margin.
7. **Small / Out of stock button** label `Add To Cart` → `Add to Bag` (via its `Label` property), matching the other cards.

## Still to do

- **Publish the library** from the K-Beauty Work file, then accept the update in the K-Beauty Project file. Its page `1303:37860` alone has 673 Product card instances.
- After publishing, check listing grids and carousels: every card is 26px taller with the rating row, so fixed-height rows or frames could clip or overlap.
- Turn `Show rating` off on cards meant to show a product with no reviews.
