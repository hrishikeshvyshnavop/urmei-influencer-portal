# Client change requests

One folder per request, named for its topic in kebab-case. The workflow that fills them is `workflows/change-request/SKILL.md`.

| File | Written at | Holds |
| --- | --- | --- |
| `REQUIREMENT.md` | 1. Intake | The client's message verbatim, scope (MVP / post-MVP), code touched, open questions with options and their answers, status |
| `ANSWERS.md` | 2. Clarify | The short answers summary to send to the client |
| `FLOWS.md` | 3. Design | Every Figma flow, its sub-section and frames, status, and any old → new frame-name table |

## Requests

| Topic | Task | Received | Status | Files |
| --- | --- | --- | --- | --- |
| [Collections](collections/REQUIREMENT.md) | `T-31` | 2026-10-06 | Desktop designs in review round 1, mobile in progress; no code yet | `REQUIREMENT.md`, `ANSWERS.md`, `FLOWS.md` |
| [Shop personalization](shop-personalization/REQUIREMENT.md) | `T-33`, `T-38` | ~2026-10-09 | MVP slice (`T-38`, 2026-10-16): scope from the 10 Oct meeting notes and the main file's `2383:87224`; all 9 MVP questions answered (`ANSWERS.md`), follow feature to confirm; flow 02 approved 2026-10-19; primary screen `3287:33154`; current flows in `Primary Flows` `3321:24528` (01 Change Backdrop, 02 Add Featured Items), in lead review; backdrop and featured flows 01–06 on the page `Personalisation — Backdrop & Featured Items` `3350:84583`, through a Figma comment review round (2026-10-19, all threads closed except "try again" on 05.3); earlier explorations kept for reference; flow 01 (My Shop nudge) built as 3 options (A banner, B card, C coach mark), pick one. Post-MVP concept (`T-33`) in internal review. No code yet | `REQUIREMENT.md`, `ANSWERS.md`, `FLOWS.md`, `REFERO-PROMPT.md` |
| [Social account revoked](social-disconnect/REQUIREMENT.md) | `T-35` | 2026-10-13 | Desktop design: all 9 flows built; 02–09 in review, Q2 option to pick; no code yet; no code yet | `REQUIREMENT.md`, `ANSWERS.md`, `FLOWS.md` |
| [Product card rating](product-card-rating/REQUIREMENT.md) | `T-60` | 2026-11-18 | Product card component updated in the K-Beauty Work file (rating below the price, `Show rating` toggle, naming cleanup, Title Case names); library to publish; no code | `REQUIREMENT.md` |
| [PDP: no reviews yet](pdp-no-reviews/REQUIREMENT.md) | `T-61` | 2026-11-26 | Internal edge case. Empty states A (shopper empty-state pattern, recommended) and B (no score) on the `OVERALL Ratings` set in the K-Beauty Work file, with a PDP copy each; pick pending; title rating to settle; no code | `REQUIREMENT.md`, `REFERO-PROMPT.md` |
| [Shop Experience: Favorites → Collections](shop-experience-collections/REQUIREMENT.md) | `T-63` | 2026-12-01 | Flows 01 Add Product, 03 Publish Shop and 04 Create Collection built, awaiting approval (02 needed no change); numbering for 04–26 approved; now built on the Latest page `1619:56869`; components Collection Pick Row and Collection Chip made; no code | `REQUIREMENT.md`, `FLOWS.md` |
