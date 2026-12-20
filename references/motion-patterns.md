# Motion & Interaction Patterns

Animations should feel poised, physical, and unhurried — never frantic, arbitrary, or distracting. Always include a `@media (prefers-reduced-motion: reduce)` fallback that disables transforms/transitions while keeping all content immediately visible.

---

## 0. Motion Physics & Easing Palette

Match the easing curve deliberately to the component's physical role:

| Feel | Timing & Curve | Best Used For |
| :--- | :------------- | :------------ |
| **Linear** | Continuous / `linear` | Real-time progress fills, scroll-linked scrubbing, countdown drains — never for general UI entrance/exit |
| **Snappy Crisp** | `200ms–240ms cubic-bezier(0.2, 0.8, 0.2, 1)` | Buttons, checkboxes, toggle switches, dropdown chevrons, quick state morphs |
| **Poised Silk** | `520ms–950ms cubic-bezier(0.16, 1, 0.3, 1)` | Scroll reveals, drawers, fullscreen sheets, sidebar rail resize, calm layout settles |
| **Playful Spring** | `420ms–580ms cubic-bezier(0.34, 1.4, 0.64, 1)` | Liquid-glass segmented/dock pills, flying multi-select token chips, tactile checkbox pops |

---

## 1. Unhurried Scroll Reveals (Hidden Until Scrolled Into View)

Keep off-screen sections cleanly hidden until the user actually scrolls to them, then unfold calmly:

- **Easing:** `cubic-bezier(0.16, 1, 0.3, 1)` (smooth deceleration, zero overshoot bounce).
- **Duration:** `0.95s` to `1.08s` with `30px–36px` vertical settle (`translateY(34px) → 0`) and `120ms–200ms` stagger between sibling blocks.
- **Observer Configuration:**
  - `threshold: 0.22`
  - `rootMargin: '0px 0px -90px 0px'` (prevents elements barely peeking at the bottom edge from finishing early).
- **State Persistence:** Store revealed section keys in a `Set` so filtering, typing, or pinning inside a component never causes already-seen sections to flash or replay.

---

## 2. Tactile Hover Lift, Icon Micro-Motion & Modal Transitions

- Nav links and primary actions should respond with a crisp vertical lift rather than a flat color swap:
  - `transform: translateY(-2px)` over `240ms–280ms cubic-bezier(0.22, 1, 0.36, 1)`, with subtle tactile press (`scale(0.97)`) on `:active`.
  - Subtle background contrast + soft drop shadow (`0 6px 16px rgba(0, 0, 0, 0.28)` on dark, soft crisp elevation on light).
  - Action icons respond smoothly on hover: directional arrows glide `translateX(3px)` and creation `+` icons rotate cleanly (`rotate(90deg) scale(1.08)` over `320ms`), with an optional subtle micro-delight where every **3rd hover** spins `+` a crisp **`360deg`** (`540ms cubic-bezier(0.22, 1, 0.36, 1)`).
- **Focused Cursor Spotlights (Card Hover):** Keep pointer-tracking card highlights tight, crisp, and restrained near the cursor (`~150px–175px` focused radius, slightly higher clarity right under the pointer with soft gentle damping rather than a huge washed-out halo chasing across the entire surface).
- **Action Modals, Slide-Over Drawers & Popovers:** Never let overlays snap abruptly in or out. Animate modal backdrop opacity (`~260ms`) together with a crisp lift + scale reveal (`translateY(16px) scale(0.95) → 0 / 1` over `~320ms`), and slide right inspector drawers smoothly from `translateX(100%) → 0`. For centered anchored popovers (`left: 50%; transform: translateX(-50%)`), **preserve `translateX(-50%)` inside both open and close keyframes/states** so the popover never jumps horizontally during entry, and render button-action confirmations **locally right beside the clicked button**.

---

## 3. Hover-Activated Kinetic Product Mini-Demos (Never Lazy Row-Glows)

For "How it works" or capability preview cards, **never cheat a demo by cycling a static border/background glow across text rows**—every card must perform a **real miniature product interaction** with physical motion and crisp state changes:
- **At rest:** 100% calm and static (no perpetual background noise competing with reading).
- **On `mouseenter`:** Add `.is-demo-active` and run a brisk, unmistakably alive 3–4 beat product sequence (`~600ms–780ms` per beat—never sluggish `1.2s+` dead pauses):
  - *Review / Approval Workflow:* Start all step nodes cleanly neutral at rest; on hover run unhurried `~1.1s–1.25s` beats: left-to-right text highlighter bar sweeps across copy (`scaleX(0 → 1)`) → floating annotation card pops in with author chip → approval badge flips with a tactile box pop + SVG stroke-draw checkmark while advancing a **connected multi-node step progression bar** (`1 ━━ 2 ━━ 3`) where the **active step node visibly enlarges (`scale(1.24)` with soft ring)** as progress arrives on it and settles to a filled checkmark on completion (never an awkward detached loading line floating above labels).
  - *Organization / Sorting Workflow:* Mini sort label slot-rolls (`Budget` → `Status` → `Name`) while miniature table rows **physically FLIP-slide vertically past each other** into their new order and an owner avatar fans out with its name pill.
  - *Instant Share / Access Workflow:* Miniature tactile toggle switch physically flips ON → status indicator turns live → `Copy URL` button physically presses down (`scale(0.95)`), morphs clipboard → green checkmark, and pops a local `Link copied` pill right above the button.
- **Click interactivity:** Allow direct clicks inside every mini-demo (e.g., clicking Approve/Sort/Toggle/Copy triggers the real micro-interaction immediately on demand).
- **On `mouseleave`:** Immediately clear JS timers, remove `.is-demo-active`, and restore the calm static resting state cleanly.

---

## 4. Animated Filter & Grid Reordering (FLIP Pattern)

Never let topic/tag filtering snap instantly. Run a 5-step FLIP pass on the grid container without tearing down the rest of the page:

1. **First:** Snapshot `getBoundingClientRect()` for every visible card. Lock grid `minHeight` briefly to prevent abrupt scroll jumps.
2. **Exit:** Detach excluded cards into `position: absolute` at their exact current coordinates and animate downward + fade out (`translateY(22px) scale(0.97)`, `opacity: 0`, `360ms–420ms`), then remove from DOM.
3. **Reconcile:** Append surviving and newly entering cards in their updated order.
4. **Invert & Play (Climb Up):** For each surviving card whose position changed, invert immediately with `transform: translate3d(dx, dy, 0)` (`transition: none`), force reflow, then glide smoothly to `(0, 0, 0)` over `540ms–580ms cubic-bezier(0.22, 1, 0.36, 1)`.
5. **Enter:** Stagger newly matched cards gently upward from `translateY(24px); opacity: 0` over `500ms–580ms`. Release temporary `minHeight` once settled.

---

## 5. "Title as Main Character" Fullscreen Reading Transition

When clicking a compact tile to read an article or detailed record:

1. **Measure Start:** Read `getBoundingClientRect()` and computed `fontSize` of the clicked card's title element.
2. **Mount Canvas Invisibly:** Render the fullscreen reading view with the target `<h1>` initially at `opacity: 0`, and measure its exact landing `endRect` and computed typography.
3. **Spawn Floating Hero Title:** Position a `position: fixed; transform-origin: 0 0` ghost title at `endRect`, styled with the exact target headline typography, and invert it via GPU `transform: translate3d(dx, dy, 0) scale(startFontSize / endFontSize)` so it starts visually over the card's title.
4. **Stage 1 — Float & Reconstruct (`0ms – 860ms`):**
   - Fade the fullscreen reading surface in smoothly behind (`~620ms`).
   - Animate the floating title cleanly to `translate3d(0, 0, 0) scale(1)` (`~860ms cubic-bezier(0.22, 1, 0.36, 1)`).
5. **Stage 2 — Unhurried Editorial Reveal (`~480ms+`):**
   - Reveal the top bar (`← Back` + actions), metadata, byline, pull-quote, and formatted paragraphs one by one (`0.78s` ease, `120ms` stagger).
   - At `~880ms`, swap `opacity: 1` onto the real `<h1>` and hide the ghost title pixel-perfectly.
6. **Reverse on Close:** When clicking Back (or pressing `Esc`) near the top of the article, smoothly fade the prose away while floating the title gently back down toward its library tile.

---

## 6. Guided Navigation: Anchor Glide vs. Multi-Page View Transitions

- **Single-Page / Marketing / Story Sites (`<a href="#section">`):** Never let anchor links abruptly teleport the viewport:
  1. **Intercept & Measure:** Prevent default hash jump; calculate target Y offset minus sticky navbar clearance (e.g., `80px–88px`) and set `scroll-margin-top` on target sections.
  2. **Smooth Eased Glide:** Animate scroll over `520ms–950ms` proportional to travel distance using `easeInOutCubic` (falling back to instant jump when `prefers-reduced-motion` is enabled).
  3. **Subtle Arrival Highlight:** Once the scroll settles, apply a temporary `.is-arrived` class (`~1.3s`) to the section's header or focal panel that plays a brief, restrained accent halo/wash (`0% → 28% peak → 100% fade`) so the user's eye locks effortlessly onto the arrived section without clutter.
- **Multi-Page Apps & Dashboards:** Keep sidebar/navbar buttons navigating to **dedicated pages or routed views** rather than collapsing the whole app into one scrolling page. Pair sidebar selection with a **shared frosted liquid-glass pill (`position: absolute`) that glides smoothly up or down to the clicked item** (`~480ms–540ms cubic-bezier(0.28, 1.22, 0.56, 1)` with subtle mid-flight vertical softness), and animate the dedicated view canvas with an unhurried content cross-settle (`~440ms–500ms cubic-bezier(0.16, 1, 0.3, 1)`, `translateY(10px) → 0`) instead of an abrupt snap.

---

## 7. Tactile Micro-Controls (Checkboxes, Slot-Roll Dropdowns, Liquid Glass Pills & FLIP Chips)

- **Pop + Stroke-Draw Checkboxes (Forms & Tables):** On toggle, pair a crisp box micro-pop (`scale(1) → scale(0.86) → scale(1.08) → scale(1)` over `~280ms`) with a deliberate SVG checkmark `stroke-dashoffset` draw (`~300ms`, delayed `~40ms` behind the fill) so checking feels genuinely physical rather than an instant binary swap.
- **Smooth Open/Close + Slot-Machine Dropdowns:**
  - Animate dropdown panels smoothly **both opening AND closing** (`opacity` + `translateY(-6px)` + `scale(0.97)` over `~200ms–220ms`) instead of snapping `hidden` on close.
  - When selecting a new option, roll the displayed trigger label inside an `overflow: hidden` mask like a calm **slot machine**: selecting an item *lower* in the list slides the old label upward out while the new label rolls up from the bottom; selecting an item *higher* rolls downward from the top. Always clear any in-flight exiting label nodes before spawning the next value so rapid hover/click changes can never overlap stacked text.
- **Liquid Glass Spring Pill (Segmented Tabs & Mobile Docks):** Glide the frosted translucent indicator pill (`backdrop-filter: blur(10px)` + soft inner rim specular highlight) using a gentle spring curve (`~420ms cubic-bezier(0.32, 1.25, 0.6, 1)`) with a brief subtle stretch mid-flight so tab changes feel fluid rather than mechanically straight.
- **Playful FLIP Multi-Select Token Chips:** When clicking an available chip to add it (or clicking `×` to remove it back to the choices pool), capture the chip's `getBoundingClientRect()` first, move it into the target container, invert via `translate3d(dx, dy, 0) scale(0.92)`, and spring-glide it cleanly into its resting slot (`~380ms cubic-bezier(0.34, 1.35, 0.64, 1)`).
- **Shared-Element Command Palette Glide (`Ctrl+K` / `⌘K`):** When launched by clicking an on-page search bar trigger:
  1. Snapshot the trigger's exact `getBoundingClientRect()`.
  2. Mount the centered Command Palette dialog and measure its resting `endRect`.
  3. Invert the palette box via `translate3d(dx, dy, 0) scale(startW / endW, startH / endH)` so it begins pixel-aligned right on top of the clicked search bar, then glide smoothly (`~380ms cubic-bezier(0.22, 1, 0.36, 1)`) to center while the backdrop fades gently in and the command list unfolds underneath.
  4. On close (`Esc`, backdrop click, or selecting a command), fade the result list and **reverse-glide the palette smoothly back into the originating search bar trigger's exact `getBoundingClientRect()`** (`translate3d(dx, dy, 0) scale(sx, sy)`, `~340ms cubic-bezier(0.22, 1, 0.36, 1)`) before hiding — never snap it shut abruptly.

---

## 8. Hero Depth, Scroll-Driven Storytelling & Polarity Transitions

- **Multi-Plane Layered Hero Parallax:** Separate background architectural layer (`-10px`), midground copy (`+4px`), and frosted foreground card (`+18px`) via lightweight GPU `translate3d` driven by normalized pointer position or scroll progress (`transition: transform 0.2s ease-out`), resetting smoothly to `0` on leave and disabled under `prefers-reduced-motion`.
- **Sticky Split Scrollytelling:** Pin a calm right-hand visual frame (`position: sticky`) beside scrolling narrative chapters. Drive a **connected 3-node active-enlarging step bar** (`1 ━━ 2 ━━ 3`) and cross-morph between **genuine animated miniature product scenes** (ink highlight sweeps, staggered fanning cluster columns, live status badges) as each chapter crosses center viewport — never swap bare text blurbs.
- **Scroll-Linked Progress Hairline + One-Way Reading Reveals:** Render a razor-thin `2px–3px` top reading progress line scaled linearly (`scaleX(scrollRatio)`) paired with calm `~0.78s–0.98s` one-way paragraph & pull-quote reveals that lock permanently visible once read.
- **Smooth Surface Polarity Shift (Light → Warm Obsidian → Light):** Instead of slapping an abrupt hard-edge dark stripe between light sections, smoothly transition the surrounding canvas background (`~580ms cubic-bezier(0.16, 1, 0.3, 1)`) from Warm Paper (`#f5f4f0`) into Warm Obsidian (`#10100e`) as an **inset rounded dark showcase frame** scales gently from `0.96 → 1` into center view, then smoothly return to light below.
- **Horizontal Snap Showcase Strip:** Use `scroll-snap-type: x mandatory` cards with hidden scrollbars, crisp `← / →` controls, and spring-morphing active dot pills (`8px → 24px`) to vary vertical scroll rhythm cleanly.

---

## 9. Kinetic Action Buttons, Two-Beat Before → After Transitions & AI/Media Motion

- **Alive Kinetic Action Buttons (No Static Text Swaps or Clipped Flex Labels):**
  - Protect every action button with `flex-shrink: 0` (and `flex: 1; min-width: 0` on adjacent inputs) so labels and icons never clip inside flex rows.
  - Give primary and secondary action buttons purposeful tactile life: a restrained directional sweep wash (`::before`, `380ms cubic-bezier(0.22, 1, 0.36, 1)` — never neon sheen), spring press (`scale(0.965)`), hover icon micro-motion (`→` glides `+3.5px`, `←` pulls `-3.5px`, replay/undo rotates `-165deg`, edit/copy/trash tilts `-12deg`), and an **animated SVG stroke-draw checkmark + spring pop (`scale(0.95 → 1.035 → 1)`)** when completing save, reserve, copy, or sign-in actions.
- **Two-Beat Before → After State Transitions (Never "Blink-and-It-Happened" Swaps):**
  - Whenever an action replaces a container's "Before" state with an "After" confirmation or result view (e.g., deleting a workspace in a Danger Zone, archiving a record, submitting a form, finishing an onboarding step, or clicking Restore/Undo), **never swap the DOM instantaneously in a single frame**:
    1. **Departing Exit Beat (`~220ms–240ms`):** Smoothly fade and gently compress the outgoing "Before" card (`opacity: 0; transform: scale(0.97) translateY(-6px)`).
    2. **Arriving Enter Beat (`~380ms–420ms`):** Mount the "After" card with a poised upward settle (`opacity: 0 → 1; transform: translateY(10px) scale(0.975) → 0 / 1`), spring-popped status icon (`stroke-dashoffset` draw, `+80ms` delay), and staggered headline/action reveal (`+60ms` / `+140ms`).
    3. **Symmetric Reverse:** Animate Undo / Restore transitions with the same graceful two-beat exit → enter rhythm.
- **Fluid Word-Reveal AI Streaming & Quiet Thinking Shimmer:**
  - Reveal streamed tokens gently (`translateY(3px) → 0; opacity: 0 → 1` over `220ms`), inserting **explicit text-node spaces between word spans** so `inline-block` elements never collapse inter-word spacing mid-stream, and drop inline citations (`[1]`, `[2]`) live in place to prevent any end-of-stream text flash.
  - Animate quiet thinking traces using a subtle monochrome `background-clip: text` luminance wave while stepping sequentially down a vertical connecting rail into stroke-draw checkmarks.
- **Directional Lightboxes, Persistent Wizard Steppers & Horizontal Sliding Showcases:**
  - When paging inside a media lightbox (`←` / `→` / dot pills), animate plates directionally (`plateSwapNext` / `plateSwapPrev`, `±22px` over `380ms`) paired with spring-expanding dot indicators (`8px → 24px`) while keeping the modal backdrop rock-steady without re-flashing.
  - Inside multi-step wizard modals, keep the stepper rail & step nodes **mounted persistently** across step changes so rail width fills smoothly (`0% → 50% → 100%`) and active circles enlarge organically while only the inner step body slides directionally (`±22px`) — and animate modal close (`scale(1 → 0.94)`, backdrop fade) symmetrically with modal open.
  - For auto-cycling product showcase galleries (such as the right panel of a 50/50 split sign-in screen), mount all slides inside a real horizontal **`overflow: hidden` flex carousel track** gliding physically side-to-side (`translate3d(-idx * 100%, 0, 0)` over `640ms` with subtle depth scale), driven by clickable linear progress bars that pause seamlessly on `:hover`.

---

## 10. Data Viz Transitions, Variant Cross-Morphs & Payment Confirmations

- **Persistent Chart DOM & Smooth Data Morphs:**
  - Animate area/line paths drawing smoothly left-to-right (`stroke-dashoffset` over `~850ms`) when switching timeframes (`7D / 30D / 90D`), keeping SVG `viewBox` matched to container width and X-axis text in native HTML so tooltips track crisply along hairlines without stretched typography.
  - Keep bar-chart and ring-chart DOM nodes **mounted persistently** across clicks and period toggles: clicking a bar triggers a spring `scaleY` bounce (`0.92 → 1.07 → 1`) and focal tint shift; toggling ring periods (`Q3 ↔ Q4`) smoothly interpolates `stroke-dasharray` / `stroke-dashoffset` (`680ms`) paired with an eased numeric odometer center readout (`~320ms`).
- **Mechanical Water-Meter KPI Digit Reels & Alive Card Hover:**
  - Render KPI headlines using per-digit vertical `0–9` reel columns (`.meter-digit` masked vertically at `1.15em` containing `.meter-reel` shifted via `translateY(-digit * 10%)`). Roll smoothly on initial mount (`~620ms` with `~40ms` per-digit stagger synced to sparkline draw-in) and flip briskly (`~280ms`) during live pointer scrubbing across dates — cancelling any prior animation frame cleanly so hover never fights mount transitions.
  - Pair KPI hover with subtle `-4px` lift, a soft cursor-tracking radial sheen (`--mx` / `--my`), thickened sparkline stroke, pulsing dot halo ring, and a floating edge-clamped date pill above the active data point.
- **Slot-Rolling Pricing, Smooth Upward Bag Collapse & Odometer Subtotals:**
  - Use the anti-overlap slot-roll mask (clearing any exiting nodes before appending the next value) for `Monthly ↔ Annual` SaaS price transitions, and ease bag subtotals smoothly across `~340ms` on quantity changes or item removal.
  - When removing an item from a shopping bag or dynamic stack, **never snap sibling items upward**: lock the departing item's explicit pixel height (`el.style.height = el.offsetHeight + 'px'`), force reflow, then smoothly collapse `height: 0`, vertical `padding: 0`, `border-top/bottom-width: 0`, and negative `margin-bottom` (cancelling the parent flex `gap`) alongside `translateX(24px); opacity: 0` over `~320ms cubic-bezier(0.22, 1, 0.36, 1)` so items below glide smoothly upward before DOM removal (and animate restored **Undo** items back in).
- **Layered Product Variant Cross-Morph:**
  - When toggling finishes or editions, cross-slide the incoming plate (`scale(0.95) translateX(16px) → scale(1) translateX(0)`, `480ms`) while receding the departing layer (`scale(1.04) translateX(-16px)`, `360ms`) beneath a subtle diagonal specular glint sweep (`650ms`).
- **Delayed Promo Validation + Google Pay-Style Payment Confirmation:**
  - Give promo code `Apply` actions a realistic server-read pause (`~650ms–750ms` spinner `"Checking"`) before popping `✓ Applied` with a subtle **neutral-ink confirmation halo** (preventing green overload across neighboring controls) and revealing the discount strip.
  - For checkout `Pay` buttons, favor a **Google Pay-style crisp confirmation morph** over sluggish multi-second progress bars: brief `~520ms` confirming spinner → pill radius morph + SVG circular ring draw (`440ms`) + stroke-draw checkmark + soft expanding confirmation ripple → clean Two-Beat Exit → Enter transition into the Order Receipt.

---

## 11. Flagship Launch Scrubbing, Workspace Drag-Drop & Unhurried Row Dismissals

- **Scroll-Scrubbed Launch Reveals (`rAF`-Throttled `0 → 1`):**
  - Pin a full-viewport hardware showcase inside a `240–280vh` chapter and compute normalized scroll progress `p` inside `requestAnimationFrame`. Cross-dissolve and scale teaser → illuminated reveal layers continuously while stepping keynote beat captions and a clickable vertical progress rail.
- **Kanban Drop Landing, Cross-Column FLIP & Unhurried Calendar Slides:**
  - During drag-and-drop, dynamically reposition a dashed `.kanban-drop-slot` above or below whichever sibling card's vertical midpoint the pointer crosses. On drop, animate the placed card with a tactile spring landing settle (`translateY(-10px) scale(1.04) rotate(-1.4deg) → 0`, `520ms`) and bump the target column count badge; on button-driven column advances, fly the card across columns using FLIP (`getBoundingClientRect` before/after).
  - Slide week/month calendar grids directionally at an unhurried **`~650ms–700ms`** (`±42px`, `cubic-bezier(0.22, 1, 0.36, 1)`) so users effortlessly follow temporal direction, and pop event detail cards directly adjacent to the clicked block (`scale(0.92) → 1`, `280ms` spring).
- **Unhurried Swipe-Tray & Slide-Off Notification Dismissal:**
  - Open icon-only row action trays (`⋯` click or left swipe) with a calm **`~500ms–540ms`** silk glide.
  - Dismiss notification rows in two distinct, legible beats (never blazingly fast): first **slide horizontally off-screen (`translateX(-112%); opacity: 0` over `~580ms`)**, then **smoothly collapse the leftover row height & flex gap (`~420ms`)**. For bulk `"Mark all read"`, stagger each row's horizontal slide-off by **`~130ms`** before transitioning into the framed empty caught-up state.
- **In-Place Comment Endorsements & Smooth `@Mention` Popovers:**
  - Transition `@Mention` pickers symmetrically (`opacity` + `translateY(8px) scale(0.95) → 0 / 1`, never abrupt `display: none`), spring-enter newly posted comments, and mutate endorsement chip state & counters **in-place** so burst pops (`scale(0.9 → 1.1 → 1)`) and vertical number flips complete cleanly without DOM resets.
