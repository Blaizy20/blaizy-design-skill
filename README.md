# blaizy-design-skill

An opinionated, anti-slop frontend design skill for AI coding agents (Antigravity, Claude Code, Codex, Cursor, and any `SKILL.md`-compatible agent).

Built through iterative live redesign critiques rather than abstract style prompts, this skill replaces generic "vibecoded" templates with deliberate page architecture, plain-English copy, restrained focal hierarchy, and smooth, unhurried motion.

---

## What It Enforces

The skill runs as a 4-phase workflow whenever an agent designs, builds, or restyles a web interface:

1. **Mandatory Pre-Code Art Direction Brief** — Forces concrete decisions *before* writing HTML, CSS, or JSX: an original layout archetype suited to the domain, purposeful alignment, bespoke brand wordmark, strict color budget, human typography pairing, plain-English copy voice, and motion plan.
2. **Hard Anti-Slop Banlist (32 Rules)** — Eliminates recognizable AI tells including UI emojis, decorative eyebrow pills, colored `border-left` accent stripes, giant neon gradient CTA boxes, cold monospace UI labels, uniform cloned card rows, sprawling X-axis filter pills, dry reading popups, inline em-dash disclaimer filler, stretched `space-between` sprawl, instant anchor teleports, and recycled page wireframes.
3. **Craft, Component & Motion Standards** — Encodes concrete patterns for:
   - **Layout originality** across 5 distinct structural archetypes (*Tool-First Workbench*, *Editorial Publication*, *Visual Story Chapters*, *Portfolio / Archive Index*, and *Asymmetric Product Showcase*).
   - **Single color-inverted focal card** per trust/metric cluster paired with realistic interactive SVG charts.
   - **Hover-activated looping mini-demos** (calm and static at rest, animated on hover, cleanly reset on leave).
   - **Scalable dropdown filters** with **FLIP animated grid reordering** (exiting cards drop away, surviving cards glide smoothly up).
   - **Zero-layout-shift fixed-height tiles** that swap resting metadata for concise hover previews without shoving sibling cards.
   - **"Title as Main Character" fullscreen reading transitions** where the clicked title floats cleanly into the editorial headline while paragraphs unfold calmly behind it.
   - **Guided anchor scrolling** with sticky-header clearance and subtle section arrival highlights.
   - **Tightly grouped standalone disclaimers** that respect spatial proximity.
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
    ├── anti-patterns.md              # Complete 32-rule "AI Slop Tell -> Crafted Replacement" matrix
    ├── component-recipes.md          # 5 layout archetypes + modular component specs
    └── motion-patterns.md            # Scroll reveals, FLIP filters, hover demos, anchor glide & fullscreen reader
```

---

## Usage

Once installed, ask your agent to build or redesign any web app, landing page, dashboard, or component as usual — the skill activates automatically based on its `SKILL.md` description. You can also invoke it explicitly:

> *"Use the `blaizy-design-skill` skill to design a clean landing page and interactive workspace for..."*
