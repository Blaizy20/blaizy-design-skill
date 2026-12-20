# blaizy-design-skill

An opinionated, anti-slop frontend design skill for AI coding agents (Antigravity, Claude Code, Codex, Cursor, and any `SKILL.md`-compatible agent).

Built through iterative live redesign critiques rather than abstract style prompts, this skill replaces generic "vibecoded" templates with deliberate page architecture, plain-English copy, restrained focal hierarchy, and smooth, unhurried motion.

---

## What It Enforces

The skill is **existing-project safe** — it applies craft surgically on targeted edits in existing repos (preserving your layout, routes, brand palette, and framework without triggering unrequested revamps), and applies its full 4-phase workflow freely on greenfield builds or whenever you explicitly ask to revamp the entire project:

1. **Mandatory Pre-Code Art Direction Brief** — Forces concrete decisions *before* writing HTML, CSS, or JSX: an original layout archetype suited to the domain, purposeful alignment, bespoke brand wordmark, strict color budget, human typography pairing, plain-English copy voice, and motion plan.
2. **Hard Anti-Slop Banlist (65 Rules)** — Eliminates recognizable AI tells including UI emojis, decorative eyebrow pills, colored `border-left` accent stripes, loud neon gradient sheen buttons, lifeless static button swaps & clipped flex buttons, blink-instant Before → After state transitions, invisible fake glass over blank backgrounds, silent mobile bottom sheets, lopsided quote-only auth screens, overlapping stepper rail lines, hover-hidden inline edit affordances, cheesy `✨ 🤖` AI thinking badges, harsh opaque image text boxes, stretched SVG chart text, neon rainbow bar/pie charts, static frozen KPI numbers & skinny toy sparklines, edge-clipping heatmaps without legends, blank unlabeled chart skeletons, abrupt snapping bag-item deletions, bare text-only empty bags with active checkout buttons, fake-countdown `"🔥 MOST POPULAR"` pricing, over-greened checkout forms, cool blue-slate / indigo dark modes, static dead product hero mockups, abrupt hard-cut dark stripes, giant gradient CTA boxes, cold monospace UI labels, unaligned proportional table numerals, blind fake progress sweeps, bare filename-only uploads, distant corner toasts for inline actions, teleporting search bars/chips, static snapping sidebar highlights, lazy row-glowing capability "demos", uniform cloned card rows, sprawling X-axis filter pills, dry reading popups, inline em-dash disclaimer filler, stretched `space-between` sprawl, instant anchor teleports, and recycled page wireframes.
3. **Craft, Surface, Hero, App-Screen, Data Viz, Commerce & Motion Standards** — Encodes concrete patterns (plus a drop-in CSS primitives file) for:
   - **Curated light & warm-obsidian surface systems + drop-in CSS starter tokens** (*Warm Architectural Paper*, *Crisp Swiss Studio*, *Archival Cream*, and *Warm Obsidian & Brass* dark mode with harmonized 4-step chart & single-hue heatmap ramps, kinetic buttons, two-beat state classes, and themed dark scrollbars in `references/starter-tokens.css`).
   - **Data Visualization & Analytics Craft** — aspect-accurate SVG area charts with native HTML axis labels & visible data points, restrained monochrome + single-accent direct-labeled bar charts, FLIP horizontal breakdowns, 4-tone morphing ring charts (`Q3 ↔ Q4`), KPI stat trios with **mechanical water-meter rolling `0–9` digit reels**, alive hover sheen/halo pills & full-bleed cubic-Bezier area sparklines, real-calendar single-hue activity heatmaps with safe edge hover padding, progress strips & **interactive `Less … More` intensity legends**, and 1:1 layout-faithful zero-data/skeleton chart states.
   - **SaaS Pricing & E-Commerce Craft** — frosted `Monthly ↔ Annual` slot-rolling price toggles, single color-inverted focal tiers, diff-highlighting comparison matrices, calm capacity meters, cross-morphing product variant swatches with light glint, slide-over shopping bags with **smooth upward height-collapse item removal** + **Undo** + odometer subtotals + framed empty-bag emblems/recovery CTAs & **disabled checkout buttons at `0` items**, realistic delayed promo validation with restrained neutral-ink `✓ Applied` halos, and crisp Google Pay-style circular payment confirmations flowing into Two-Beat Order Receipts.
   - **6 distinct non-template hero compositions & 5 page archetypes** (*Editorial Magazine Spread*, *Kinetic Swiss Poster Grid*, *Living Product-First Canvas*, *Atmospheric Framed Visual Opener*, *Intentional Centered Manifesto*, and *Multi-Plane Layered Depth Hero*).
   - **Real App Screens & Mobile Ergonomics** — frosted liquid-glass mobile drawers over depth, thumb-reachable bottom action sheets with confirmation banners + Undo, responsive table-to-card collapse, scroll-reactive thumb-zone bars, balanced 50/50 split auth (centered form column, integrated password-field strength + live criteria, true horizontal sliding product gallery + live tabular statistics), persistently animated zero-overlap wizard steppers, vertically stacked zero-overlap collapsed sidebar headers, slide-up `Unsaved changes` settings bars, permanent visible inline-edit pen affordances, restrained full-border Danger Zones, editorial AI chat streaming + quiet luminance-shimmer thinking traces + tactile prompt composers, symmetric open/reverse-close `⌘K` palettes, directional-slide lightboxes, pointer-draggable Before/After sliders, and gradient-scrim media cards.
   - **Kinetic action buttons & Two-Beat Before → After transitions** — directional sweeps, purposeful hover icon motion, `flex-shrink: 0` safety, animated SVG stroke-draw checkmark pops, and graceful exit → enter choreography on destructive/confirmation/restore swaps so nothing blinks abruptly into place.
   - **Scroll-driven storytelling choreography** — sticky split scrollytelling with real animated pinned scenes & active-enlarging steppers, scroll-linked reading progress hairlines, smooth scroll-driven Light → Warm Obsidian → Light polarity shifts, and horizontal snap showcase strips.
   - **High-craft buttons, controls & navigation** — approved hover personalities (including 3rd-hover `360°` creation icon delight), fixed-width morphing states, realistic content-bound progress + inline upload previews, grouped collapsible left sidebars, liquid glass segmented tabs & mobile docks, slot-machine rolling dropdowns, tactile pop + stroke-draw checkboxes, tabular-aligned data tables, and tooltipped fan-out avatar stacks.
   - **Single color-inverted focal card** per trust/metric cluster or pricing pair alongside realistic interactive SVG charts.
   - **Hover-activated kinetic mini-demos** (calm at rest; real physical sweep/comment/stamp, FLIP row reordering, and toggle/copy morph workflows on hover—never lazy row glows).
   - **Scalable dropdown filters** with **FLIP animated grid reordering** and **playful FLIP multi-select token chip flight**.
   - **Zero-layout-shift fixed-height tiles** that swap resting metadata for concise hover previews without shoving sibling cards.
   - **Shared-element transitions** — floating clicked search bars smoothly into centered Command Palettes (`Ctrl+K`), and floating article titles ("Title as Main Character") into fullscreen editorial reading views.
   - **Guided anchor scrolling** with sticky-header clearance, subtle section arrival highlights, and **local proximity feedback** right beside inline triggers.
   - **Tightly grouped standalone disclaimers** and **format-example input placeholders** that respect human usability.
4. **Pre-Delivery Anti-Slop Audit** — A pass/fail checklist run before completing any frontend task.

---

## Installation

### Option 1: Skills CLI (Recommended)

```bash
npx skills add Blaizy20/blaizy-design-skill
```

Add `-g` to install globally across all projects:

```bash
npx skills add Blaizy20/blaizy-design-skill -g
```

### Option 2: Antigravity (Global — All Projects)

**macOS / Linux:**
```bash
git clone https://github.com/Blaizy20/blaizy-design-skill.git ~/.gemini/config/skills/blaizy-design-skill
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/Blaizy20/blaizy-design-skill.git "$HOME\.gemini\config\skills\blaizy-design-skill"
```

### Option 3: Project-Local (Checked Into a Single Repo)

```bash
git clone https://github.com/Blaizy20/blaizy-design-skill.git .agents/skills/blaizy-design-skill
```

---

## Repository Structure

This skill uses progressive disclosure: agents load the concise [SKILL.md](./SKILL.md) first and read the deeper reference manuals in `references/` only when needed, keeping context lean.

```text
blaizy-design-skill/
├── README.md
├── SKILL.md                          # Core 4-phase workflow, banlist, and audit rubric
└── references/
    ├── anti-patterns.md              # Complete 65-rule "AI Slop Tell -> Crafted Replacement" matrix
    ├── component-recipes.md          # 5 archetypes, 6 heroes, surfaces, mobile/auth/settings/AI/data-viz/commerce recipes
    ├── motion-patterns.md            # Easing physics, kinetic buttons, two-beat transitions, FLIP, chart & checkout motion
    └── starter-tokens.css            # Drop-in CSS tokens (4 palettes, chart ramps, kinetic buttons, steppers & transitions)
```

---

## Usage

Once installed, ask your agent to build or redesign any web app, landing page, dashboard, or component as usual — the skill activates automatically based on its `SKILL.md` description. You can also invoke it explicitly:

> *"Use the `blaizy-design-skill` skill to design a clean landing page and interactive workspace for..."*
