# Shop Experience: Favorites → Collections

Task `T-63`. Status: copy page 01–10 converted; Latest page 01–04 only. Awaiting approval and the two open questions. Not committed. No code.

## Request (verbatim, from the user in chat, 2026-12-01)

> In Figma, refer to the Shop Experience section, specifically the "Favorites" tab. We have since updated this functionality to "Collections," as shown in this section. The final goal is to update the Influencer Shop Experience with the collection screens.
>
> Regarding "[NEW] Collections | 07.10.26," work only on the main work file. Use the reference file only as a guide for the workflow, and complete the sections one by one.
>
> Do not work based on assumptions; if anything is unclear, please ask questions. Complete the tasks following the one-by-one flow.

Follow-up: "create a page in figma for this", with a link to the Work File page `803:95165`.

## Decisions (user, in chat, 2026-12-01)

| # | Question | Answer |
| --- | --- | --- |
| 1 | Which file to build in | The **Work File** `FdmVPJo1j4t8s9gej1H7Yb`. The main file's `[NEW] Collections | 07.10.26` `1862:81644` is the guide only. |
| 2 | How Favorites become Collections | **Replace in place:** rebuild the Favorites flows (04, 05, 06) as their Collections versions in the same slots, and update every other Favorites screen. |
| 3 | Devices | Desktop only. Mobile is a later step. |
| 4 | Pace | One sub-section at a time: build, screenshot, wait for approval. |
| 5 | Page | Use the empty page `803:95165` (was `Influencer Portal v2 - Old`), renamed `Shop Experience — Collections | 01.12.26`. |
| 6 | Starting point | Copy the whole `[Influencer] Shop Experience` section from `Influencer Portal v2 - Latest` and replace Favorites in the copy. The original stays untouched. |

## Figma

- **Source (untouched):** `[Influencer] Shop Experience` `1619:56869` on `Influencer Portal v2 - Latest` `1583:87307`.
- **Working copy:** `[Influencer] Shop Experience — Collections | 01.12.26` `4006:17748` on page `803:95165`.
- **Guide:** main file `cehltPtMoGWEtKbF7k3MQQ`, `[NEW] Collections | 07.10.26` `1862:81644` (21 flows; listed in `docs/figma-files.md`). Its rules and decisions are in `change-requests/collections/` (`T-31`).

### Where Favorites appear in the copy (sub-section id › frames with "favorite" text)

| Sub-section | Id | Favorites screens |
| --- | --- | --- |
| 01 Add Product | `4006:17749` | 01 empty-state, 10 product-added, 05b variant-selected, 06 / 06b confirm-add dialogs, 07 confirm-add-as-favorite |
| 02 Search Filter and sort | `4006:19261` | none |
| 03 Publish Shop | `4006:19876` | 01, 02, 03, 07, 08, 09, 10 (My Shop tab and dialog copy) |
| 04 Add Favorite Product | `4006:20390` | the whole flow (11 frames) |
| 05 Remove Favorite Product | `4006:21144` | the whole flow (6 frames) |
| 06 Reorder Favorite | `4006:21430` | the whole flow (5 frames) |
| 07 Copy Affiliate Link | `4006:21564` | 01–04 |
| 08 Remove Product from Shop | `4006:21911` | 00–04 |
| 09 Shop Preview | `4006:22325` | 01, 02, 02b |
| 10 Stats Breakdown | `4006:22572` | 01 favorites-tab, Detailed product stats |

## Scope (answered 2026-12-01)

- **Q7, scope:** all 21 guide flows, renumbered. 04–06 are replaced by the guide's creator flows in journey order (Create, Edit, Delete, Empty, Add to Collection, Name Errors, …). The old 07–10 are renumbered after them. Shopper flows 16–17 go next to 09 Shop Preview.
- **Q8, order:** top down from 01 Add Product (its add-as-favorite step becomes Add to Collection), then 03, the Collections flows, then the rest.

- **Q9, spelling:** the default collection is **Favourites** (British, as in the guide).

- **Q10, flow 01 product page after adding:** show the collections line under the buttons ("In 1 collection · Shoppers can find it in each one", chip "Favourites ×"), as in guide 07.1. The button "Remove From Favorite" becomes "Add To Collection", and the ★ badge goes.
- **Q11, flow 01 extra screen:** add the returning-creator dialog (guide 19.6: Favourites 4, My morning routine 6 ticked, Copy my wedding look 5) as an edge case under 06.

- **Q12, flow 03 publish dialog copy:** "Once published, your products and collections will be live and visible to your customers."
- **Q13, flow 03 card menu:** "Remove from Favorites" → "Add to collection" (as in guide 05.1).

- **Q14, numbering (approved):** 01–03 kept · 04 Create Collection (g01, was Add Favorite) · 05 Edit Collection (g02) · 06 Delete Collection (g03) · 07 Empty Collections (g04) · 08 Add to Collection (g05) · 09 Collection Name Errors (g06) · 10 Creator Product Page (g07) · 11 Remove from Product Page (g18) · 12 Add from Search Results (g20) · 13 Open Collection & Remove a Product (g08, was Remove Favorite) · 14 Browse & Add to Collection (g09) · 15 Browse & Add to Existing Collection (g21) · 16 Edit from Collection Page (g10) · 17 Delete from Collection Page (g11) · 18 Reorder Collections (g12, was Reorder Favorite) · 19 Copy Collection Link (g13) · 20 Unpublished Shop (g14) · 21 Copy Affiliate Link (old 07) · 22 Remove Product from Shop (old 08) · 23 Shop Preview (old 09 + g15) · 24 Collections on the Storefront (g16) · 25 Collection No Longer Available (g17) · 26 Stats Breakdown (old 10). Guide 19 Add from Product Page is covered by 01. gNN = the guide's flow number.
- **Q15, old Favorites frames:** hidden and renamed "(replaced)" in the copy, kept next to the new frames.

- **Q16, flow 04 new board position:** a new collection shows first, as #1; the others move down (matches `T-31` Q7; the guide's 01.3 drew it last with a #1 label).
- **Q17, empty collection wording:** follow the guide: "0 products · Won't appear on your storefront", cover "No products yet / Add picks from the All Picks tab". This replaces the `T-31` Q7 wording "Not on storefront yet" for these designs (user pointed to the guide, 2026-12-01).

- **Q18, where to build (changed 2026-12-01):** from now on, only on the Latest page's `[Influencer] Shop Experience` `1619:56869`; 01–04 applied there too; the copy page `803:95165` stays as a record. _Original answer (Decision 5/6): build on the copy page and leave the original untouched._

- **Q19, 04 contents (changed 2026-12-01):** 04 is **Add Product to Collection** (guide g05), with Create Collection kept in the same sub-section as a second row. The separate 08 Add to Collection drops out of the Q14 list. _Original (Q14): 04 Create Collection, 08 Add to Collection._

## Open questions

- **Which page is the source of truth?** The copy page now has 04–10 converted; the Latest page has 01–04 (04 with an extra Create Collection row). Mirror one way or the other?
- **g18 confirm + Undo:** keep the guide's confirm dialog, or drop it and rely on the Undo toast (workflow rule)?

## Update log

| Date | Change | Source |
| --- | --- | --- |
| 2026-12-03 | Work goes on in the **client file** (main design `cehltPtMoGWEtKbF7k3MQQ`, Collections copy `4796:102773` on page `236:15116`) for now, not the Work File. The locked page `794:24650` stays untouched | User, in chat ("for now you can work on the client file") |
| 2026-12-01 | 05–10 converted on the copy page in one batch (user: "convert every other pages 05-10"). This works against Q18 (Latest only): the user is working on the copy page again, so where to build next is open | User, in chat |
| 2026-12-01 | Copy page 04 `4006:20390` replaced with the Add Product to Collection flow (Create Collection hidden there) | User, in chat |
| 2026-12-01 | Q19: 04 is Add Product to Collection + Create Collection; built on the Latest page | User, in chat |
| 2026-12-01 | Q18: build on the Latest page only from now; 01–03 changes and layer names applied there | User, in chat |
| 2026-12-01 | User asked for 04 on the Latest page as well ("04 - Add Favorite Product do this" → "Do it on the Latest page"). `1603:39841` is now 04 Create Collection there; 01–03 there are not updated yet | User, in chat |
| 2026-12-01 | Q16, Q17 answered; flow 04 Create Collection built; `My Shop Collection Board` component | User, in chat |
| 2026-12-01 | Q14 numbering approved; Q15 hide old Favorites frames | User, in chat |
| 2026-12-01 | Q12, Q13 answered; flow 03 Publish Shop built; layer names cleaned in 01–03 | User, in chat |
| 2026-12-01 | Q9 Favourites spelling; Q10 collections line on the product page; Q11 returning-creator dialog. Flow 01 built (`FLOWS.md`) | User, in chat |
| 2026-12-01 | Q7 all 21 flows, renumbered; Q8 top down from 01 | User, in chat |
| 2026-12-01 | Intake. Decisions 1–6. Page `803:95165` renamed and section `1619:56869` copied as `4006:17748`. Favorites screens listed. | User, in chat |
