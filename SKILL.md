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

## Scope & Existing-Project Caution (Read First)

**Installing this skill must NEVER trigger an unrequested full-project revamp without the user's explicit consent.** Always match your level of intervention to what the user asked for:

- **Existing Project — Targeted Edit or New Feature:** When modifying an existing app (adding a component, fixing a view, polishing a section), **preserve the project's existing layout structure, routes, CSS architecture, established brand colors, and typography**. Apply this skill *surgically* only to the area you are working on (clean micro-motion, zero slop, tabular numerals, crisp SVG icons, smooth states) without touching unrelated pages or rewriting the whole theme.
- **Existing Project — Explicit Redesign / Full Revamp (With User Consent):** If the user explicitly asks to revamp the whole project or approves applying the entire skill across their codebase, apply the full system freely (surface palettes, typography, heroes, components, and motion choreography) while keeping core working functionality and routes intact. When scope is ambiguous, ask for consent before overhauling untouched pages or established branding.
- **Greenfield / From-Scratch Build:** Apply the full 4-phase workflow below freely (curated surface palettes, hero compositions, layout archetypes, and scroll choreography).

---

## Phase 1: Mandatory Pre-Code Art Direction Brief

Before writing HTML, CSS, or JSX, commit briefly to these seven decisions tailored to the specific project *(for targeted edits in an existing codebase, keep decisions #1–#5 aligned with the existing app's structure and theme)*:

1. **Original Page Architecture (Respect Existing Apps, Never Clone Wireframes):** When working inside an existing project, **preserve its core layout, routes, component structure, and multi-page architecture** — never revamp untouched parts of the codebase. When building from scratch, choose a layout structure driven by the product's actual purpose — **never stamp out the same 4-section wireframe** (`Split Hero + Chart → 5:7 Bento → 2-Col Grid → CTA`) across different apps. Pick a fitting archetype from [component-recipes.md](./references/component-recipes.md) or invent a domain-authentic layout.
2. **Purpose & Alignment:** Default to **left-aligned** headlines, headers, and CTAs so horizontal space works purposefully. Only center-align a section when the product's specific purpose clearly benefits from symmetry.
3. **Brand Identity:** Give the product a recognizable, domain-specific SVG emblem and a **distinct wordmark typeface/style** separate from general UI copy (if no custom emblem fits, clean stylized typography alone beats an ambiguous abstract icon).
4. **Surface Palette, Material Depth & Focal Inversion:** On greenfield builds (or explicit theme redesigns), choose a curated surface system (**Warm Architectural Paper**, **Crisp Swiss Studio**, or **Archival Cream** for light mode; **Warm Obsidian / Neutral Charcoal `#0f0f0d`** with muted brass/mineral/bone accents for dark mode — **never cool blue-slate `#0d1016` / `#0f172a` with indigo or purple-cyan neon**) and commit to a deliberate material treatment (*Pure Hairline Architectural*, *Soft Tactile Elevation*, *Paper Grain + Recessed Wells*, with *Frosted Liquid Glass* reserved for floating controls/pills over depth). On existing projects, honor the established brand palette unless asked to retheme. Reserve solid color inversion (accent background + crisp light neutral ink) for **one** high-trust focal card per metric/bento cluster — never invert sibling cards together.
5. **Typography Pairing:** Pair a refined human sans-serif for UI with an expressive serif or display face for brand/editorial prose. **Do not default to cold monospace ("code") fonts** for general labels, metadata, or disclaimers unless building an actual developer IDE/terminal.
6. **Plain-English Copy Voice:** Write for everyday humans, not SaaS hype decks or internal engineering memos. Replace buzzwords and jargon (*"Local-first sync reliability"*) with immediate, clear benefits (*"Always available, even offline"*).
7. **Motion Budget:** Plan unhurried scroll reveals, smooth guided anchor scrolling with arrival highlights, purposeful easing selection (*Snappy Crisp* for micro controls, *Poised Silk* for panels/layout, *Playful Spring* for tactile pills/chips, *Linear* only for continuous progress), hover-activated interactive product demos, animated filter/chip FLIP motion, shared-element command/reading transitions, and local proximity feedback — all respecting `prefers-reduced-motion`.

---

## Phase 2: Non-Negotiable Anti-Slop Banlist

Never ship any of the following tells. See [anti-patterns.md](./references/anti-patterns.md) for the full 45-rule replacement matrix.

- **Zero Recycled One-Size-Fits-All Page Wireframes or Static Dead Heroes:** Do not turn these design rules into a rigid house template by repeating the same hero-bento-grid-CTA skeleton across every business. Choose from the 6 distinct non-template Hero Compositions in [component-recipes.md](./references/component-recipes.md) (and make Product-First or Swiss Grid heroes genuinely alive and interactive — never a static dead screenshot or flat grid).
- **Zero Blue-Slate / Indigo / Neon-Glow Dark Modes:** Never default dark mode to cool navy-slate backgrounds (`#070812`, `#0d1016`, `#0f172a`) paired with periwinkle/indigo or glowing purple-cyan borders — even toned-down slate-indigo reads as generic AI SaaS. Use warm obsidian / neutral charcoal (`#0f0f0d` / `#181714`) with subtle top-edge light catches and warm domain-grounded accents.
- **Zero Neon Gradient Sheen Buttons:** Never ship loud purple-to-cyan gradient buttons with neon outer glow, excessive float (`-4px+`), or glossy diagonal sheen streaks. Use calm solid, tactile keycap, ink-sweep, or editorial roll buttons.
- **Zero Jarring Anchor Teleports:** Never let navbar or in-page anchor links (`href="#..."`) instantly snap/teleport the viewport. Glide smoothly with sticky-header clearance and trigger a subtle arrival highlight on the target section.
- **Zero Emojis in UI Chrome:** Never use emojis as icons, search glyphs, bullet markers, feature badges, or stars (`✨`, `⚡`, `🔍`, `🧠`, `🚀`, `💡`). Always use clean, consistent inline SVGs.
- **Zero Filler Eyebrow Pills:** Never place decorative hype pills above headings (`✨ Introducing 2.0`, `⚡ POWERFUL CAPABILITIES`, `LIVE PREVIEW`) that add zero concrete information.
- **Zero Colored Left-Border Accent Stripes:** Never slap `border-left: 3px solid <accent>` onto cards, inline alerts, or CTA banners to force attention — it reads immediately as generic AI slop.
- **Zero Loud Giant Gradient CTA Boxes:** Never wrap final CTAs in giant purple/rainbow gradient banners. Command attention with structural framing, typographic contrast, and clean alignment.
- **Zero Cloned Card Rows on One Axis:** Never line up 3 identical icon-top-left feature cards or 4 equal stat rectangles side-by-side. Vary proportions, axes, and hierarchy.
- **Zero Sprawling Horizontal Filter Pill Rows:** Do not dump every category/tag onto the X-axis as clickable pills. Use a scalable **dropdown/popover menu** paired only with essential quick toggles.
- **Zero Layout Shift on Card Hover:** Never let hovering a card grow its height and shove neighboring cards downward. Keep tile footprints fixed and swap resting metadata for concise previews inside the same footprint.
- **Zero Dry Center Popups for Reading:** Never open long-form articles or published entries in a static centered modal over a blurred backdrop (and never dump an active reader box awkwardly *above* a clickable grid).
- **Zero Stretched Full-Width Metadata Sprawl:** Never use `justify-content: space-between` to stretch 2–4 short items (nav links, disclaimers, trust points) across left, middle, and right with huge empty gaps. Respect Gestalt proximity (`width: fit-content`, tight grouping).
- **Zero Inline Em-Dash Disclaimer Filler:** Never pad disclaimers or warnings with marketing filler on the same line (e.g., avoid *"No credit card required — start free immediately"*). State disclaimers cleanly and standalone.
- **Zero Fake Toy Charts, Mismatched Skeletons, Lazy Row-Glow "Demos", or Blind Progress Bars:** Never use chunky fake block bars, skeleton loaders whose geometry doesn't mirror the loaded content, blind flat progress sweeps disconnected from real content/upload progress, or capability "demos" that merely cycle a static glow/border highlight across rows instead of animating real interactive product mechanics.
- **Zero Distant Feedback or Unidentified Initials:** Never force users to hunt down at a corner toast for an inline popover/button action (show feedback right near the button), never hide format examples inside error messages instead of input placeholders, never show bare filenames without a real document/file preview on upload, and always reveal full names on avatar hover.

---

## Phase 3: Core Craft & Interaction Standards

### 1. Layout, Headers, Heroes & Proportions
- **Header Placement:** Do not strand 3–4 nav links awkwardly in dead-center of the navbar. Anchor links intentionally (e.g., grouped with the brand mark on the left behind a subtle hairline divider, with action buttons anchored cleanly right). Give nav links a subtle **upward hover lift** (`translateY(-2px)`).
- **Distinct Hero Compositions (Pick by Domain):** Vary opening viewports purposefully across 6 proven structures in [component-recipes.md](./references/component-recipes.md): *Editorial Magazine Spread*, *Kinetic Swiss Poster Grid* (interactive index rows + live spec cell), *Living Product-First Canvas* (gliding liquid-glass tabs, staggered row motion, clickable live UI above the fold), *Atmospheric Framed Visual Opener*, *Intentional Centered Manifesto* (only for pure single-thesis calm symmetry), or *Multi-Plane Layered Depth Hero* (subtle 3-plane pointer/scroll parallax).
- **Heading & Subtitle Rhythm:** Balance display headline wrapping (`text-wrap: balance`) so lines never leave awkward orphan words. Place explanatory subtitles **directly beneath** their section heading (never stranded across the screen where readers miss them). Omit subtitles completely under self-explanatory closing CTAs.
- **Balanced Tall Bento Cards:** When pairing a vertical feature/bento card beside stacked horizontal cards, ensure its visual preview and copy fill the vertical space cleanly with **zero awkward vacant middle void**.

### 2. High-Craft Components & Progressive Disclosure
Refer to [component-recipes.md](./references/component-recipes.md) for concrete HTML/CSS structures:
- **Approved Buttons & Inline States:** Use clean lift + arrow glide, directional ink sweep, tactile keycap press, editorial text-roll swap, or rotating `+` creation buttons (with a subtle `360deg` spin Easter egg on the 3rd hover). Keep loading/copy buttons fixed-width (zero jitter), arm destructive deletes inline in two steps, and tie progress-fill buttons to **actual content/transfer progress** rather than a blind flat sweep.
- **Navigation, Sidebars & Controls:** Group collapsible left sidebars (`5+` links) into **labeled subsections with deliberate group spacing**, and drive active selection with a **gliding frosted liquid-glass indicator pill** that travels smoothly up or down between items (paired with calm, unhurried `440ms–500ms` view transitions—never an abrupt static swap). Elevate segmented tabs and mobile bottom docks with the same liquid-glass spring pill, keep pagination smooth, and use delayed (`~260ms`) non-flicker tooltips on icon bars plus full-name hover tooltips on avatar stacks.
- **Forms, Uploads & Data Displays:** Put concrete format examples directly in input **placeholders** (`name@studio.com`), not hidden inside error text. Give file upload dropzones **realistic content-bound loading plus an inline visual document preview** so users can confirm the right file immediately. Use **true tabular numerals** (`tabular-nums` on a font with `tnum` support) in numeric table columns so equal-digit amounts align at identical width, pair table checkboxes with crisp pop + stroke-draw animation, and use calm tonal status dots instead of loud rainbow pills.
- **Layout-Faithful Skeletons & Proximity Feedback:** Match skeleton loader rows, avatars, and line proportions **1:1 to the loaded layout** they replace. For inline actions inside popovers or buttons (e.g., copy URL), display feedback **right next to or inside the triggering button** instead of relying solely on a distant corner toast.
- **Metrics & Trust Clusters:** Combine one realistic interactive SVG growth/trend chart with varied secondary proof tiles — and **invert the palette on exactly ONE key trust card** (or pricing tier) to pull immediate focus.
- **Interactive Capabilities (Real Kinetic Mini-Demos — Never Lazy Glows):** Show genuine miniature product workflows instead of abstract marketing boxes or static rows that merely glow one after another. Keep demos **calm and static at rest**; on hover run brisk, physical UI sequences (`~600ms–800ms` beats: e.g., left-to-right text sweep → floating comment drop → animated checkmark stamp; live vertical FLIP row reordering on sort; tactile switch flip → button press → `Copied` morph + local pill), support direct clicks inside the demo, and reset cleanly to static on hover-out.
- **Compact Scannable Browsing Tiles:** Keep browsable library/content items compact and title-first (not giant text-heavy cards). At rest show clean metadata, title, and author; on hover cross-fade a brief 1-line summary + read cue inside a **fixed-height slot** (zero neighbor movement).
- **Prominent Standalone Disclaimers:** Place trust disclaimers (*"No credit card required"*, *"Plain Markdown export"*) in a compact, clearly legible, proximity-grouped bar right beneath the CTA headline.

### 3. Seamless Motion Choreography
Refer to [motion-patterns.md](./references/motion-patterns.md) for exact curves, thresholds, and vanilla JS FLIP implementations:
- **Purposeful Easing Palette:** Match curve physics to intent — *Snappy Crisp* (`220ms`) for micro-controls, *Poised Silk* (`560ms`) for editorial & surface reveals, *Playful Spring* (`480ms–600ms`) for liquid-glass pills and flying token chips, and *Linear* strictly for continuous real-time progress/scrubbing.
- **Interactive Micro-Controls:** Give checkboxes a tactile scale pop + SVG stroke-draw animation; animate dropdown menus smoothly on **both open and close** with a directional **"slot-machine" value roll** when switching options; animate multi-select token chips with playful **FLIP flight** between pool and input; and keep card cursor spotlights crisp and focused near the pointer rather than a wide muddy wash.
- **Shared-Element Transitions (Command Palette & Fullscreen Reader):** When opening a Command Palette (`Ctrl+K` / `⌘K`) from an on-page search bar, **float and expand the bar smoothly from the clicked trigger's exact position** to center (and reverse on close) instead of teleporting. When opening long-form reading items, float the clicked **title as the main character** (`~0.8s–0.9s`) into the fullscreen headline while the canvas and paragraphs unfold calmly behind it.
- **Guided Navigation & View Transitions:** On single-page sites, intercept in-page anchor links with a smooth eased scroll (`~520ms–950ms` honoring sticky header height) plus a subtle `~1.3s` arrival highlight. On multi-page apps and dashboards, route sidebar/nav links to **dedicated views/pages** with a **gliding liquid-glass active pill traveling vertically up/down to the selected link** (`~480ms–540ms`) and an unhurried content cross-settle (`~440ms–500ms`) rather than snapping instantly or cramming every module onto one scrolling page.
- **Scroll Choreography & Section Pacing:** Keep off-screen sections unrevealed until genuinely scrolled into view (`IntersectionObserver` with `threshold: 0.22`, inward bottom `rootMargin`, `~0.95s–1.1s` settle). For long-form essays and product stories, use **scroll-linked reading progress hairlines** paired with one-way reveals, **sticky split scrollytelling** (pinned right visual showing real animated miniature scenes + active-enlarging 3-step bar — never plain static text cards), **smooth scroll-driven light → framed warm obsidian → light polarity shifts** (avoiding abrupt flat black stripes), and **horizontal snap showcase strips** with arrow controls and spring-morphing active dots. Never snap filtered grids instantly — animate exiting, surviving, and entering cards smoothly via FLIP.

---

## Phase 4: Pre-Delivery Anti-Slop Audit

Before finishing any frontend build or redesign, inspect your code (and rendered desktop + mobile views whenever browser inspection is available) against every check below. Fix any failure before responding:

1. **Zero Emojis / Pills / Left Stripes / Neon Sheen Buttons / Slate-Indigo Dark Mode:** Confirm zero emojis in UI chrome, zero filler eyebrow pills, zero colored left-border accent stripes (including on alerts), zero loud neon gradient sheen buttons, and zero cool blue-slate/indigo dark modes (use warm obsidian `#0f0f0d` for dark surfaces).
2. **Header, Sidebars & Proximity:** Confirm nav links aren't awkwardly marooned in dead-center, dense left sidebars (`5+` items) are cleanly divided into labeled subsections, and short metadata/disclaimers aren't stretched left/middle/right with `space-between`.
3. **Typography, Numerals & Plain Copy:** Confirm bespoke brand wordmark treatment, balanced headline wraps, zero gratuitous monospace code fonts on general UI, **true tabular numeral alignment** on numeric table columns, concrete format examples inside input placeholders (not buried in errors), plain-English wording, and pure standalone disclaimers.
4. **Focal Discipline & Visual Honesty:** Confirm no giant loud gradient CTA boxes, no uniform cloned 3-card/4-box grids, no empty voids in tall cards, layout-faithful skeletons matching loaded geometry, content-bound realistic upload/action progress with inline document previews, hover name tooltips on avatar stacks, and at most **one** color-inverted focal card/tier per cluster.
5. **Interaction, Navigation & Motion Quality:** Confirm smooth guided anchor scrolling + arrival highlights, smooth open/close + slot-rolling dropdowns, tactile pop + stroke-draw checkboxes, local proximity feedback near inline/popover triggers (with zero popover transform jump), shared-element glide on command palettes & fullscreen readers, playful FLIP motion on filter grids & token chips, zero layout shift on card hover, unhurried scroll triggers, and full `prefers-reduced-motion` support.
6. **Hero & Layout Originality:** On greenfield builds or explicit redesigns, confirm the opening hero and overall page/scroll architecture genuinely fit the product's domain (with living interactive canvases for product heroes, animated pinned scenes for sticky scrollytelling, and smooth framed polarity shifts when mixing light & dark bands) instead of recycling a rigid default template.
7. **Existing-Project Scope Discipline:** On existing codebases, confirm zero unrequested full-site revamps, route deletions, framework rewrites, or theme overrides occurred without explicit user consent.

---

## References (Read On Demand)
- Full 45-rule Slop → Crafted lookup: [references/anti-patterns.md](./references/anti-patterns.md)
- Motion timing, physics, FLIP & shared-element specs: [references/motion-patterns.md](./references/motion-patterns.md)
- Concrete component layouts & recipes: [references/component-recipes.md](./references/component-recipes.md)
