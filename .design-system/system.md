# Design System

This file records the design rules of the Effektive site. The values come from `:root` in `public/site.css`. When a rule changes, update this file in the same commit.

## Direction

**Personality:** Boldness and clarity. Large display type carries each screen. Text has no decoration.

**Foundation:** Warm neutral. White page sheet, warm grey surfaces, and deep navy ink.

**Depth:** Surface tints. Bands of `--bg`, `--surface`, `--ink`, and `--field-light` separate content. Only code figures, the page sheet, and the open mobile contents have a shadow. The open contents covers the page, so `--overlay-shadow` gives it a 1px ring and a small lift.

## Tokens

### Color

```css
--bg: #ffffff;          /* page sheet */
--surface: #f4f4f2;     /* alternate sections, panels */
--ink: #1f2b4d;         /* text, dark bands */
--muted: #5b6275;       /* labels and notes; 5.53:1 on --surface */
--accent: #f7941d;      /* primary button, active state, comets, glow */
--accent-ink: #1f2b4d;  /* text on --accent */
--focus-ring: #b45f00;
--field-light: #e3e1dc; /* table heads, exercises, footer */
--code-bg: #141d34;
--code-ink: #f4f4f2;
```

The accent is the only saturated hue. Use it for one primary action per view and for active states.

### Typography

Font: Bricolage Grotesque, a variable font with weights 200 to 800. Code uses `--font-code` only in `pre` and `code`.

| Role | Size |
| --- | --- |
| Small | `--small` 14px |
| Body | `--body` 18px, 16px below 800px |
| Lead | `--lead` 24px |
| Heading | `--head` clamp(36px, 4.4vw, 52px) |
| Display | Hero `h1` clamp(48px, 10vw, 120px) |

Weights in use: 400, 500, 600. Display text and headings use negative tracking from -.02em to -.055em.

### Shape and spacing

Corners are square. The only rounded shapes are the comet and its head.

Spacing uses an 8px base. The gutter is 32px, 24px below 800px, and 20px below 520px. Section top padding is 88px on desktop and 56px on a phone.

## Patterns

### Button

- Primary: `.button`, minimum height 58px, padding 16px 24px, `--accent` background, square corners, and a trailing arrow `span`.
- Secondary: `.secondary-action`, transparent background with a 2px inset ring in `--bg`.
- Arrow: ↓ marks a link inside the page. `.arrow-out`, a ↑ turned 45deg, marks another page. The site font has only the ↑ and ↓ arrows. Other arrow characters fall back to system fonts with a thinner stroke, so do not use them.
- Press: every `button` and `.button` scales to `.96` in 150ms `ease-out`. Hover lift uses the `translate` property and press uses `scale`. Do not use `transform` for either: an entry animation holds `transform` and hides the change.

### Hero headline

- The `--ink` band starts 1em below the top of the `h1`, so the descender in the first line stays visible.
- The hero star pulses at random intervals between 2 and 5 seconds. Each pulse scales to 125% and returns over 700ms.
- The star stops pulsing when the page is hidden or reduced motion is enabled.
- The second line of the `h1` drifts down by up to 20px while the hero scrolls out. The band then covers its descenders.
- The drift timeline is `view(block 0px)`. The default `view()` inset takes `scroll-padding-top` from `html`, so the drift starts before any scroll and cuts the descenders at rest.

### Defects page

- The hero of `payment-defects.html` holds the headline, the subtitle, and the code. The headline is clamp(40px, 7vw, 84px), so the code starts in the first view.

### Hero video

- The video shows the same defect as the headline. Each line of code, result, and compiler message in it comes from a real run. Record it again when the syntax or the message changes.
- `.hero-video` closes the hero on the `--ink` band, with the gutter at each side and 40px below, or 28px below 520px.
- The video has `position: relative`, so the `--ink` fill of the hero `h1` does not paint over it. That fill also paints the gutters, which are margins of the video.
- A 1px white outline at 10% opacity, drawn just inside the edge, separates the dark poster from the band.
- The video does not load until play: `preload="none"` and a WebP poster. An AV1 source comes first, then an H.264 fallback, and a captions track follows.
- Media files in `public/media/` have a 30-day cache lifetime. Give a changed file a new dated name.

### Code figure

- `figure.code` holds a caption, Copy, an Effektive tab, and an Effect-TS tab.
- Below a 36rem container width, the caption stacks. Copy then starts on the caption edge.
- A figure without `data-tabs` shows its panels one below the other, each with its label. Use it when the reader must compare the panels.
- `pre.diagnostic` wraps, so a phone shows the full compiler message.

### Contract explorer

- The large input shows the selected function name. Its label is visually hidden.
- The input accepts each function name and each button label. A rejected name turns muted and sets `aria-invalid`; the next keystroke clears both the mark and the message.
- The submit button shows an inline SVG return arrow with a 2px `currentColor` stroke.
- On wide containers (`>= 56rem`), the code pane and contract reading split `1.75fr` to `1fr` with a `32px` gap (`align-items: start`), so long Effect-TS lines (such as `Rename`) stay readable without horizontal clipping and the three-row card does not stretch into empty space.
- On a phone, the four choices form a 2 x 2 grid with 8px gaps.
- `#contract-message` shows text only for an error. The contract reading is the live region.
- A new choice fades the three contract rows together from 35% opacity in 150ms. The rows do not stagger, because a reader can choose again at once.

### Source drawer

- While a source file loads, its link dims to 55% opacity after 150ms.
- The drawer adds one history entry while it is open, so Back closes it.
- The drawer ignores a link with a fragment, such as `playground/#pay.eff`.

### Heading links

- Each section `h2` and each `h3` with an `id` links to its own target. The link has no underline until hover.
- The specification contents nest the `h3` subsections of a long section.

### Entry motion

- Below-the-fold headings, first paragraphs, code figures, exercises, and chapter links reveal once with a `120px` vertical pre-entry `rootMargin` (`threshold: 0`) so elements fade into place over 360–440ms (vertical rise of 10–14px) before readers scroll onto an empty void. Above-the-fold targets render immediately at full contrast on load.
- Each pending target stays hidden on screen until it enters (or until a same-page hash jump reveals its section), so it does not show for one frame before its animation starts. Print shows every target.
- Targets that enter together stagger by 50ms in document order, up to 100ms. A target that enters alone starts at once.

### Contents navigation

- Both the sticky desktop contents and the open mobile contents use a bottom fade mask over extra bottom padding so readers see when more chapters sit below the fold without losing access to the final item on scroll.
- Inside `@media (hover: hover) and (pointer: fine)`, the desktop sticky sidebar (`.layout > .contents`) tightens link height (`min-height: 28px`, `padding-block: 3px`) and vertical rhythm (`padding-top: 24px`, `line-height: 1.35`, nested list margin `0 0 2px`, `.resources-title` `margin-top: 16px`, `.resource` `padding-block: 3px`) so more chapters fit in view at once. The mobile drawer (`.contents-menu .contents`) and coarse/touch pointers keep full 44px targets.

### Change history

- In the specification `#history` section, recent releases through the current draft (`Draft 0.80`) stay visible and older drafts and releases collapse into `<details class="history-archive">` under a subtle top divider and muted `--small` summary (keeping the 44px `summary` target and shifting to `--ink` on fine-pointer hover).
- Navigating to or loading a `#hash` target inside a closed `<details>` (such as `#compiler-reset`) opens ancestor `<details>` elements, clears pending entry opacity in the target's section, waits one `requestAnimationFrame` for layout commit, scrolls smoothly (or `instant` on initial load and `prefers-reduced-motion: reduce`), and transfers focus via `tabIndex = -1`. Deep-linked or focused archived paragraphs (`.history-archive p:target`, `.history-archive p[tabindex="-1"]:focus`) use the `3px` `--accent` left rule in place of a 4-sided focus box (while interactive links inside the paragraph keep `:focus-visible`). Print expands `.history-archive` and drops the border so every entry prints cleanly.

### Tables

- A key and value table uses a 35% key column.
- A table of two peer columns uses `class="peers"` for equal columns.

## Rules

- Do not add taglines, helper text, or secondary labels. If a screen needs them to make sense, change the layout.
- Give each fact one home. Before you remove a text, move any fact that occurs only there.
- Keep every interactive target at least 44 by 44px, with 8px between adjacent targets. Links inside paragraphs and desktop `.layout > .contents` links under `@media (hover: hover) and (pointer: fine)` (28px minimum height; touch/coarse pointers and the mobile drawer keep 44px) are exempt.
- Anchor offset: only `html` sets `scroll-padding-top`. Do not add `scroll-margin-top` to sections; the two offsets add together.
- Put hover rules inside `@media (hover: hover) and (pointer: fine)`.
- Under `prefers-reduced-motion: reduce`, stop all motion, including comets, glow drift, and entry animation.
- When `site.css` or `site.js` changes, increase `version` in `deno.json` and run `deno task stamp`. Browsers cache these assets for one hour.

## Decisions

| Decision | Rationale | Date |
| --- | --- | --- |
| Remove the hero kicker, the argument band, explorer helper text, chapter subtitles, contents titles, the further-reading strip, and footer taglines | The headings, the explorer, and the chapter content already carry each fact | 2026-10-23 |
| The edition appears in the spec hero and in the book's closing note | Readers of each page find the version without a separate band | 2026-10-23 |
| Comets are 120-220px long and 3px thick, at 95% accent, every 12-24s. The hero glow is 26% accent | The earlier values were almost invisible | 2026-10-23 |
| The second hero line keeps at least 6px from the band edge | At 48px type, .06em touched the edge | 2026-10-23 |
| No photographs or video | A language reference has no honest subject for them | 2026-10-23 |
| Keep the ✳︎ hero spark | It is a text-presentation glyph, not an emoji. The inspector flag is a false positive | 2026-10-23 |
| The front page leads with the double charge, and `payment-defects.html` shows it | The defects that strict Effect TypeScript accepts are the measured difference | 2026-12-25 |
