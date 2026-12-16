# Motion & Interaction Patterns

Animations should feel poised, physical, and unhurried — never frantic, bouncy, or distracting. Always include a `@media (prefers-reduced-motion: reduce)` fallback that disables transforms/transitions while keeping all content immediately visible.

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
  - Action icons respond smoothly on hover: directional arrows glide `translateX(3px)` and creation `+` icons rotate cleanly (`rotate(90deg) scale(1.08)` over `320ms`).
- **Action Modals & Creation Dialogs:** Never let create/form dialogs pop abruptly in or out. Animate backdrop opacity (`~260ms`) together with a crisp subtle dialog lift + scale reveal (`translateY(16px) scale(0.95) → translateY(0) scale(1)` over `~320ms–340ms cubic-bezier(0.22, 1, 0.36, 1)`), reversing cleanly on close (`~220ms`).

---

## 3. Hover-Activated Looping Interactive Mini-Demos

For "How it works" or capability preview cards:
- **At rest:** 100% calm and static (no perpetual background noise competing with reading).
- **On `mouseenter`:** Add `.is-demo-active` to run a crisp, looping 3.5s–4.5s product demonstration (e.g., text highlight sweep → note pop-in → saved badge; incoming item filing into topics with count bump; live character-by-character typing with instant match highlight).
- **Click interactivity:** Allow lightweight clicks inside demos (e.g., clicking a topic row files an item directly into it, or clicking replays the capture sequence).
- **On `mouseleave`:** Immediately clear JS timers, remove `.is-demo-active`, and restore the calm static state cleanly.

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
- **Multi-Page Apps & Dashboards:** Keep sidebar/navbar buttons navigating to **dedicated pages or routed views** rather than collapsing the whole app into one scrolling page. Use a brief, calm content cross-fade / subtle upward settle (`~240ms–320ms`) when switching views.
