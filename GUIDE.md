# newschematic identity system — working guide

> For AI agents and humans extending or maintaining the branding system.

---

## What this is

The newschematic identity system is Christopher's personal brand — a CSS design system for his blog ([newschematic.org](https://newschematic.org)) and any documents or pages he publishes. It is deliberately print-inspired: paper-warm backgrounds, ink-black type, and a sparse palette drawn from bookbinding and technical drafting.

Two files define the system:

| File | Role |
|---|---|
| `styles.css` | The canonical stylesheet. Tokens, element defaults, layout primitives, components, utilities. Import this and write semantic HTML — don't duplicate its contents. |
| `main.html` | The reference sheet. A live, self-contained demo of every token, component, and motif. Use it to preview changes and verify new work visually. |

---

## Palette

Six named colors. Each has a defined semantic role — use them according to that role, not just by visual preference.

| Token | Name | Hex | Role |
|---|---|---|---|
| `--ns-paper` | Foolscap | `#F4EFE3` | Ground — page/sheet background |
| `--ns-paper-2` | — | `#FFFCF4` | Raised surfaces — plate fills, `<code>` backgrounds |
| `--ns-ink` | Ink | `#1C1917` | Primary type |
| `--ns-oxblood` | Oxblood | `#6B1D1D` | Signal — links, emphasis, drop caps, fig numbers |
| `--ns-sepia` | Sepia | `#5C4B3B` | Secondary type — captions, labels, dates, metadata |
| `--ns-verdigris` | Verdigris | `#3D5949` | Accent i — organic / growing things |
| `--ns-goldleaf` | Goldleaf | `#A47831` | Accent ii — honor / highlight |

**Critical rule for Oxblood:** use it at most once per page for emphasis, and never as a background except in deliberately inverted contexts (e.g., `.ns-bg-oxblood`). It is a signal, not a decoration.

**Verdigris and Goldleaf** are rubrication colors. Use them like a medieval scribe would use red ink in a manuscript — sparingly, always with meaning. Verdigris is for organic/growth themes; Goldleaf is for acknowledgment or highlight. If you're unsure which applies, you probably don't need either.

**The 90% rule:** Foolscap and Ink should carry 90 percent of every surface. The accent colors exist to mark the exceptional — overusing them erases their function.

---

## Typography

Two families only. No sans-serif anywhere in the system.

### Serif — voice
```
"Iowan Old Style", "Palatino Linotype", Palatino, "EB Garamond", Georgia, "Book Antiqua", serif
```
Token: `--ns-serif`

Used for: all body copy, headings, drop caps, pull quotes, captions. This is the primary voice of the brand.

### Mono — structure
```
"IBM Plex Mono", "JetBrains Mono", ui-monospace, "SF Mono", Menlo, Consolas, monospace
```
Token: `--ns-mono`

Used for: figure numbers, folios, labels, running heads, URLs, dates, anything that should feel *measured* or metadata-like.

**The principle:** the serif carries meaning; the mono carries structure. When something is labeling or annotating rather than speaking, it gets the mono.

### Type scale

| Token | Size | Use |
|---|---|---|
| `--ns-size-display` | 34px | Hero text, display titles |
| `--ns-size-h1` | 28px | Page-level heading |
| `--ns-size-h2` | 20px | Section heading |
| `--ns-size-h3` | 16px | Subsection (italic, sepia) |
| `--ns-size-body` | 15.5px | Body copy |
| `--ns-size-tag` | 14px | Tags, chips |
| `--ns-size-small` | 13px | Captions, footnotes |
| `--ns-size-meta` | 10.5px | Mono labels, fig numbers, folios |

Headings use `font-weight: 400` — no bold headings. `h3` is italic and sepia-colored. `h4–h6` switch to mono and uppercase.

---

## Design tokens (full reference)

```css
/* Rhythm */
--ns-lh-tight:  1.1    /* headings */
--ns-lh-body:   1.6    /* body copy */
--ns-lh-loose:  1.75   /* spacious layouts */

/* Layout */
--ns-measure:   34em   /* ideal reading column — constrain body <p> to this */
--ns-gutter:    2rem
--ns-margin:    1rem   /* inner page margin used by .ns-sheet frame */
--ns-radius:    4px
--ns-hairline:  0.5px  /* all rules and borders */

/* Frame geometry */
--ns-tick-size: 20px   /* registration tick glyph size — minimum for reliable rendering as a background image */
--ns-tick-air:  16px   /* distance each frame line stops short of the corner;
                          gap between arm-tip and line = tick-air − 7px = 9px */
```

---

## Components

### `.ns-sheet`

The outermost wrapper for a document or one-pager. Sized to `8.5in` wide, `11in` minimum height. Uses a pseudo-element (`::before`) to draw an inset hairline frame.

**Important — the frame construction:** the frame is *four separate line segments*, not a CSS border. This is intentional. A continuous border would not allow corner gaps, and the gaps are needed so the registration ticks (crosshairs) sit cleanly at each corner without visual collision. Each segment is a `linear-gradient` layer that stops `--ns-tick-air` short of both ends.

To add corner registration ticks, also add `.ns-ticked`:

```html
<div class="ns-sheet ns-ticked">
  ...
</div>
```

`.ns-ticked` adds `::after` with four SVG crosshairs at the inset corners. The tick color is baked into `data-uri` SVGs rather than using `currentColor` — Chrome and Safari do not resolve `currentColor` inside data-URI background images.

**Implementation note:** `::after` uses `inset: calc(var(--ns-margin) - var(--ns-tick-size) / 2)` — 7px larger than the frame on all sides. This is required because `background-clip: border-box` (the CSS default) clips backgrounds to the element boundary; negative background-position offsets are discarded before painting. By expanding the element so its corners land on the frame corner points, the ticks fit inside the paintable area and `background-position: 0 0 / 100% 0 / 0 100% / 100% 100%` places each one flush with a corner.

### `.ns-masthead` / `.ns-foot`

Running head and footer, each a flexbox row (`space-between`, `align-items: baseline`). Use `.ns-mono` spans for labels and folios.

```html
<div class="ns-masthead">
  <span class="ns-mono">Plate i · identity system</span>
  <span class="ns-mono">ℵ · 2026</span>
</div>
```

### `.ns-plate`

A bordered container for diagrams, callouts, or figures. Fills with `--ns-paper-2`. Add `.ns-plate--dashed` for a dashed border variant.

```html
<div class="ns-plate">
  <div class="ns-fig">Fig. 01</div>
  <!-- diagram content -->
</div>
```

### `.ns-fig`

Uppercase mono label in Oxblood. Used as figure numbers and captions. Applies `var(--ns-size-meta)`, `letter-spacing: 0.1em`, `text-transform: uppercase`.

### `.ns-drop`

Drop cap. Float-left, 3.4em, Oxblood. Wrap the first letter of a lede paragraph:

```html
<p class="ns-rule">
  <span class="ns-drop">N</span>ot everything worth building...
</p>
```

### `.ns-pull`

Pull quote — oxblood left border, italic, 1.1em. Alternative to `<blockquote>` when the quote should flow inline rather than indent.

### `.ns-deck`

Italic tagline under a title. Sepia, 1.05em.

### `.ns-mark` / `.ns-mark-auto`

The Registration mark — the primary brand glyph. Two variants:

- `.ns-mark`: a wrapper class for an inline SVG you provide. 44×44px.
- `.ns-mark-auto`: a pure-CSS version built from radial gradients (two concentric circles, a crosshair, and an oxblood center dot). No SVG required; drop on any `<div>` or `<span>`.

The Registration mark is the only mark appropriate for avatars and favicons. The other three ornamental marks (Datum, Plate, Orbit) are for sectional use within long-form documents.

### `.ns-cols-2` / `.ns-cols-3`

CSS Grid layouts. `.ns-cols-2` is `1fr 2fr` (sidebar + content). `.ns-cols-3` is `repeat(3, 1fr)`. Both collapse to single column at ≤640px.

---

## Utilities

All utility classes use the `ns-` prefix to avoid collisions.

### Color
`.ns-oxblood`, `.ns-sepia`, `.ns-verdigris`, `.ns-goldleaf`, `.ns-ink-soft`

Background variants: `.ns-bg-paper-2`, `.ns-bg-verdigris`, `.ns-bg-goldleaf`, `.ns-bg-oxblood`

### Type family
`.ns-serif` — force serif  
`.ns-mono` — IBM Plex Mono, uppercase, tracked, sepia  
`.ns-mono-plain` — IBM Plex Mono, no case transform, inherits color

### Type size
`.ns-display`, `.ns-small`, `.ns-meta`, `.ns-tag`

### Style
`.ns-italic`

### Rules
`.ns-hr-fine` — faint hairline  
`.ns-hr-oxblood` — 1px oxblood rule

### Layout helpers
`.ns-row` — `flex, align-items: baseline, gap: 1rem`  
`.ns-row-between` — same, with `justify-content: space-between`  
`.ns-stack` — `flex-column, gap: 0.25rem`  
`.ns-measure` — constrains to `34em`  
`.ns-full` — removes `max-width`

### Spacing
`.ns-mt-{0–4}` / `.ns-mb-{0–4}` in 0.5rem increments (0, 0.5, 1, 1.5, 2rem)

### Alignment
`.ns-center`, `.ns-right`

---

## Resume layout

A dedicated sub-system tuned for 8.5×11 one-pagers. Apply `.ns-resume` to the sheet. Inside it, headings are resized and `.ns-entry` provides a two-column grid for employer/role on the left and dates right-aligned.

```html
<div class="ns-sheet ns-resume">
  <h2>Experience</h2>
  <div class="ns-entry">
    <h3 class="ns-entry-title">Company Name</h3>
    <span class="ns-entry-meta">2020–2024</span>
  </div>
</div>
```

---

## Dark mode

Two activation paths:

1. **Automatic** (follows OS): add `class="ns-auto-dark"` to `:root` / `<html>`. The `@media (prefers-color-scheme: dark)` block fires when the user's system is set to dark.

2. **Manual** (toggle): add `class="ns-dark"` to `<html>`. Use this for an explicit dark mode toggle.

Dark mode substitutes sepia-on-ink rather than pure white-on-black — the intention is "reading under a lamp," not a terminal. Verdigris and Goldleaf are not overridden in dark mode; Oxblood shifts to a warmer coral (`#C96A5C`) with a lighter hover state.

The corner ticks have separate dark-mode data-URIs (ink-black → warm-paper `#E8E0D0`) to match.

---

## Print

The `@media print` block:
- Removes the sheet shadow and background gradient frame (hairline frame `::before` is hidden)
- Sets `--ns-paper` to pure white for clean printing
- Keeps Ink and Oxblood (they print as warm grays on B&W printers)
- Prevents `.ns-entry`, `h2`, `h3` from splitting across pages
- Sets page size to `letter` with `0.5in` margins

---

## Ornamental motifs

Four reusable SVG marks for long-form documents. All are inline SVG.

| Name | Shape | Context |
|---|---|---|
| Registration | Two concentric circles, crosshair, oxblood center dot | Primary mark — avatars, favicons, page corners |
| Datum | Triangle with oxblood base line and ink center dot | Section opener |
| Plate | Dashed square with diagonal crosses and oxblood-ringed center circle | Bounded diagram or callout |
| Orbit | Lens/vesica shape with dashed equator and oxblood center dot | Meta use — footers, colophons |

The Registration mark is the *only* mark used outside of long-form documents. The others are decorative — deployed the way a well-edited book uses dingbats.

---

## Voice rules

The identity system includes editorial voice guidelines, not just visual ones.

| Quality | Meaning |
|---|---|
| **Measured** | Use specific nouns. Named things. Numbers when numbers help. Never "various" when you mean "three." |
| **Annotated** | Embrace marginalia, footnotes, asides. The pleasure of a careful hand in the margin. |
| **Catholic** | Lowercase c — broad in reference, generous in allusion, unafraid of old words. |

These apply to copy written *within* the system (captions, labels, page text), not to code comments or configuration.

---

## Adding a new page or component

1. `<link rel="stylesheet" href="styles.css">` — import the stylesheet, don't copy tokens out.
2. Add `class="ns-auto-dark"` to `<html>` unless dark mode is intentionally disabled.
3. Wrap the document in `.ns-sheet`. Add `.ns-ticked` for corner marks.
4. Use element defaults first (`<h1>`, `<p>`, `<blockquote>`, `<code>`). Reach for utility classes only for the distinctive moves — plates, figure numbers, drop caps, running heads.
5. Never introduce a new color not in the token set. If a new semantic role genuinely requires it, add a `--ns-*` token to `:root` in `styles.css` and document it here.
6. New components go in `styles.css` section 4 ("Signature components"). New utilities go in section 5. Follow the existing naming convention: `.ns-[noun]` for components, `.ns-[adjective-or-property]` for utilities.

---

## What NOT to do

- Do not use `font-weight: 700` (bold) for headings — the system uses weight 400 throughout.
- Do not introduce a sans-serif typeface.
- Do not use Oxblood as a background color for large areas.
- Do not use Verdigris or Goldleaf decoratively — they require semantic justification.
- Do not add a CSS `border` to `.ns-sheet` directly — the frame is built from `::before` pseudo-element gradients, and a border would collide with that system.
- Do not hardcode hex values in new HTML or CSS — always use the `--ns-*` token. This ensures dark mode and print overrides work automatically.
