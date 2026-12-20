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

---

## 6. Approved Button Personalities & Lifecycle States
- **Approved Hover Personalities:**
  - *Classic Lift + Arrow Glide:* Solid accent primary, subtle `2px` lift, soft shadow, trailing arrow glides `+3px`, crisp `scale(0.97)` press settle.
  - *Directional Ink Sweep:* Outlined secondary button whose solid ink fill sweeps smoothly left-to-right on hover.
  - *Tactile Keycap Press:* Physical bottom edge shadow (`0 3px 0`) that depresses smoothly downward on `:active`.
  - *Rotating `+` Creation:* Solid ink button whose `+` icon rotates cleanly `90deg` on hover — with an optional subtle **`360deg` spin micro-delight on every 3rd hover**.
  - *Editorial Text-Roll Swap:* Pill or calm framed button whose label rolls smoothly upward inside a clipped mask on hover.
  - **Banned:** Purple-to-cyan gradient buttons with neon outer glow, excessive `-4px` float, or glossy diagonal sheen streaks.
- **Inline Lifecycle States:**
  - *Morphing Save → Spinner → Check* and *Zero-Jitter Copy Morph*: Lock `min-width` so button dimensions never twitch during state swaps.
  - *Two-Step Inline Delete Confirm:* First click arms destructive confirmation + inline `Cancel` right in place—no heavy modal interruption.
  - *Content-Bound Progress Fill:* Fill internally based on **real upload/transfer bytes or chunked progress** (`progress` events), pausing honestly while payloads finish rather than faking a flat sweep.

---

## 7. Grouped Left Sidebars, Liquid Glass Controls & Wayfinding
- **Collapsible Left Sidebar Rail:**
  - When a sidebar holds `5+` destinations, **divide links into clearly labeled subsections** (e.g., *Workspace*, *Operations*, *System*) with deliberate vertical spacing between groups so related tools visibly belong together.
  - Drive the active item highlight with a shared **frosted liquid-glass selection pill** (`position: absolute` behind the links) that **glides smoothly up or down** to the selected link (`~480ms–540ms` soft spring, seamlessly crossing subsection gaps) paired with an unhurried `440ms–500ms` content cross-settle—never an abrupt instant background swap.
  - Collapse smoothly to an icon-only rail (`~60px–72px`), **stacking the brand logo mark and expand toggle vertically (`flex-direction: column; align-items: center; gap: 10px`)** so the toggle never overlaps the company mark, converting subsection headers into quiet hairline dividers, and revealing delayed hover tooltips for icon labels.
- **Segmented Tabs & Mobile Bottom Docks (Liquid Glass Selection):**
  - Upgrade sliding active pills in segmented tabs and 4-item mobile bottom docks with a subtle **liquid glass** surface: translucent frosted fill (`backdrop-filter: blur(10px) saturate(140%)`), delicate specular top/inner border highlight (`inset 0 1px 0 rgba(255,255,255,0.45)`), and soft ambient depth gliding on a gentle spring curve.
- **Top Navbar & Pagination:**
  - Anchor top nav links left with a gliding active underline; give numeric pagination a calm, gliding or subtle fade transition between active pages (never an abrupt harsh flash/glow).

---

## 8. Forms, Upload Previews, Tables, Skeletons & Supporting Chrome
- **Input Validation:** Put a concrete format example directly inside the `placeholder` (e.g., `name@studio.com`), leaving error messages short and direct (*"Enter a valid email address"*) paired with a subtle horizontal micro-shake.
- **File Upload Dropzones:** Show **realistic content-bound upload progress** followed by an **actual visual preview of the document/image** (rendered thumbnail, PDF page preview card with visible content, or file preview strip) so the user can visually confirm they picked the right document rather than trusting a bare filename.
- **Layout-Faithful Skeletons:** Structure every skeleton block (`avatar/icon`, headline bar, body line count and widths) to match the exact geometry of the real loaded content 1:1.
- **Data Tables & Status Indicators:**
  - Animate row selection checkboxes (crisp box pop + SVG stroke-draw).
  - Render numeric/currency columns using a **true tabular-numeral (`tnum`) font** with consistent font size, weight, and right alignment so equal-digit numbers (`$24,000`, `$14,500`, `$31,500`) share identical character widths and align down to the pixel. *(Note: fonts like DM Sans lack OpenType `tnum` tables—pair numeric cells with a `tnum`-capable sans like Inter or system-ui.)*
  - Use calm tonal status dots + crisp text instead of loud neon rainbow pills.
- **Hover Fan-Out Avatar Stacks:** Gently fan overlapping avatars apart on hover and **always display a crisp floating full-name tooltip directly above the hovered avatar** so duplicate or unfamiliar initials (`DB`) are instantly identifiable.
- **Inline Popovers, Empty States, Alerts & Footers:**
  - Center anchored popovers cleanly without transform-override jumps, and show action feedback (e.g. *"Copied"*) **right beside or on the triggering button** instead of forcing the user to look at a distant bottom-corner toast.
  - Keep empty states calm and architectural (minimal SVG icon + plain copy + one action), inline alerts framed with full subtle `1px` borders (zero thick left stripes), and pricing pairs anchored by a **single color-inverted focal tier**.

---

## 9. Approved Surface Systems & Material Depth Vocabulary
- **Curated Surface Palettes (Pick One per Product):**
  - *Warm Architectural Paper (Light):* `#f5f4f0` stone canvas, `#ffffff` elevated cards, `#dfddd4` hairlines, `#141816` ink, `#165b46` deep pine accent.
  - *Crisp Swiss Studio (Light):* `#f7f8fa` cool alabaster canvas, `#ffffff` surfaces, `#e1e5ed` sharp borders, `#10131a` ink, `#1d4ed8` focused cobalt accent.
  - *Archival Cream & Terracotta (Light):* `#fbf8f2` cream canvas, `#f2ece0` recessed surfaces, `#1c1917` warm espresso ink, `#b54524` terracotta focal accent.
  - *Warm Obsidian & Brass (Dark):* `#0f0f0d` warm charcoal canvas (zero blue/navy tint), `#181714` raised card, `#2c2a24` quiet border, `#f3efe6` warm bone ink, `#d9b677` muted brass accent, subtle `inset 0 1px 0 rgba(255,255,255,0.05)` top light catch, and subtle custom dark scrollbars (`scrollbar-width: thin` with muted border-colored thumbs so bright default OS scrollbars never clash).
  - **Banned Dark Modes:** Do not use cool blue-slate / navy-graphite (`#0d1016`, `#0f172a`, `#070812`) with indigo/periwinkle or neon purple-cyan accents.
- **Approved Material Depth Treatments:**
  - *Pure Hairline Architectural:* Zero drop shadows; hierarchy built purely from `1px` crisp borders and 3-step luminance contrast.
  - *Soft Tactile Elevation:* Dual-layer whisper-soft ambient shadows + subtle `1px` top inner highlight lifting cards softly off paper.
  - *Frosted Liquid Glass:* Real `backdrop-filter: blur(14px–16px) saturate(160%)` + crisp specular rim reserved strictly for floating controls, active pills, navbars, and overlays over real depth.
  - *Paper Grain + Recessed Wells:* Ultra-subtle inline SVG grain (`opacity: 0.03–0.05`) paired with softly inset trays housing raised tactile pills.

---

## 10. Six Distinct Non-Template Hero Compositions
Pick a hero structure authentically matched to the product rather than repeating one default split:
1. **Editorial Magazine Spread:** Masthead hairline header (with issue/date), oversized expressive serif headline (with italic accent word), and a framed architectural art/photo spread with clean figure caption on the right.
2. **Kinetic Swiss Poster Grid:** Visible architectural grid cells (`headline | interactive 01–03 index | live spec readout | action cell`) where hovering/clicking index rows glides a clean highlight pill and updates the spec readout smoothly.
3. **Living Product-First Canvas:** Compact confident headline + CTA above a framed live interactive app viewport right above the fold — featuring **gliding liquid-glass mini tabs, staggered animated row reveals, clickable checkmarks, and a live progress/counter card** (never a dead static screenshot).
4. **Atmospheric Framed Visual Opener:** Rounded full-bleed framed visual stage with a calm natural scrim, editorial headline anchored bottom-left, and crisp contrasting CTA anchored bottom-right (ideal for physical products, hospitality, audio, food/drink).
5. **Intentional Centered Manifesto:** Reserved exclusively for focused single-thesis products or manifestos — generous vertical whitespace, calm balanced serif statement, one poised CTA, and a compact pill/grounding bar underneath.
6. **Multi-Plane Layered Depth Hero:** Three independent visual planes (subtle architectural background grid, midground typography, frosted foreground metric card) responding gently to cursor movement or scroll parallax with zero dizzying 3D tilt.

---

## 11. Mobile Ergonomics & Touch Patterns
- **Frosted Liquid-Glass Mobile Menu Drawer:** Pair an animated 2-line → `×` hamburger button with a floating rounded translucent drawer (`backdrop-filter: blur(22px) saturate(190%)`, crisp top/side specular rim) positioned over real color/tonal depth so the frosted blur is genuinely visible. Stagger menu link reveals and glide a frosted glass selection pill smoothly between active/hovered links.
- **Tactile Bottom Action Sheet:** Replace awkward top-corner mobile dropdowns with a rounded thumb-reachable bottom sheet featuring a subtle grab handle, grouped action rows, and a hairline-separated destructive row. Tapping an action flashes immediate row confirmation (`~150ms`), closes smoothly, pulses the affected item card, and slides in a prominent confirmation banner (including an **Undo** action for destructive operations like Archive).
- **Responsive Table-to-Card Collapse:** On narrow viewports (`≤ 640px` / `375px`), collapse dense multi-column tables cleanly into breathable stacked cards with zero horizontal scrolling, pairing title + right-aligned `tnum` value on top and calm dot status + date beneath a thin hairline.
- **Thumb-Zone Sticky Mobile Action Bar:** Anchor key pricing and primary CTA buttons inside a floating frosted liquid-glass bottom bar reachable by thumb. Elevate the bar subtly as the user scrolls past hero media, animate bookmark toggles with spring fill, and morph the CTA through spinner → animated SVG stroke-draw checkmark while updating any live availability count.

---

## 12. Auth & Onboarding Flows
- **Balanced 50/50 Split Editorial Sign-In:** Divide desktop split auth screens into an even **`1fr 1fr`** balance, **horizontally centering the left form container (`max-width: 420px; margin: auto;`) inside its 50% pane** (keeping labels/inputs left-aligned inside it so wide monitors never leave an awkward empty chasm). Place concrete format placeholders (`name@studio.com`), plain **"Password"** labeling, show/hide password toggle, gentle horizontal error shakes, and kinetic `Sign in →` buttons on the left; use the right Warm Obsidian panel for a **true horizontal sliding product gallery** (`overflow: hidden` track gliding `translate3d(-idx * 100%, 0, 0)`, hover-pausable clickable progress bars) paired with a compact **live tabular product statistics strip** (e.g., active rooms/retainers, sign-off rate, response speed).
- **Integrated Password Strength + Live Criteria:** Skip bulky separate 4-segment bars underneath the password input. Instead, communicate strength **directly inside the password field itself** (smooth border tint, soft glow wash, thin `2.5px` integrated bottom fill line, and quiet status label `Weak / Fair / Good / Strong` on the `Password` label row) paired with the 4 live stroke-draw criteria checkmarks (`10+ characters`, `Uppercase letter`, `Includes a number`, `Symbol or hyphen`) cleanly below.
- **Multi-Step Onboarding Wizard (Persistent Zero-Overlap Stepper):** Use a connected `1 ━━ 2 ━━ 3` stepper kept **persistently mounted across step transitions** (never rebuilding its DOM on click!) so the connecting rail smoothly fills `0% → 50% → 100%`, the active circle enlarges (`scale(1.24)`), completed nodes draw SVG checkmarks, **every step circle uses a 100% opaque surface fill plus a solid surface halo (`box-shadow: 0 0 0 5px var(--surface)`)** so the rail never bleeds behind numbers, and step bodies glide directionally left/right inside an animated open/close modal.

---

## 13. Settings, Inline Edit & Restrained Danger Zone
- **Categorized Settings + Slide-Up Unsaved Changes Bar:** Drive left category navigation with a gliding frosted liquid-glass active pill and subtle dirty indicator dots on modified tabs. Editing any input, select, or toggle smoothly slides up a frosted bottom `Unsaved changes` bar with kinetic `Discard` (undo icon) and `Save changes` (spinner → stroke-draw check + brief confirmation flash before gliding cleanly away).
- **Inline Click-to-Edit Fields:** Always show a **fixed, visible pen icon affordance at rest** on every inline-editable row so editability is immediately obvious without requiring hover; brighten and tilt the pen gently on hover, open an inline input + `Save`/`Cancel` (`Enter`/`Esc`) smoothly, and show a brief inline `Saved ✓` confirmation pill right beside the updated row.
- **Restrained Danger Zone:** Frame destructive settings with a clean full `1px` muted red-tinted perimeter border (never a sloppy thick colored left stripe). Pair a `flex: 1; min-width: 0` type-to-confirm input with a `flex-shrink: 0` destructive button that smoothly transitions from locked → armed trash icon with a spring pop once the confirmation string matches, followed by a **two-beat exit → enter state transition** into the post-action confirmation card.

---

## 14. Anti-Slop AI / Chat UI & Media Framing
- **Editorial Chat Thread & Live Streaming:** Keep user messages restrained and assistant replies clean and typographic. Stream words smoothly with subtle fade-lift animation while inserting **explicit text-node spaces** between spans (never letting `inline-block` collapse spaces!) and reveal interactive inline numbered citations (`[1]`, `[2]`) live in place with jump-free centered source popovers and hover-visible kinetic `Copy` / `Regenerate` actions.
- **Calm Thinking / Working Trace (Ban AI Slop Badges):** Present reasoning inside a quiet collapsible hairline disclosure row with a gentle dot pulse, subtle monochrome text-luminance shimmer while working, live elapsed seconds, and a vertical connecting rail ticking steps into stroke-draw checkmarks. Never ship bouncing `✨ 🤖` rainbow neon pills.
- **Tactile Prompt Composer Bar:** Combine an auto-growing textarea, spring-popping removable file chips, an anti-overlap slot-rolling mode selector (`Fast / Balanced / Deep`), subtle sweeping progress hairline during generation, and a tactile `Send ↔ Stop` circular morph button.
- **Media Gallery, Lightbox, Drag Compare & Scrim Cards:**
  - *Fixed-Frame Hover Zoom + Lightbox:* Lock gallery thumbnails to uniform ratios (`4:3`) with bounded interior zoom + subtle light glint on hover (zero neighbor shift); open a centered modal lightbox with **directional slide transitions** (`←` / `→` / `Esc`), animated icon controls, and expanding plate dots.
  - *Interactive Before / After Drag Slider:* Use `setPointerCapture` pointer dragging + `ArrowLeft`/`ArrowRight` keyboard accessibility + `clip-path` scrubbing for smooth 60fps comparisons.
  - *Aspect-Ratio Media Card Discipline:* Lock editorial visual cards (`16:9` / `4:3` / `1:1`) and ensure white overlay text stays legible via a **smooth bottom dark gradient scrim** (`linear-gradient(to top, rgba(15,15,13,0.84) 0%, rgba(15,15,13,0.36) 44%, transparent 100%)`) — never slap harsh opaque solid-black text boxes over visuals.

---

## 15. Data Visualization, KPI Sparklines & Calendar Heatmaps
- **Area & Line Charts (Zero Stretched Text + Visible Markers):** Match the SVG `viewBox` cleanly to the container's pixel width (NEVER place `<text>` inside a `preserveAspectRatio="none"` SVG!), render X-axis labels in crisp native HTML beneath the chart, display permanent round data-point circles at rest so users don't have to hunt blindly, and pair cursor scrubbing with a hairline crosshair + edge-clamped floating tooltip.
- **Restrained Vertical & Horizontal Bar Charts:**
  - *Vertical Bars (`≤ 8` bars):* Use calm monochrome neutral bars with **one focal accent bar** (never neon rainbow gradients). Display compact direct tabular amounts (`$44.2k`, `$88.2k`) directly above every bar at rest, keep bar DOM nodes persistently mounted so clicking any bar plays a crisp `scaleY` spring pop + live MoM comparison header, and expand the focused bar's pill to its exact figure.
  - *Horizontal Breakdown Bars:* Pair clean left category labels + right-aligned `Inter` `tnum` dollar/percentage readouts directly above crisp rounded tracks with FLIP sorting (`Highest first` ↔ `A–Z`).
- **4-Slice Interactive Ring / Donut Chart:** Cap categorical rings to **4 harmonious tones** (`--chart-1` through `--chart-4` in [starter-tokens.css](./starter-tokens.css)). Keep `<circle>` arcs mounted persistently across period toggles (`Q3 ↔ Q4`) so `stroke-dasharray`/`stroke-dashoffset` sweep smoothly into new proportions, pair with an odometer-ticking centered percentage + quarter delta, and render mini proportional fill bars inside each interactive legend row.
- **KPI Stat Trio with Mechanical Water-Meter Digits & Alive Full-Bleed Sparklines:** Combine **one color-inverted focal KPI card** with two quiet neutral tiles. Render KPI figures using **mechanical water-meter vertical `0–9` digit reels** (`.meter-digit` / `.meter-reel`) that roll smoothly on mount and live pointer scrub rather than sitting frozen. Make hover genuinely alive (subtle `-4px` lift, soft cursor-tracking radial sheen, thickened curve, pulsing dot halo + floating date pill), and anchor each card's lower edge with a **full-bleed smooth cubic-Bezier area sparkline** (`~72px–80px` tall, `12–16` realistic data points, translucent gradient fill, subtle dashed reference baseline, and `8–10px` right inset so the live trailing dot never clips).
- **Real-Calendar Single-Hue Activity Heatmap + Interactive Legend:** Anchor contribution/cadence heatmaps to real calendar dates (deduplicated `Oct / Nov / Dec` month headers appearing strictly once per month, `Mon / Wed / Fri` weekday labels aligned directly to the 7 grid rows, formatted `Thu, Dec 10, 2026 · 4 revisions` hover readouts) in a single-hue tonal ramp paired with a compact 3-metric progress strip. Give `.heat-grid` safe breathing padding (`overflow: visible` on desktop, `scale(1.12–1.14)` + `box-shadow` ring) so hovering outer squares never clips or spawns a phantom horizontal scrollbar, and **always place a `Less … More` intensity legend underneath** explaining the exact scale (with swatch hover filtering matching days).
- **Zero-Data → Layout-Faithful Skeleton → Loaded Chart Flow:** Handle empty accounts with a framed architectural emblem icon (`.empty-emblem`) inside a dashed panel + plain CTA; structure chart skeletons **1:1** to mirror value pills, bar proportions, and month axis labels; and transition cleanly into real direct-labeled interactive charts.

---

## 16. SaaS Pricing, Billing Toggles, Variants & Checkout Flows
- **Monthly ↔ Annual Billing Toggle with Slot-Rolling Prices:** Pair a frosted liquid-glass segmented toggle (`Monthly` ↔ `Annual · Save 20%`) with **anti-overlap slot-rolling tabular prices** (`$29 ↔ $23`), highlighting **only one color-inverted focal tier** (*Studio*, with calm typographic `"Recommended"` kicker — zero `"🔥 MOST POPULAR"` or fake urgency banners).
- **Scannable Feature Comparison Matrix:** Group capability rows under quiet section dividers and include a live `"Highlight differences only"` checkbox that gently dims (`opacity: 0.28`) identical baseline rows so buyers immediately spot upgrade differences.
- **Calm Usage Metering:** Show clear tabular capacity (`14 / 20 rooms`), transitioning smoothly into warm amber (`≥ 80%`) and muted crimson (`100%`) with an inline upgrade action rather than panicked interruption modals.
- **Tactile Product Variant Swatches & Slide-Over Shopping Bag:**
  - *Variant Cross-Morph:* Switching physical finishes or editions cross-slides incoming hardware renders smoothly over receding plates with a subtle diagonal specular glint sweep (zero abrupt 1-frame image swaps).
  - *Slide-Over Bag Drawer:* Include a free-shipping progress hairline, tactile `− / +` quantity steppers, **smooth upward height-collapse item removal** (collapsing the removed row's locked height, vertical padding, border, and flex gap to `0` as it slides right so orders underneath glide smoothly upward without snapping) paired with an **Undo** banner that animates restored rows back in, and a smoothly ticking **odometer subtotal**.
  - *Empty Bag Discipline:* Whenever item count reaches `0`, render a framed studio bag emblem (`.empty-emblem`) with encouraging guidance and direct recovery CTAs (e.g., browse hardware / quick-add flagship item), and **automatically disable `"Review checkout"` / checkout trigger buttons** until at least one item is in the bag.
- **Checkout Promo Validation + Google Pay-Style Confirmation → Two-Beat Receipt:**
  - Give promo code `Apply` buttons a realistic `~700ms` `Checking…` delay before revealing the discount row and transitioning `✓ Applied` into a **restrained neutral-ink confirmation pop halo** (avoid painting the input, apply button, total, AND Pay CTA all green — keep accent green disciplined for the discount strip and primary `Pay` CTA!).
  - Keep the primary `Pay` confirmation crisp and high-trust via a **Google Pay-style circular ring + stroke-draw checkmark + expanding ripple (`~520ms` verify → pill confirmation morph)** leading smoothly into the **Two-Beat Exit → Enter Order Receipt**.

---

## 17. Flagship Product Launch & Keynote Teaser Grammar
When designing a launch or teaser page introducing a flagship hardware or consumer product, **never fall back to a SaaS catalog, reseller checkout card, or boxed KPI grid**:
- **Minimal Keynote Sub-Navbar (`52–54px`):** Product name + generation tag on the left, quiet chapter anchors (`Overview · Silicon · Display · Performance`) centered or right-grouped, and a single crisp `Reserve` pill — no cart counters, search boxes, or dashboard chrome.
- **Full-Bleed Feathered Hero + Scroll-Scrubbed Pinned Reveal (`240–280vh`):** Open on studio-lit product photography feathered seamlessly into obsidian (`mask-image: radial-gradient(...)`). Scroll progress continuously cross-dissolves teaser profile → full reveal across 3 concise keynote beats paired with a clickable vertical chapter rail.
- **Open Monumental Specs & Comparative Benchmark Bars:** Replace boxed stat cards with open hairline columns featuring mechanical water-meter rolling digits (`16`, `546`, `2.8x`), and pair a frosted workload switcher with uncluttered horizontal comparative bars + one oversized rolling multiplier callout (`Up to 2.8x`).
- **Pre-Order Reservation Modal:** Keep checkout off the theatrical canvas; launch a calm centered reservation modal from `Reserve` CTAs finishing with a Google Pay-style confirmation ring → Two-Beat Launch Pass.

---

## 18. Interactive Workspaces, Kanban, Schedules & Context Menus
- **Flexible Drag-and-Drop Kanban (`W1`):** Calculate pointer midpoint against every sibling card during `dragover` to move a live dashed insertion slot **above or below any card** (supporting both intra-column reordering and cross-column placement). Pair with subtle drag tilt (`1.6–2deg`), spring landing settle + column count bump, cross-column FLIP flight on quick-advance clicks, and inline `+ Add task` input rows.
- **Editorial Week Schedule + Anchored Popover (`W2`):** Navigate weeks with an unhurried directional slide (`~680ms`, `±42px`). Clicking any scheduled block must open a **floating anchored inspector popover directly beside that clicked block** (with active ring, attendees, notes, and quick actions) rather than hiding details below the calendar.
- **OS-Aware Frosted Contextual Right-Click Menu (`W3`):** Keep file/item rows clutter-free by placing secondary actions inside a frosted glass contextual menu (triggered via right-click or overflow icon) that **auto-detects Windows/Linux vs. macOS** shortcuts (`Ctrl+D`, `F2`, `Del` vs. `⌘D`, `↩`, `⌫`) and pairs deletion with an Undo banner.

---

## 19. Editorial Docs, Warm Code Blocks & Scroll-Spy Changelogs
- **Warm-Obsidian Code Block (`D1`):** Use restrained warm-ink syntax tokens (never neon synthwave), a frosted language switcher, clickable line-focus highlight, and a fixed-width zero-jitter `Copy → ✓ Copied` morph.
- **Full-Border Callouts (`D2`):** Frame *Note*, *Tip*, and *Caution* admonitions with subtle full `1px` tonal borders and minimal SVG icons — never thick `border-left: 4–5px` yellow/red stripes or emojis.
- **Scroll-Spy Release Changelog (`D3`):** Pair a scrollable changelog/docs pane (with bottom scroll-tail padding so the final section can always activate) with a left-rail gliding active indicator locked briefly (`~440ms`) during programmatic TOC clicks to prevent flicker.

---

## 20. Notifications, Activity Timelines & Threaded Comments
- **Swipe / Overflow Icon-Only Notification Popover (`A1`):** Keep notification rows (and inbox/mobile list items) clean at rest with a subtle `⋯` overflow button **and** left-drag swipe revealing a **color-coded icon-only action tray** (`Clock / Snooze` warm amber, `Bell-Off / Mute` muted crimson, `Check / Read` pine green with tooltips). Dismiss rows via an **unhurried horizontal slide-off (`~580ms`) → smooth gap collapse (`~420ms`)**, cascade `"Mark all read"` rows off sequentially (`~130ms` stagger), and reveal a framed `.empty-emblem` *"All caught up"* state with Undo.
- **Grouped Chronological Activity Timeline (`A2`):** Group updates under *Today / Yesterday* along a thin vertical hairline, expose full colleague names on avatar hover (`data-name`), and provide a frosted `All / Mentions` filter.
- **Alive Threaded Comments (`A3`):** Animate frosted `@Mention` pickers smoothly on open/close, spring-enter newly posted comments, and update emoji-free endorsement chips (`+1 Helpful`, `Approved`) **in-place** (without rebuilding parent HTML) with burst pop + vertical count roll.

---

## 21. Calm Error Pages, Offline Recovery & Permission Gates
- **Architectural `404` (`E1`):** Use a framed `.empty-emblem` icon, plain-English headline, and a live instant quick-jump route filter — zero sad robot clipart.
- **Graceful Offline & Rate-Limit Recovery (`E2`):** Present non-panicked status bars confirming drafts are safe, showing an automatic retry countdown + kinetic `"Retry now"` button that transitions via a Two-Beat swap back into the synced state.
- **Restrained Permission Gate (`E3`):** Replace harsh red `403 FORBIDDEN` screens with a calm locked `.empty-emblem`, clear owner attribution, and a 1-click `"Request access"` flow (`Sending… → ✓ Sent` → Two-Beat confirmation card).
