# ICH Drink – 3D Rotate CSS

Static demo that showcases a 3D rotate/flip effect for a can using only HTML and CSS, leveraging masks and smooth transitions. It includes performance optimizations and accessibility improvements.

## Features
- Product rotation/flip effect using `mask-image` over a mockup.
- Animations driven by `transform` and `transition` on hover.
- Decorative rocks that parallax/move when the product is hovered.
- Semantic structure and ARIA attributes for better accessibility.
- Google Fonts loaded via `<head>` with `preconnect` and `display=swap` for faster rendering.
- Images converted to WebP with PNG fallback and intrinsic dimensions to reduce CLS.
- Respects reduced motion preference with `@media (prefers-reduced-motion: reduce)`.

## Project Structure
```
3d Rotate CSS Only/
├── images/
│   ├── front.png / front.webp
│   ├── back.png  / back.webp
│   ├── code.png  / code.webp
│   ├── miniatura.png / miniatura.webp
│   ├── rock1.png / rock1.webp
│   ├── rock2.png / rock2.webp
│   ├── rock3.png / rock3.webp
│   └── mockup.png
├── index.html
└── style.css
```

## Requirements
- Any modern browser (Chrome, Edge, Firefox, recent Safari).
- Optional static server for local preview.

## Getting Started
- Open `index.html` directly in your browser, or start a local server:
  - `python3 -m http.server 8000`
  - Open `http://localhost:8000/`

## Compatibility
- Uses `mask-image` and includes `-webkit-mask-image` for Safari compatibility.
- The selector `:has(.product:hover)` is not supported in all browsers. A basic fallback with `.banner:hover` replicates the animation.

## Accessibility
- Decorative images are marked with `aria-hidden="true"` and empty `alt`.
- Image `width`/`height` are set to stabilize layout and reduce CLS.
- `@media (prefers-reduced-motion: reduce)` disables transitions for users who prefer reduced motion.

## Performance
- Fonts are loaded from the `<head>` with `preconnect` and `display=swap`.
- `images/mockup.png` is preloaded to avoid mask flicker.
- Primary visuals are converted to `.webp` with PNG fallback via `<picture>`.
- Intrinsic `width`/`height` on images reduce CLS.

## Customization
- Change product images:
  - Edit inline styles of `div.soda` in `index.html`:
    - `style="--url: url(images/front.webp)"`
    - `style="--url: url(images/back.webp)"`
- Adjust sizing:
  - In `style.css`, `.soda` uses `width: clamp(220px, 28vw, 360px)` for fluid sizing.
- Document language:
  - `index.html` currently uses `lang="es"`. Switch to `lang="en"` if your audience is English-speaking and update visible text and meta description.

## Suggested Next Improvements
- Generate responsive image variants and add `srcset/sizes` for optimal adaptation to different viewports.
- Evaluate converting `mockup.png` to WebP if the mask renders correctly across target browsers.
- Add a tiny JavaScript helper to toggle a hover class for full compatibility without relying on `:has`.

## Credits
- Design By: Gustack
- Code By: Gustack