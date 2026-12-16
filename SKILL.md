---
name: blaizy-design-skill
description: >-
  Use this skill whenever designing, building, or redesigning web applications,
  landing pages, dashboards, portfolios, or interactive UI components. Enforces
  a deliberate, high-craft visual, typographic, spatial, and motion system that
  eliminates generic AI-generated ("vibecoded") templates.
---

# Anti-Slop Frontend Design System

Follow this workflow whenever building or restyling frontend interfaces so the result feels intentionally art-directed, human, and tactile rather than assembled from default LLM templates.

---

## Phase 1: Mandatory Pre-Code Art Direction Brief

Before writing HTML, CSS, or JSX, commit briefly to these seven decisions tailored to the specific project:

1. **Original Page Architecture (Respect Existing Apps, Never Clone Wireframes):** When restyling an existing project, **preserve its core layout, routes, and multi-page structure** while upgrading visual craft and removing slop. When building from scratch, choose a layout structure driven by the product's actual purpose — **never stamp out the same 4-section wireframe** (`Split Hero + Chart → 5:7 Bento → 2-Col Grid → CTA`) across different apps. Pick a fitting archetype from [component-recipes.md](./references/component-recipes.md) or invent a domain-authentic layout.
2. **Purpose & Alignment:** Default to **left-aligned** headlines, headers, and CTAs so horizontal space works purposefully. Only center-align a section when the product's specific purpose clearly benefits from symmetry.
3. **Brand Identity:** Give the product a recognizable, domain-specific SVG emblem and a **distinct wordmark typeface/style** separate from general UI copy (if no custom emblem fits, clean stylized typography alone beats an ambiguous abstract icon).
4. **Color Budget & Focal Inversion:** Choose a calm, restrained neutral surface ladder plus **one primary accent**. Reserve solid color inversion (accent background + crisp light neutral ink) for **one** high-trust focal card per metric/bento cluster — never invert sibling cards together.
5. **Typography Pairing:** Pair a refined human sans-serif for UI with an expressive serif or display face for brand/editorial prose. **Do not default to cold monospace ("code") fonts** for general labels, metadata, or disclaimers unless building an actual developer IDE/terminal.
6. **Plain-English Copy Voice:** Write for everyday humans, not SaaS hype decks or internal engineering memos. Replace buzzwords and jargon (*"Local-first sync reliability"*) with immediate, clear benefits (*"Always available, even offline"*).
7. **Motion Budget:** Plan unhurried scroll reveals, smooth guided anchor scrolling with arrival highlights, subtle tactile hover lifts, hover-activated interactive product demos, animated filter reordering, and seamless shared-element reading transitions — all respecting `prefers-reduced-motion`.

---

## Phase 2: Non-Negotiable Anti-Slop Banlist

Never ship any of the following tells. See [anti-patterns.md](./references/anti-patterns.md) for the full 32-rule replacement matrix.

- **Zero Recycled One-Size-Fits-All Page Wireframes:** Do not turn these design rules into a rigid house template by repeating the same hero-bento-grid-CTA skeleton for every business. Vary section rhythm, layout archetypes, and component choices to match the product.
- **Zero Jarring Anchor Teleports:** Never let navbar or in-page anchor links (`href="#..."`) instantly snap/teleport the viewport. Glide smoothly with sticky-header clearance and trigger a subtle arrival highlight on the target section.
- **Zero Emojis in UI Chrome:** Never use emojis as icons, search glyphs, bullet markers, feature badges, or stars (`✨`, `⚡`, `🔍`, `🧠`, `🚀`, `💡`). Always use clean, consistent inline SVGs.
- **Zero Filler Eyebrow Pills:** Never place decorative hype pills above headings (`✨ Introducing 2.0`, `⚡ POWERFUL CAPABILITIES`, `LIVE PREVIEW`) that add zero concrete information.
- **Zero Colored Left-Border Accent Stripes:** Never slap `border-left: 3px solid <accent>` onto cards or CTA banners to force attention — it reads immediately as generic AI slop.
- **Zero Loud Giant Gradient CTA Boxes:** Never wrap final CTAs in giant purple/rainbow gradient banners. Command attention with structural framing, typographic contrast, and clean alignment.
- **Zero Cloned Card Rows on One Axis:** Never line up 3 identical icon-top-left feature cards or 4 equal stat rectangles side-by-side. Vary proportions, axes, and hierarchy.
- **Zero Sprawling Horizontal Filter Pill Rows:** Do not dump every category/tag onto the X-axis as clickable pills. Use a scalable **dropdown/popover menu** paired only with essential quick toggles.
- **Zero Layout Shift on Card Hover:** Never let hovering a card grow its height and shove neighboring cards downward. Keep tile footprints fixed and swap resting metadata for concise previews inside the same footprint.
- **Zero Dry Center Popups for Reading:** Never open long-form articles or published entries in a static centered modal over a blurred backdrop (and never dump an active reader box awkwardly *above* a clickable grid).
- **Zero Stretched Full-Width Metadata Sprawl:** Never use `justify-content: space-between` to stretch 2–4 short items (nav links, disclaimers, trust points) across left, middle, and right with huge empty gaps. Respect Gestalt proximity (`width: fit-content`, tight grouping).
- **Zero Inline Em-Dash Disclaimer Filler:** Never pad disclaimers or warnings with marketing filler on the same line (e.g., avoid *"No credit card required — start free immediately"*). State disclaimers cleanly and standalone.
- **Zero Fake Toy Charts or Stray Indicator Dots:** Never use decorative chunky rectangles as "charts" or unexplained floating dots/blobs on cards. Build realistic, interactive SVG charts with clean axes and hover readouts.

---

## Phase 3: Core Craft & Interaction Standards

### 1. Layout, Headers & Proportions
- **Header Placement:** Do not strand 3–4 nav links awkwardly in dead-center of the navbar. Anchor links intentionally (e.g., grouped with the brand mark on the left behind a subtle hairline divider, with action buttons anchored cleanly right). Give nav links a subtle **upward hover lift** (`translateY(-2px)`).
- **Heading & Subtitle Rhythm:** Balance display headline wrapping (`text-wrap: balance`) so lines never leave awkward orphan words. Place explanatory subtitles **directly beneath** their section heading (never stranded across the screen where readers miss them). Omit subtitles completely under self-explanatory closing CTAs.
- **Balanced Tall Bento Cards:** When pairing a vertical feature/bento card beside stacked horizontal cards, ensure its visual preview and copy fill the vertical space cleanly with **zero awkward vacant middle void**.

### 2. High-Craft Components & Progressive Disclosure
Refer to [component-recipes.md](./references/component-recipes.md) for concrete HTML/CSS structures:
- **Metrics & Trust Clusters:** Combine one realistic interactive SVG growth/trend chart with varied secondary proof tiles — and **invert the palette on exactly ONE key trust card** to pull immediate focus.
- **Interactive Capabilities (Hover-Activated Demos):** Show real mini product examples instead of abstract marketing boxes. Keep demos **calm and static at rest**, run an energetic looping demo **while hovered** (plus light click interaction), and reset cleanly to static on hover-out.
- **Compact Scannable Browsing Tiles:** Keep browsable library/content items compact and title-first (not giant text-heavy cards). At rest show clean metadata, title, and author; on hover cross-fade a brief 1-line summary + read cue inside a **fixed-height slot** (zero neighbor movement).
- **Prominent Standalone Disclaimers:** Place trust disclaimers (*"No credit card required"*, *"Plain Markdown export"*) in a compact, clearly legible, proximity-grouped bar right beneath the CTA headline.

### 3. Seamless Motion Choreography
Refer to [motion-patterns.md](./references/motion-patterns.md) for exact curves, thresholds, and vanilla JS FLIP implementations:
- **Guided Navigation & View Transitions:** On single-page sites, intercept in-page anchor links with a smooth eased scroll (`~520ms–950ms` honoring sticky header height) plus a subtle `~1.3s` arrival highlight. On multi-page apps and dashboards, route sidebar/nav links to **dedicated views/pages** with a clean subtle view transition rather than cramming every module onto one scrolling page.
- **Unhurried Scroll Reveals:** Keep off-screen sections unrevealed until the user genuinely scrolls to them (`IntersectionObserver` with `threshold: 0.22`, inward bottom `rootMargin`), then unfold smoothly over `~0.95s–1.1s` with `cubic-bezier(0.16, 1, 0.3, 1)`. Track revealed keys so in-page UI updates never replay scroll animations.
- **Animated Filter Reordering (FLIP):** Never snap filtered grids instantly. Animate excluded cards dropping/fading away while surviving cards glide smoothly up into open positions and newly matched items rise gently into view.
- **"Title as Main Character" Fullscreen Reading Transitions:** When clicking an article/detail tile, float the clicked **title** smoothly from the tile into the fullscreen headline position (`~0.8s–0.9s`) while the reading canvas reconstructs behind it, then stagger metadata and formatted editorial paragraphs in calmly, with a clear **Back button** to return.

---

## Phase 4: Pre-Delivery Anti-Slop Audit

Before finishing any frontend build or redesign, inspect your code (and rendered desktop + mobile views whenever browser inspection is available) against every check below. Fix any failure before responding:

1. **Zero Emojis / Pills / Left Stripes:** Confirm zero emojis in UI chrome, zero filler eyebrow pills, and zero colored left-border accent stripes.
2. **Header & Proximity:** Confirm nav links aren't awkwardly marooned in dead-center and short metadata/disclaimers aren't stretched left/middle/right with `space-between`.
3. **Typography & Jargon:** Confirm bespoke brand wordmark treatment, balanced headline wraps, zero gratuitous monospace code fonts on general UI, plain-English wording, and pure standalone disclaimers (no inline em-dash filler).
4. **Focal Discipline:** Confirm no giant loud gradient CTA boxes, no uniform cloned 3-card/4-box grids, no empty voids in tall cards, and at most **one** color-inverted trust card per proof cluster.
5. **Interaction, Navigation & Motion Quality:** Confirm smooth guided anchor scrolling + arrival highlights (no jarring teleports), scalable filter controls (dropdowns for growing sets), zero layout shift on card hover, unhurried scroll triggers, hover-activated looping demos where appropriate, animated filter transitions, fullscreen title-hero reading transitions for long-form content, and full `prefers-reduced-motion` support.
6. **Layout Originality:** Confirm the page's overall section layout and archetype genuinely fit the product's domain instead of recycling a rigid default template.

---

## References (Read On Demand)
- Full 32-rule Slop → Crafted lookup: [references/anti-patterns.md](./references/anti-patterns.md)
- Motion timing, FLIP & shared-element specs: [references/motion-patterns.md](./references/motion-patterns.md)
- Concrete component layouts & recipes: [references/component-recipes.md](./references/component-recipes.md)
