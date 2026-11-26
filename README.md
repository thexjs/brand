# x brand assets

The logo, icons, and usage guidelines for [`x`](https://github.com/thexjs/x) — for anyone writing about the framework, building a community tool, or listing it somewhere (see [`awesome-x`](https://github.com/thexjs/awesome-x)).

## The mark

<img src="./logo/thexjs-logo.svg" alt="the x logo: a tucked, bun-shaped character with steam pleats, pink cheeks, and a crossing-X flag" width="160" />

A tucked, bun-shaped character with steam pleats, pink cheeks, and a crossing-X flag — the pun being the obvious one (Bun, the runtime `x` is built on).

| File | Use |
| --- | --- |
| [`logo/thexjs-logo.svg`](./logo/thexjs-logo.svg) | Primary mark. Vector, scales to any size. Use this unless you specifically need a raster format. |
| [`logo/thexjs-logo.png`](./logo/thexjs-logo.png) | Raster fallback, 1600×1600. |
| [`logo/icon-512.png`](./logo/icon-512.png) | 512×512 app/PWA icon. |
| [`logo/apple-touch-icon-180.png`](./logo/apple-touch-icon-180.png) | 180×180, for `apple-touch-icon`. |
| [`logo/favicon.ico`](./logo/favicon.ico) | Multi-resolution favicon (16/24px). |

## Colors

The mark has its own fixed palette, independent of whatever surface it sits on:

- Cheeks: `#ffc0c8`
- Steam: `#e2e2e2`
- Glyph (the X flag itself): `#000000` in the static files above — but the mark is designed to work with the glyph recolored to match your surface (it ties to `currentColor` in the framework's own docs site). The cheeks and steam stay fixed either way.

The docs site's own UI accent colors — `#009150` (light mode) / `#28dc82` (dark mode) — are the site's theme, not the logo's colors. Don't substitute them into the mark.

## Usage

- **Don't** recolor the cheeks or steam, stretch or distort the mark, or add effects (drop shadows, outlines, gradients) that aren't already part of it.
- **Do** recolor the glyph to black or white (or another single color) to sit on a light or dark surface — that's the one part of the mark designed to adapt.
- **Minimum size:** don't render the full mark (with legible cheeks/steam detail) below ~24px — use `favicon.ico`/`icon-512.png` instead at small sizes, since they're built for that.
- **Clear space:** leave at least the glyph's own width of empty space around the mark on every side.

## License

These assets are available for anyone referring to or writing about `x` — the framework itself, a tutorial, a talk, a listing in `awesome-x`. They don't imply endorsement, and they aren't available for use as your own project's or company's identity.
