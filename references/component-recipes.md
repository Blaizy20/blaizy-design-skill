# Layout Archetypes & Modular Component Recipes

**Anti-Template Rule:** Do **not** assemble every site from the same 4-section wireframe. First pick a page architecture that authentically fits the product's domain, then mix only the modular component recipes below that serve that architecture.

---

## Page Layout Archetypes (Pick or Blend by Domain)

1. **Tool-First Workbench / Multi-Page Dashboard** *(apps, utilities, admin dashboards, local-first tools)*
   - Persistent sidebar rail or compact top bar where each nav item opens its own **dedicated page/view** (Overview, Projects, Billing, Settings — rather than cramming every tool onto one long scrolling page), putting live actionable workspace content immediately above the fold.
2. **Editorial Publication / Magazine** *(blogs, travel guides, journals, cultural brands)*
   - Masthead header with hairline rules, expressive typographic opener paired with a featured excerpt or visual spread, alternating asymmetric editorial chapters, numbered ledger index with fullscreen article transitions.
3. **Visual Story Chapters** *(hardware, food/drink, design studios, physical products)*
   - Atmospheric full-bleed or framed hero, alternating split narrative bands (visual left / copy right, then flipped) that reveal calmly on scroll, single focal proof highlight, minimalist closing action.
4. **Portfolio / Archive Index** *(personal sites, agencies, creative catalogs)*
   - Bold left-aligned opening thesis + quiet availability/context note, scannable interactive project ledger (hover previews without layout shift, FLIP category filters), fullscreen case-study reader with "Title as Main Character" entry.
5. **Asymmetric Product Showcase** *(SaaS, developer tools, productivity apps)*
   - Asymmetric hero paired with a realistic live visual or proof cluster, multi-axis interactive hover demos, live product sandbox, and restrained closing CTA.

---

## Modular Component Recipes

Use these recipes selectively wherever a project includes that component type — never force all five onto every page.

---

## 1. Purposeful Brand Header
- **Left Group:** Recognizable domain-specific SVG emblem + brand name set in its own distinctive wordmark typeface (e.g., an editorial serif or sculpted display face different from body UI) + subtle vertical hairline divider + primary navigation links (`3–5` max).
- **Right Group:** Secondary + primary action buttons anchored cleanly right.
- **Avoid:** Floating nav links stranded in the dead middle of the viewport; abstract geometric blobs with no semantic tie to the product.

---

## 2. Asymmetric Hero + Proof Cluster
- **Left Column (~52%–55%):**
  - Left-aligned balanced headline (`text-wrap: balance`, 2 clean lines without orphan words).
  - Concise human-language summary paragraph (`max-width: 48ch–54ch`).
  - Clear primary + secondary actions.
  - Optional quiet bottom grounding strip (3 short plain-text capabilities separated by subtle dots, separated by a thin hairline) to balance the visual weight of the right column.
- **Right Column (~45%–48%):**
  - **Lead Card (Realistic Data Visual):** Smooth SVG cubic-Bezier area/line chart with subtle dashed horizontal gridlines, real axis ticks, animated stroke draw-in, and interactive hover points updating a clean readout box. Zero chunky fake bars; zero stray decorative dots.
  - **Lower Asymmetric Split:**
    - One utility metric card with a concise visual comparison (e.g., thin animated latency/speed bars) on a calm neutral surface.
    - Two stacked compact trust tiles — **invert the palette on ONLY ONE key trust tile** (solid primary accent fill + crisp light neutral ink) so the reader's eye locks onto the strongest social proof immediately without colored left stripes.

---

## 3. Multi-Axis Capabilities Showcase
- **Header:** Left-aligned title with its explanatory subtitle stacked **directly underneath** (`max-width: 60ch`).
- **Grid:** Break identical 3-column rows using an asymmetric split (e.g., `5fr 7fr`):
  - **Left tall card:** Concrete miniature product UI preview on top (quote highlight + attached note + step tracker so there is **no awkward empty middle gap**), paired with step label, title, and concise copy at the bottom.
  - **Right stack:** Two horizontal split cards (copy left, interactive mini UI preview right).
- All three cards support hover-activated looping demos (see [motion-patterns.md](./motion-patterns.md)).

---

## 4. Scalable Filter Toolbar + Zero-Shift Browsing Tiles
- **Toolbar:**
  - Clean search input with an inline SVG magnifier and one-click clear `×` button.
  - **Custom Topic / Category Dropdown** (`Topic: All ▾`) with vertical scrollable option list, active SVG checkmarks, and item counts — scales cleanly from 4 tags to 40+ without breaking the X-axis.
  - At most 1–2 essential quick toggles (e.g., `Pinned`) + conditional `Reset` link.
- **Zero-Shift Compact Tiles:**
  - Use a 2-column grid of sleek, compact, **fixed-height** tiles (`~104px–116px`) rather than huge text-heavy cards.
  - Top row: Plain sans metadata (`Topic · Date · Read time`) + subtle SVG bookmark/pin button.
  - Middle: Single prominent title (`white-space: nowrap; text-overflow: ellipsis` or clean 1–2 line clamp).
  - Bottom fixed-height slot (`height: 20px; overflow: hidden`): Cross-fades smoothly from resting author line → concise 1-line summary + `Read →` on hover with **0px height change** so neighboring tiles never shift.

---

## 5. Closing CTA Band + Proximity-Grouped Disclaimers
- **Container:** Clean architectural surface framed by a crisp hairline border and subtle top-edge light highlight (zero giant neon gradient fill, zero left-side colored stripe).
- **Layout:** Asymmetric horizontal split (`align-items: center; justify-content: space-between`):
  - **Left block:** Strong standalone headline (no redundant filler paragraph!) + directly beneath it a compact **`width: fit-content`** disclaimer bar holding 2–3 pure, standalone statements separated by subtle vertical hairlines (e.g., `No credit card required | Plain Markdown export | Works offline anytime`).
  - **Right block:** High-contrast primary CTA button.
- **Avoid:** Stretching 3 short disclaimer items across the full width with `justify-content: space-between`, or padding disclaimers with inline em-dash fluff.
