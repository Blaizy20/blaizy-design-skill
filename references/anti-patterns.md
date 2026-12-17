# Anti-Patterns Matrix (Slop Tell → Crafted Replacement)

Use this lookup whenever auditing or refactoring a generated UI. Every rule below targets a specific, recognizable "vibecoded" tell.

| # | AI Slop Tell (Never Ship) | Crafted Replacement |
| :- | :------------------------ | :------------------ |
| 1 | Emojis used as icons, search glyphs, stars, or feature markers (`✨`, `⚡`, `🔍`, `🚀`, `💡`) | Crisp, uniform inline SVGs (`stroke-width: 1.5–1.75`) |
| 2 | Decorative eyebrow pills above headings (`✨ Introducing 2.0`, `⚡ CAPABILITIES`) | Delete completely; let headings and spacing establish hierarchy |
| 3 | Colored `border-left: 3px solid accent` stripes on cards or CTA boxes | Structural borders, typography contrast, or single-card color inversion |
| 4 | Giant purple/cyan/rainbow gradient CTA banner at bottom of page | Restrained architectural panel with subtle top highlight + crisp contrast button |
| 5 | Cold monospace ("code") font plastered over labels, metadata, and disclaimers | Refined human sans-serif for UI; editorial serif for long-form reading |
| 6 | Default-centering every hero, heading, and CTA regardless of purpose | Left-align by default so horizontal space is actively used |
| 7 | Stranding 3–4 nav links awkwardly in dead-center of the header | Group links cleanly beside the brand mark (with a hairline separator) or right-aligned with actions |
| 8 | Dry flat highlight on header link hover | Subtle upward hover lift (`translateY(-2px)`) with soft depth |
| 9 | Ambiguous abstract shape logo + brand name set in plain body font | Recognizable domain emblem SVG + bespoke wordmark font/styling |
| 10 | Ragged, uneven headline wraps leaving lonely orphan words | Tight, purposeful copy with `text-wrap: balance` and clean line rhythm |
| 11 | Technical developer jargon in user-facing copy (*"Local-first sync reliability"*) | Plain everyday benefits (*"Always available, even offline"*) |
| 12 | 4 identical stat boxes lined up flat in one horizontal row | Asymmetric proof cluster with clear visual weight hierarchy |
| 13 | Chunky fake block-bar graphics or stray floating dots on metric cards | Realistic interactive SVG line/area graph with gridlines, axes, and hover readouts |
| 14 | Every metric card styled identically (no visual anchor for trust) | Invert colors cleanly on **exactly ONE** key trust card per cluster |
| 15 | 3 identical feature cards on one axis with pastel emoji box in top-left | Multi-axis asymmetric layout (e.g., tall left showcase + 2 stacked horizontal cards) with real UI previews |
| 16 | Section subtitle stranded far away on the right where readers miss it | Stack section subtitles directly beneath their heading |
| 17 | Awkward empty vacant space in the middle of a tall vertical bento card | Fill vertical rhythm purposefully (e.g., preview + note + step progression) |
| 18 | Static, lifeless capability mockups | Hover-activated looping interactive mini-demos (calm at rest, looping on hover, clean reset on leave) |
| 19 | Sprawling horizontal row of clickable category pills across the X-axis | Compact, scalable Topic dropdown/popover (with item counts) + minimal quick toggles |
| 20 | Giant cards crammed with entire paragraphs and rainbow tag pills at rest | Compact, title-first tactile tiles with crisp metadata |
| 21 | Card expands in height on hover and shoves neighboring cards downward | Lock tile height and cross-fade resting meta ↔ brief 1-line hover summary inside the same fixed slot |
| 22 | Instant "tap-and-go" snapping when filtering or sorting lists | Animated FLIP transitions: excluded items drop away, surviving items glide smoothly up, entering items rise in |
| 23 | Clicking an item dumps a reading box awkwardly above the grid | Seamless in-context fullscreen reading view |
| 24 | Dry center popup modal over blurred background for published articles | "Title as Main Character" fullscreen expansion with floating title, reconstructed page, animated paragraphs, and Back button |
| 25 | Rushed animations that finish in a glimpse before the user notices them | Calm, unhurried easing (`~0.95s–1.1s` scroll reveals, `~0.8s` hero transitions) |
| 26 | Off-screen sections already revealed before the user scrolls down | Strict `IntersectionObserver` thresholds (`threshold: 0.22`, inward bottom margin) so sections reveal only when scrolled into view |
| 27 | Redundant filler paragraph under a self-explanatory closing CTA headline | Delete filler prose; let the strong headline stand cleanly |
| 28 | Em-dash marketing filler padded onto the same line as a disclaimer | Keep disclaimers pure, short, and standalone (*"No credit card required"*) |
| 29 | Faint, illegible disclaimer text buried below CTA buttons | Highlight disclaimers cleanly with crisp sans-serif contrast and subtle SVG check icons |
| 30 | Stretching 2–4 short disclaimer/meta items left, middle, and right with `space-between` | Tightly group related short items inside a compact `width: fit-content` cluster aligned cleanly with their parent block |
| 31 | Recycling the exact same 4-section layout skeleton across completely different businesses/products | Select or invent a domain-authentic page architecture (Tool-First, Editorial Publication, Story Chapters, Studio Index, etc.) while keeping taste guardrails |
| 32 | Navbar and in-page anchor links instantly teleporting/jumping to a section | Smooth eased anchor scrolling with sticky-header clearance + brief subtle arrival highlight on the target section |
| 33 | Loud purple-to-cyan gradient buttons with neon outer glow, excessive `-4px` float, and glossy diagonal sheen streaks | Calm high-craft button personalities: classic lift + arrow glide, directional ink sweep, tactile keycap press, rotating `+` creation, or editorial text-roll swap |
| 34 | Blind, flat linear progress sweeps disconnected from actual upload or transfer content | Realistic content-bound progress tied to real bytes/chunks loaded (with staged milestones waiting honestly on payload work before completing) |
| 35 | Skeleton loader geometry (generic avatar + 3 lines) that looks nothing like the loaded content it replaces | Layout-faithful skeletons whose rows, icons, and line proportions mirror the real loaded component 1:1 |
| 36 | Generic instructional placeholders (*"Enter email..."*) while hiding the actual format example inside an error message | Put the concrete format example directly inside the input placeholder (`name@studio.com`); keep validation errors short and direct |
| 37 | Showing only a bare filename and file size after uploading a document | Pair realistic upload progress with a live inline visual document/image preview so users confirm it is the exact file intended |
| 38 | Relying solely on a distant bottom-corner toast for feedback on an inline popover or button click | Render immediate local proximity feedback directly on or anchored right beside the triggering button (e.g., inline morph or nearby floating pill) |
| 39 | Command palettes, dropdown menus, or multi-select chips teleporting abruptly in/out of position | Smooth open AND close motion: shared-element glide from clicked search trigger to center palette, slot-rolling dropdown selection, and playful FLIP chip flight |
| 40 | Ambiguous initials-only avatar circles or unaligned proportional numerals in data tables (where `$24,000` looks wider than `$14,500`) | Hover full-name tooltips on every avatar circle; true tabular-numeral (`tnum`) font rendering and consistent alignment across numeric table columns |
| 41 | Static sidebar active highlights snapping instantly or capability "demos" that merely glow/border-highlight rows one by one | Gliding liquid-glass active pill that smoothly travels up/down sidebar items (`~480ms–540ms`) + genuine kinetic product mini-demos (sweep + comment drop + checkmark stamp, live FLIP row reordering, toggle flip + button press + local `Copied` morph) |
| 42 | Cool blue-slate / navy dark modes (`#070812`, `#0d1016`, `#0f172a`) with indigo/periwinkle accents or glowing borders | Warm obsidian / neutral charcoal dark surfaces (`#0f0f0d` canvas, `#181714` surface, `#2c2a24` border, `#f3efe6` warm bone ink) paired with warm domain-grounded accents (e.g., muted brass `#d9b677`) and subtle top inner highlights |
| 43 | Static, dead product hero mockups or rigid lifeless Swiss box grids | Living above-the-fold product heroes (gliding liquid-glass tabs, staggered row reveals, clickable checkmarks, live counters) and kinetic Swiss grids (hover/click gliding pill updating a live spec cell) |
| 44 | Sticky split scrollytelling whose pinned visual just swaps static text blurbs explaining the left column | Pinned right-hand stage displaying real animated miniature product visuals (ink sweeps, fanning cluster cards, live status badges) paired with a connected active-enlarging step bar (`1 ━━ 2 ━━ 3`) |
| 45 | Jarring hard-cut full-bleed black stripes slapped abruptly between light sections | Smooth scroll-driven ambient luminance transition (`Warm Paper ↔ Warm Obsidian`) framing the dark focal showcase inside a clean inset rounded architectural container |
