# The Edit — Premium Footwear

A production-quality e-commerce catalog section for a minimal luxury footwear brand, built with hand-written HTML and CSS only.

## Screenshot

![The Edit premium footwear catalog section](./screenshot.png)

## Stack

- HTML5 (semantic)
- CSS3 (Grid, Flexbox, custom properties, `clamp()`, `aspect-ratio`)
- Inter via Google Fonts
- No JavaScript, no frameworks, no preprocessors

## Features

- Editorial catalog header with category label, display title, and description
- Responsive product grid of eight cards
- Each card: image, category, name, description, price, optional old price, status badge, and add-to-cart action
- Three badge variants: Sale, New, Limited
- Polished hover states (card lift, image scale, overlay, price color shift)
- Equal card heights and baseline-aligned actions regardless of content length

## Responsive Breakpoints

| Viewport        | Columns |
| --------------- | ------- |
| `> 1024px`      | 4       |
| `601px–1024px`  | 2       |
| `≤ 600px`       | 1       |

The container is capped at `1280px` with fluid gutters.

## Accessibility

- Semantic landmarks (`main`, `section`, `article`, `figure`)
- Logical heading hierarchy (`h1` section title, `h2` product names)
- Descriptive `alt` text on every image
- `aria-label` on every interactive control
- Real `button` elements, fully keyboard operable
- `:focus-visible` rings that meet WCAG AA contrast (3:1+)
- `prefers-reduced-motion` support disables all transitions and transforms

## Performance

- Native lazy loading (`loading="lazy"`) on all images
- Async image decoding (`decoding="async"`)
- Explicit `width`/`height` to reserve space and prevent layout shift
- GPU-friendly transitions limited to `transform`, `opacity`, and `background-color`
- Single stylesheet, no runtime dependencies
- Minimal, flat DOM

## Folder Structure

```
.
├── index.html        Markup for the catalog section
├── style.css         Complete styling and design tokens
├── screenshot.png    Preview of the rendered page
├── README.md         This file
└── DESIGN_NOTES.md   Design rationale and decisions
```

## How to Run

No build step is required. Open the file directly:

```bash
open index.html
```

Or serve the directory locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Browser Support

Targets current versions of Chrome, Firefox, Safari, and Edge. Relies on
widely supported modern CSS (`aspect-ratio`, `clamp()`, custom properties,
`:focus-visible`). The `-webkit-line-clamp` description truncation degrades
gracefully where unsupported.

## Design Philosophy

Restraint over decoration. The interface uses a warm-white canvas, a single
accent, generous whitespace, and a strict spacing scale so that the products
remain the focus. Every value derives from a token; nothing is arbitrary. See
[DESIGN_NOTES.md](./DESIGN_NOTES.md) for the full rationale.
