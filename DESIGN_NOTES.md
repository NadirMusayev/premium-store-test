# Design Notes

Documentation of the design decisions behind The Edit catalog section.

## Goal

Build a single product catalog section that reads as premium, minimal, and
editorial — the kind of surface that belongs in a considered online store
rather than a generic template. The section must present eight products with
equal visual weight, clear hierarchy, and enough restraint that the products
themselves carry the page. It is a self-contained component: a heading block
followed by a responsive grid.

## Visual Direction

The aesthetic is quiet luxury. It draws on a few reference points without
imitating any of them: the typographic calm and whitespace discipline of
Apple, the muted neutral palette and material focus of COS and Aesop, and the
precise, token-driven interface craft of Linear. The shared thread is
confidence through subtraction — no gradients, no bright color, no ornament.

The composition leads with an asymmetric two-column header. The display title
sits on the left, the description and a single text action on the right, both
aligned to a shared baseline. This sets an editorial tone before the grid
begins and gives the eye a deliberate entry point.

## Typography

Inter is the single typeface, chosen for its neutrality and excellent rendering
at small sizes. The hierarchy is built from weight and scale, not color:

- Display title: light weight (300), tight leading, negative tracking. Large
  enough to anchor the page, restrained enough to feel editorial.
- Product names: medium weight (500), snug leading. The primary scannable unit.
- Body and descriptions: regular weight, loose leading for comfortable reading.
- Labels and categories: small, uppercase, widely tracked. They function as
  quiet wayfinding rather than content.

The type scale is a fixed set of tokens (`--text-2xs` through `--text-display`)
so every size is intentional. Line-heights are likewise tokenized into four
steps from tight to loose, applied by role. Prices use tabular figures so
numerals align optically across cards.

## Color System

The palette is deliberately narrow:

- A warm white canvas (`#F5F3EF`) rather than pure white, which reads softer and
  more expensive, and lets the pure-white cards lift off the background.
- A near-black for text and primary actions, used at three opacities of intent
  (primary, secondary, tertiary) for hierarchy.
- A single accent — a muted cognac gold (`#C4A06A`) — reserved for moments that
  deserve attention: the category label, hover states, and active price.

Borders are expressed as low-opacity black so they adapt to whatever sits
behind them instead of being a fixed gray. The accent is never used for large
areas; its scarcity is what makes it feel premium.

## Layout

CSS Grid drives the product layout because the design calls for equal-width
tracks that reflow cleanly at each breakpoint — four columns on desktop, two on
tablet, one on mobile — which Grid expresses in a single declaration per
breakpoint. Flexbox handles the internal vertical rhythm of each card, where
the priority is distributing content and pinning the price and button to the
bottom edge.

Card heights are equalized purely with CSS: the card is a flex column, the
description is line-clamped to three lines, and the pricing block uses
`margin-top: auto` so actions share a baseline regardless of text length.

Whitespace is treated as a material. The container is capped at 1280px with
fluid gutters, the header carries generous breathing room above the grid, and
spacing inside cards follows the same 4px-based scale used everywhere else.
Nothing is crowded; the rhythm is consistent from the section padding down to
the gap between a category and a name.

## Motion

Motion is supportive, never decorative. On hover a card lifts slightly, its
shadow deepens into a softer and more diffuse cast, the image scales gently
under a faint overlay, and the price shifts to the accent. Each of these
reinforces that the card is a single interactive object.

Timings are short and tokenized. Color and opacity changes use a standard ease
at around 220ms; lifts and image scaling use an expo-out curve that decelerates
naturally, giving a refined, weighted feel; presses use a quick ease-in. The
animations are subtle by intent — at this level of design, restraint reads as
quality, and anything flashy would undercut the premium tone.

## Accessibility

- Semantic HTML throughout: `main`, `section`, `article`, `figure`, real
  headings and buttons.
- Keyboard navigation works by default because every control is a native
  `button`; focus order follows source order.
- Focus states use `:focus-visible` with a near-black ring that meets WCAG AA
  non-text contrast, so keyboard users get a clear indicator without imposing
  outlines on mouse users.
- Every interactive element carries an `aria-label` describing its specific
  action; badges carry labels describing their status.
- Every image has descriptive `alt` text naming the product.
- `prefers-reduced-motion` is honored: all transitions and transforms are
  removed for users who request reduced motion.
- Color is never the sole carrier of meaning, and text contrast stays within
  accessible ranges against its background.

## Performance

- Images use native lazy loading and asynchronous decoding so off-screen media
  does not block the initial render.
- Explicit image dimensions reserve layout space and eliminate cumulative
  layout shift.
- Transitions are confined to compositor-friendly properties, avoiding layout
  thrash on hover.
- No frameworks, no JavaScript, and no runtime dependencies — a single HTML
  file and a single stylesheet.
- The DOM is minimal and flat, with no wrapper elements beyond what the layout
  requires.
- The work relies on modern CSS (`aspect-ratio`, `clamp()`, Grid, custom
  properties) to express intent declaratively rather than with extra markup.

## Code Quality

Class naming follows a BEM-style convention (`block__element--modifier`) so
relationships are legible from the markup alone and styles stay decoupled from
document structure.

The CSS is organized as a single, ordered cascade: design tokens first, then
reset, layout, components, and finally responsive and preference overrides.
Every visual value — color, spacing, type size, radius, duration, easing — is a
custom property defined once in `:root`, which means the system can be retuned
from one place and there are no magic numbers scattered through the rules.

Responsiveness is handled with a small number of breakpoints that only override
what must change, keeping the base styles authoritative. The result is intended
to be easy to extend: adding a product is a block of markup, adjusting the
brand is editing a handful of tokens, and the absence of dependencies means the
component will not rot as tooling changes around it.
