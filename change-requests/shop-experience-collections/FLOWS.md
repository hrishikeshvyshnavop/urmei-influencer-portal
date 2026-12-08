# Shop Experience: Favorites → Collections, Figma flows

Task `T-63`. Requirement and decisions: `REQUIREMENT.md`.

> **Working location changed 2026-12-01 (user):** from flow 05 on, everything is built **only on the Latest page**, in `[Influencer] Shop Experience` `1619:56869` on `Influencer Portal v2 - Latest` `1583:87307`. 01–04 were applied there as well. The copy page below stays as a record and gets no more updates.

Originally: Work File `FdmVPJo1j4t8s9gej1H7Yb`, page `Shop Experience — Collections | 01.12.26` `803:95165`, section `[Influencer] Shop Experience — Collections | 01.12.26` `4006:17748` (a copy of `1619:56869`; the original is untouched).

Links: `https://www.figma.com/design/FdmVPJo1j4t8s9gej1H7Yb/?node-id=<id with - for :>`.

Last updated: 2026-12-01.

## Components made for this request (Components — Dev Handoff `2613:16624`)

| Section | Component | Id | Notes |
| --- | --- | --- | --- |
| 18 Collection Pick Row | `Collection Pick Row` set | `4009:12777` | `State=Default` `4009:12753`, `State=Selected` `4009:12765`. Library `Checkbox with label` (exposed, set its Label to the collection name) + `Count` text property. Padding, gap, radius, stroke and text colours bound to library tokens. |
| 20 My Shop Collection Board | `My Shop Collection Board` set | `4018:13918` | `State` Filled / Empty × `Order` First / Middle / Last / Only (which ‹ › arrow is disabled). Properties: `Name`, `Description`, `Count`, `Position` ("#n on storefront"), `Show description`. Filled: three image rectangles `Image 1–3` (override fills per instance). Empty: dashed cover, "No products yet / Add picks from the All Picks tab", count "0 products · Won't appear on your storefront". Menu ⋮ and arrows are library `Button` Outlined icon sm. |
| 19 Collection Chip | `Collection Chip` | `4009:12778` | `Name` text property, `Show remove` boolean (library `_Tag x close`, lg). Pill radius `border/radius/infinite`, fill `surface/secondary/300`. |

Pointer Container `2798:110893`: its click point (ripple centre) is at **(26, 30)**, not (21, 9) as for the old `2775:169244`.

## Flow status

| # | Sub-section | Id | Status |
| --- | --- | --- | --- |
| 01 | Add Product | `4006:17749` | 🟡 Awaiting approval |
| 02 | Search Filter and sort | `4006:19261` | 🟡 No Favourites or Collections content, so no design change. Layer names cleaned up 2026-12-01 (389 renamed). Guide flow 20 Add from Search Results comes in with the Collections flows at 04 |
| 03 | Publish Shop | `4006:19876` | 🟡 Awaiting approval |
| 04 | Create Collection (g01, was Add Favorite) | `4006:20390` | 🟡 Awaiting approval |
| 05–20 | The other Collections flows (numbering in `REQUIREMENT.md` Q14) | | ⬜ Planned |
| 07–10 | Copy Link, Remove Product, Shop Preview, Stats | | ⬜ Planned (renumbered after the Collections flows) |

## 01 Add Product (2026-12-01)

Guide: `19 Add from Product Page` `1913:35813` and `07.1` `1862:85590` in the main file.

| Frame | Id | Change |
| --- | --- | --- |
| 01 my-shop / empty-state | `4006:17756` | Tab "Favorites" → "Collections" |
| 05b product-detail (after adding) | `4006:18580` | "★ Favorite" image button removed; "Remove From Favorite" → "Add To Collection"; new "In collections" block under the affiliate link: "In 1 collection · Shoppers can find it in each one" + `Collection Chip` Favourites (`4009:13255`) |
| 06 confirm-add-dialog | `4006:18728` | Toggle "Add this to your Favourite Picks" → "Choose collections (optional)" block (`4009:12788`): Favourites unticked, 0 products, "+ New Collection". Cursor on the checkbox (`4009:12844`). Dialog re-centred. |
| 06b confirm-add-dialog-alt | `4006:18897` | Same block (`4009:12808`); the variant dropdown and its cursor kept |
| **06c confirm-add-dialog-returning-creator** (new) | `4009:12862` | Under 06. Favourites 4 (unticked), My morning routine 6 (ticked), Copy my wedding look 5; cursor on Confirm |
| 07 confirm-add-to-collection (was confirm-add-as-favorite) | `4006:19079` | Favourites ticked (`4009:12826`); cursor on Confirm (`4009:12853`) |
| 10 my-shop / product-added | `4006:17809` | Tab "Favorites (1)" → "Collections (1)"; "★ Favourite" badge removed from the card |

**Layer names (2026-12-01, user asked "fix layer names"):** 1,089 layers inside 01 renamed to Sentence case. Generic names were replaced by role (`Frame 2007737649` → `Dialog content`, `Rectangle 76` → `Backdrop`, `Frame 2007737708` → `Page body`, product card parts, breadcrumb, no-results state…). Misnamed text layers fixed (`Product Title` holding "LANEIGE" → `Brand`, `Original Price` holding the size → `Variant`), and so were typos (`Featured product lisiting`, `incredient`). Screen frame names and text layers named after their own copy are unchanged. No generic names are left, and nothing visual changed (names only).

Sub-section 01 grew by 56px for 06c; the sub-sections below moved down by the same amount (gaps unchanged at 400).

## 03 Publish Shop (2026-12-01)

| Frame | Id | Change |
| --- | --- | --- |
| 01 my-shop / default, 03 success-toast, 02 confirm-dialog, 07 publish-failed-dialog, 10 unpublished-state | `4006:19883`, `4006:19959`, `4006:20027`, `4006:20123`, `4006:20310` | Tab "Favorites (1)" → "Collections (1)"; "★ Favorites" badge removed from the card |
| 08 publish-changes-failed-dialog, 09 failed-toast | `4006:20211`, `4006:20269` | Tab "Favorites (0)" → "Collections (0)" |
| 02, 07, 08 dialogs | `I4006:20095;5057:81892`, `4006:20202`, `4006:20258` | "your products and Favorite products will be live…" → "your products and collections will be live and visible to your customers." |
| 10 unpublished-state | `I4006:20388;6217:92931` | Card ⋮ menu "Remove from Favorites" → "Add to collection" (View product details · Add to collection · Remove from shop, as in guide 05.1) |

**Layer names:** 243 layers in 03 renamed the same way as 01 and 02. Among them, the detached store card's `Frame` layers became `Card content`, `Profile`, `Avatar`, `Profile details`, `Name row`, `Shop URL row`/`field`/`text`, `Shop actions` and `Action buttons`, and the bank-details alert became `Alert title`, `Alert icon` and `Alert text`. No generic names are left.

## 04 Create Collection (2026-12-01)

Guide: g01 `1862:87949`. The sub-section `4006:20390` was renamed from `04 - Add Favorite Product`. Its 11 old Favorites frames are hidden, renamed `(replaced) …`, and moved 2100px down under the new row. The sub-section grew by 2100, and the sub-sections below moved down to match.

| Frame | Id | What it shows |
| --- | --- | --- |
| 00 — create-collection / cover | `4019:11812` | "CREATE COLLECTION"; footer "Collections tab → New Collection → Create. The new collection shows first, as #1." |
| 01 — create-collection / my-shop / collections-tab | `4019:11818` | Published My Shop (cloned from 10 Stats' favorites-tab), tabs All Picks (12) · Collections (3), "Collections (3)", "Group your picks into boards. Use the arrows to set the order shoppers see", "+ New Collection" (cursor on it), boards Favourites #1 (4), My morning routine #2 (6), Copy my wedding look #3 (5) |
| 02 — create-collection / my-shop / new-collection-dialog | `4019:12283` | 1440×900. "New collection" dialog (525 wide, cloned from 03's dialog): library Inputbox S Filled "Collection name *" = Night-time reset, 16/40; "Description (optional)" = Wind-down skincare for tired skin, 33/100; Cancel · Create Collection (cursor) |
| 03 — create-collection / my-shop / collection-created-toast | `4019:24265` | Toast "Night-time reset created"; Collections (4); the new empty board first as #1 (‹ disabled), then Favourites #2, My morning routine #3, Copy my wedding look #4 (› disabled). Info annotation on the new board. |

Layer names in the four new frames are cleaned up (60 renamed, none generic).

### 04 on the Latest page too (2026-12-01)

The user asked for the original `04 - Add Favorite Product` `1603:39841` on `Influencer Portal v2 - Latest` `1583:87307` to be done as well. It is now `04 - Create Collection`, with clones of the four frames above: cover `4022:40243`, collections-tab `4022:40249`, new-collection-dialog `4022:40296`, collection-created-toast `4022:40354`. Its 11 old Favorites frames are hidden as `(replaced) …` and moved 2100px down. The section grew by 2100, and the sub-sections below it in `[Influencer] Shop Experience` `1619:56869` moved down to match. 01–03 on the Latest page were updated right after (see below).

### 01–03 on the Latest page (2026-12-01)

The same changes were applied directly to the Latest page's own frames, so their node ids and prototype links stay the same:
- **01 Add Product `1584:97722`:** the collections block in dialogs 06 `1584:98698`, 06b `1584:98867` and 07 `1584:99049` (renamed confirm-add-to-collection). New 06c `4023:39847`. Product page 05b `1584:98550` gets Add To Collection and the Favourites chip. The 01/10 tabs read Collections, and the ★ badge is removed. Cursors are `4023:40393`/`40402`/`40411`. The sub-section grew by 56, and the ones below moved down.
- **03 Publish Shop `1602:37415`:** 7 tabs → Collections, 3 dialog texts → "products and collections", 1 menu item → "Add to collection", 5 ★ badges removed.
- **Layer names:** 01 (1,089), 02 `1594:34797` (389) and 03 (243) cleaned up the same way as on the copy. No generic names are left.

## 04 Add Product to Collection (Latest page, 2026-12-01)

The user asked for "04 - Add Product to collection". The Latest sub-section `1603:39841` is now `04 - Add Product to Collection` and holds two rows: **Add Product to Collection** (guide g05 `1862:86015`) on top, and **Create Collection** (the four frames above) as row 2 at y 4714. The hidden `(replaced)` Favorites frames sit below both, at y ≈ 6857. The sub-section grew to 9179, and the ones below moved down by 4209.

| Frame | Id | What it shows |
| --- | --- | --- |
| 00 — add-to-collection / cover | `4024:40072` | "ADD PRODUCT TO COLLECTION"; "All Picks → ⋮ → Add to collection → pick or create a collection → Save." |
| 01 — add-to-collection / my-shop / card-menu | `4024:40078` | Converted from the old `03 — add-favorite / context-menu-open`: menu View product details · Copy affiliate link · **Add to collection** (hover, cursor) · Remove from shop; tab Collections (1) |
| 02 — … / dialog-first-time | `4024:40362` | "Add to collection" dialog: product summary, "Choose collections", Favourites (0 products), + New Collection (cursor), Cancel · Save |
| 02b — … / returning-creator | `4025:41783` | Favourites 4 ✓, My morning routine 6 ✓, Copy my wedding look 5; cursor on the Favourites checkbox |
| 02c — … / many-collections | `4025:42134` | "Choose collections (12)", Search collections field (library Search), a list of 12 that scrolls (240 high, clipped); Favourites and My morning routine ticked |
| 02d — … / no-collections | `4025:42562` | Dashed empty state: layout-grid icon, "No collections yet", "Create a collection to group your picks. This product will be added to it.", + New Collection (cursor); Save disabled |
| 03 — … / new-collection-dialog | `4025:42908` | New collection: My morning routine 18/40, "The five steps I do every morning before work" 45/100; cursor on Create Collection |
| 04 — … / new-collection-selected | `4025:41434` | My morning routine ✓ "New" at the top, Favourites 0 products; cursor on Save; Info annotation on the New row |
| 05 — … / added-toast | `4025:43340` | Toast "Added to My morning routine"; tab Collections (2) |

Layer names cleaned up (303 renamed, none generic).

### Copy page 04 replaced too (2026-12-01)

The user linked the copy page's 04 `4006:20390` and asked to "replace this to flow from my picks to add to collection". It is now `04 - Add Product to Collection`, with clones of the nine Latest frames: cover `4027:22816`, card-menu `4027:22822`, dialog-first-time `4027:22901`, new-collection-dialog `4027:23012`, new-collection-selected `4027:23097`, added-toast `4027:23209`, returning-creator `4027:23275`, many-collections `4027:23388`, no-collections `4027:23503`. Its Create Collection frames were hidden as `(replaced) …` (not deleted) and moved below with the old Favorites frames. The sub-section grew by 4614, and the ones below moved down. Unlike the Latest page, the copy's 04 has **no Create Collection row**.

## 05–10 converted on the copy page (2026-12-01)

The user linked the copy page's 05 (`4006:21144`) and said "convert this", then "convert every other pages 05-10" (one batch, no stop between flows). All of the work below is on the **copy page** `803:95165`; the Latest page's 05–10 are not converted yet.

| Sub-section | Id | Now | Frames |
| --- | --- | --- | --- |
| 05 - Remove Product from Collection | `4006:21144` | g08 + g18 | Row 1: cover `4006:21336`, 01 collection page open `4029:23709`, 02 product ⋮ "Remove from collection" `4006:21145`, 03 toast "Removed from Favourites. Still in your shop." + Undo `4006:21197` (3 products), 04 back to all collections (Favourites 3 products) `4029:24155`. Row 2: cover `4006:21342`, 05 chip × on My morning routine `4006:21241` (In 2 collections), 06 confirm "Remove from this collection?" `4030:24250`, 07 "Removed from My morning routine. Still in your shop." + Undo `4006:21345` (In 1 collection). The collection page has: ‹ All collections, title + "description · n products", Copy Link (copy icon), Edit Details (edit-3), ⋮; product cards without the old #n strip. |
| 06 - Reorder Collections | `4006:21430` | g12 | Cover `4006:21431`; 01 default, cursor on Favourites › `4031:24309`; 02 reordered: My morning routine #1, Favourites #2 (no toast) `4031:24634`; 03 save failed: original order + "Couldn’t save the new order, we put it back the way it was" `4031:24935`. Old Favorites frames hidden as `(replaced)`. |
| 07 - Copy Affiliate Link | `4006:21564` | swaps | Tabs Collections (1), ★ badges removed, menu "Add to collection", product page "Add To Collection" + "In 1 collection · Favourites" |
| 08 - Remove Product from Shop | `4006:21911` | swaps | Tabs Collections (1), badges removed, menu "Add to collection", cover "Removing a pick, including one that is in a collection." |
| 09 - Shop Preview | `4006:22325` | g15 | 01 tab Collections (0); 02 storefront preview: "Charlotte’s COLLECTIONS" row with 5 `Collection Card` (`3122:85580`) boards (Favourites, My morning routine, Copy my wedding look, Night-time reset, Travel essentials), replacing FAVORITE PICKS |
| 10 - Stats Breakdown | `4006:22572` | swaps | 01 is now a Collections-tab My Shop `4031:25829` (cursor on Total clicks); the old favorites-tab frame is hidden; ★ badges removed in Detailed product stats |

The guide's g18 has both a confirm dialog and an Undo toast. This goes against the workflow rule "reversible removals get Undo and no confirmation". It's built as the guide shows, and it's flagged for review.

Layer names in 05–10: 1,086 renamed, no generic names left. Remaining "Favourites" text is the collection's name, plus the creator's own storefront bio.

## Comparison with the guide copy (2026-12-02)

The user asked for our section `4006:17748` to be compared with the copy of the guide `[NEW] Collections | 07.10.26` `4044:24826` (now on this page), and for each logic and UI difference to become a Figma comment. 18 comments were posted (`👽︎ Compare · …`). They are on our frames, or on the guide's frames where the guide is the one at fault:
- **High:** Create Collection order (guide adds it last as #4, ours first as #1), and it's missing on this copy page. Guide flows with no match here: Edit, Delete, Empty, Name errors, Edit/Delete from the collection page, Copy collection link, Unpublished shop.
- **Medium:** the add-to-collection dialog has an availability banner and a variant dropdown (the guide shows the variant as plain text); the 01 success toast doesn't name the collection; the collection page has no entry for adding products (guide 09/21); the product page is missing "What creators say" and Write a Review, and "PERFORMACE" is misspelt; the remove-from-collection confirm/Undo rule differs by entry point; the storefront boards are smaller and have no count or Reviews section; the shopper side (guide 16/17) is missing; the guide's collection pages use the old stats card.
- **Low/Info:** ⋮ on the collection page opens nothing; placeholder copy on covers; no unpublished Collections-tab frame; our reorder save-failed state (extra, keep). Guide issues: two different delete toasts, two different copy-link toasts, the "Add this product collection?" typo, and leftover "Favorites".

**Comment `2030759133` (Designer, "design inconsistent", on 06/03 save-failed `4031:24935`):** the board's ⋮ (Menu) button had no fill, so it disappeared into the photo. In `My Shop Collection Board` `4018:13918`, all 8 variants' Menu buttons now have the white fill bound to the same colour variable as the guide's boards. All 25 instances on the page inherit it. Replied Fixed → Closed. The same comment on `4031:24309`, `4031:24634`, `4029:24155` and `4031:25829` points at the same button and is covered by this fix, but hasn't been replied to yet.

**Evidence links (2026-12-02):** each of the 18 Compare comments has an "Evidence (guide [NEW] Collections)" reply with a numbered list of direct Figma links to the guide frames behind it (`4044:*`). Comment `2030765391`, which is on a guide frame, also links our `4029:23709` for comparison.

**Comment monitoring (2026-12-02):** the watcher (`watch.mjs`) is running.
- The four other "design inconsistent" threads (`2030757745`, `2030758378`, `2030758744`, `2030758991`) were covered by the board ⋮ fix: replied Fixed → Closed.
- `2030765226` "Address the comment": 01/08 success toast `4006:18226` and Latest `1584:98198` now read "Added to your shop and to Favourites" (it stays "Product added to your shop" when nothing is ticked). Replied Fixed → Closed.
- Watcher note: posting with `comment.mjs`/`reply.mjs` before the first `watch.mjs` run creates `seen.json` with only those ids, so the first poll replays the whole comment history. Run the watcher once before posting.
- `2030765368` "Fix it" (Unpublished shop): new row in 03 Publish Shop after 10. 11 cover `4053:39540`; 12 unpublished Collections tab with the board ⋮ open and "Copy collection link" greyed out `4053:39546` (menu cloned from guide 14.2); 13 unpublished collection page with Copy Link swapped to Outlined/Disabled `4053:39874`; Info annotation `4053:40084`. Both use the profile card `Type=Shop first time`. 03 grew to 24732×2049 and its parent `4006:17748` to 24975 wide. Replied Fixed → Closed.
- `2030765200` question "drop the banner from my picks modal?": answered yes (recommended), with two options. Waiting on the reply before editing 04's 02/02b/02c/02d/04.
- `2030765383` "We need that toast": the reorder save-failed toast `4031:24935` is kept, no change. Replied → Closed.
- `2030765200` option 1: in 04 Add Product to Collection 02/02b/02c/02d/04 (copy page `4027:22901`, `23275`, `23388`, `23503`, `23097`; Latest `4024:40362`, `4025:41783`, `42134`, `42562`, `41434`) the detached "Product summary" is replaced by an instance of `Dialog Product Summary` `2799:73520` (Show Availability off): no banner, variant as plain text. The dialogs are ~220px shorter; cursors re-aimed (New collection / Favourites checkbox / Save). Replied Fixed → Closed.
- `2030765255` "what is the fix needed now" (collection-page ⋮): answered with options: 1. add guide 11's flow (⋮ → Delete collection → confirm → toast) in 05 (recommended); 2. remove the ⋮. Waiting on the reply.
- `2030765326` "this the final size for the board so update everywhere": `Collection Card` `3122:85580` has 669 instances, 664 of them on the Personalisation pages (2:3 covers). Asked: 1. a square-cover option used on storefront Collections rows only (recommended); 2. change the main component everywhere. Waiting on the reply.
- `2030765347` "Add the missing screens": 09 Shop Preview gets two rows cloned from guide 16/17: 00b cover `4060:40017`; 03 storefront-with-collections `4060:40023`; 04 collection-page `4060:40207`; 05 product-from-collection `4060:40318`; 00c cover `4060:40461`; 06 collection-unavailable `4060:40467` + 3 annotations. 09 is now 6890×11041. 10 moved down by 8248, and the parent `4006:17748` grew to match. The 09 cover subtitle is fixed. Replied Fixed → Closed.
- `2030765255` → "1": 05 gets row 3 (built from guide 11). 00c cover `4061:41404`; 08 more-menu-delete `4061:41410`; 09 delete-collection-confirm `4061:41596` (1440×900); 10 collection-deleted-toast `4061:41658` (Collections (2), boards renumbered with Order First/Last). 05 grew by 2215, and 06–10 and the parent moved down to match. Replied Fixed → Closed.
- `2030765169` question "we start from my picks and end there, so ok?": answered yes for that path, and flagged that "+ New Collection" on the Collections tab has no flow here. Options: 1. bring the Latest page's Create row over with the new board last (recommended); 2. new board first; 3. leave it. Waiting on the reply.
- `2030765243` "fix it" (no way to add products from a collection page): 04 Add Product to Collection gets two rows built from guide 09/21. Row A (empty collection): 00b cover `4063:41818`, 06–11 (`4063:41824` … `4063:42381`). Row B (from a collection page): 00c cover `4063:42496`, 12–17 (`4063:42502` … `4063:43126`). Fixes on the way in: our current "Shop info section" replaces the old stats card; tab "Favorites" → "Collections"; the 10 confirm uses 21.5's no-picker dialog; titles name the collection ("Add this product to Night-time reset?" / "…to Favourites?"); toasts read "Added to your shop and to …"; cursors are on Confirm. The hidden (replaced) frames moved below. 04 is now 11960×8595, and 05–10 moved down by 4195. Replied Fixed → Closed.
- `2030800293` (Neethu KU on the missing-flows comment): "don't repeat flows that are in the other section". Acknowledged; asked whether to keep or remove the three sets the Designer asked for earlier today (03 unpublished, 05 delete-from-page, 04 add-from-collection-page). Waiting on the reply.
- `2030805107` "fix this" (pinned in the empty gap between 04 and 05, section offset 3867,16049): asked whether it means the hidden (replaced) frames spilling out of 04 over 05. Options: 1. one hidden Archive section (recommended); 2. delete them; 3. re-pin on the layer. Waiting on the reply.
- `2030806101` "how user add more product to this" (linked tile `4063:42609`): the tile was cloned to the end of the product grid (grid set to wrap) in 05/01 `4029:23709`, 05/02 `4006:21145`, 05/03 `4006:21197`, 05/08 `4061:41410`, 05/09 `4061:41596`, and 03/13 `4053:39874`. 05's rows were re-spaced (400 between rows); 05 grew by 1061 and 03 by 240; the 03→04 gap was restored to 500 (it had been 419). Every sub-section gap is 500. Replied Fixed → Closed.
- `2030805107` → "fix the clipping": the 04 cover titles were shortened to one line (`4063:41820`, `4063:42498`); 04/12 `4063:42502` hugs (1829); 04 margin is back to 100. Replied Fixed → Closed. Note: a page-wide "hug any auto-layout frame shorter than its content" pass wrongly expanded 21 intentionally cropped catalogue/search frames; they were restored to their original heights straight away.
- `2030806101` → "update here too" (guide `4044:24826`): the tile was added to 12 guide collection-page frames (08.1–08.3, 10.1–10.3, 11.1–11.3, 13.1–13.2, 14.1), with their "Page Content" switched to hug; guide sub-sections 08/10/11/13/14 grew by 497 and the ones below moved. Note: an overlap pass also pushed annotation callouts that sit on frames on purpose (06, 07, 14, 15, 17, 19, 20); it was reversed exactly. Only 13's second row stays moved down. Replied Fixed → Closed.

## Client file (main design `cehltPtMoGWEtKbF7k3MQQ`, 2026-12-02)

The user opened the client file for this work ("for now only you can work on the client file"). The Collections section was copied there as `4796:102773` on page `✅ Updated Design - 09.09.26` `236:15116`, which is not the locked page `794:24650`.
- `2031136478` "text is aligned to bottom" (05/01 `4796:109049`): the product cards' info block (`…;396:16195`) ended flush with the card edge, because the position bar is missing in these instances. Bottom padding 0 → 14 on 23 cards in the collection-page frames (05/01, 02, 03, 08, 09; 03/13); the cards are now 439 tall, and the 5 Add To Collection tiles were resized to match. Replied Fixed → Closed. The Work File was not changed.
- The comment watcher now also runs on the client file (`FIGMA_FILE_KEY=cehltPtMoGWEtKbF7k3MQQ`); its existing 202 comments were pre-seeded as seen.
- 2026-12-03, "update with latest component" (user pointed to the finalised board `3571:76007` and the mismatch at `4796:84102`): the finalised set `3571:74648` has been deleted from the file (its instances still render). The live, identical copy is `My Shop collection board` `4796:87390` (section `Components — My Shop collection board` `4796:87389`), so everything now points there.
  - The set gained a `State` axis. The existing variants are `State=Filled` (`4796:87391` / `87411` / `87431`), and the new `State=Empty` × Order First/Middle/Last are `4892:95902` / `95930` / `95958`. Empty has a dashed 188 cover with "No products yet / Add picks from the All Picks tab"; on empty boards the position bar reads "Won't appear on your storefront". The board is 282×284 and has no "N products" line; the count shows as "+N products" on the third image ("Show more" off at 3 or fewer).
  - The 102 Personalization boards (`2799:103759`) were relinked from the deleted set to `4796:87390`, with all overrides checked unchanged.
  - In `[NEW] Collections | 07.10.26` `4796:78265`, the 56 detached `Collection Card / …` frames became instances (Order from their place in the row; images, title, description and position kept). The 4 open ⋮ menus (`4796:79476`, `79816`, `84126`, `84421`) moved to their screen frames, right-aligned under board 2's ⋮.
  - In `4796:102773`, the 20 visible `My Shop Collection Board` (`4796:102607`) instances were swapped. The 10 in hidden "(replaced)" frames were left alone.
  - Rows are 114px shorter, and the screens hug. The reorder cursors in 12.1 `4796:80263` and 01 reorder `4796:109590` were re-aimed onto the Move later arrow.
  - Not touched: the locked page `794:24650` (268 boards), and the 5 storefront `Collection Card` instances in 23 Shop Preview / 02 (`4796:110532`–`110536`), whose main `4796:102752` is also deleted.
- 2026-12-03, storefront boards ("check the board size in the e-commerce storefront too", then picked "Match board exactly"): the storefront cards came in four sizes, all linked to deleted `Collection Card` mains (`2383:87043`, `2794:82137`, `4796:102752`) or detached. They were 288×368 square-cover frames with a count line, 288×252, 288×274 (description wrapping) and 282×248.
  - New live component `Storefront collection board` `4921:123551` (in `4796:87389`, under the board set). It is the finalised My Shop board without the ⋮ menu and position bar: 282×248, 188 cover, title and description on one line each, "+N products" on the third image. Properties: Title, Description, Show description, More count, More label, Show more.
  - All 142 visible storefront cards in `Boards / Collections` rows were swapped: Ideation 30, Personalization 20, Assets 48, `[NEW] Collections` 22, Shop Experience 22. Of these, 39 were the old square ones; their "N products" became "+N products". Images, titles and descriptions were kept.
  - The 33 rows went from gap 16 to 24, so a 4-column row is still 1200 wide (4×282 + 3×24).
  - The cursors in 16.1 `4796:79172` and Shop Preview 03 `4796:110770` were moved onto the same spot of the new cover.
  - Not touched: the 224×183 picker cards in the Personalization picker dialog, and the locked page `794:24650`.
- 2026-12-03, user asked about `4896:97199`: it's the empty Night-time reset board rebuilt in 01.3, unchanged since; it matches `State=Empty, Order=Last`.
