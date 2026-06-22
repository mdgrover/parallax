# Parallax Scrolling Demo

A set of pure HTML/CSS/JS demos exploring parallax scrolling effects — where background images scroll at a different speed than the page content, creating a sense of depth.

## Files

| File | Approach | Notes |
|------|----------|-------|
| `parallax.html` | CSS `background-attachment: fixed` | Simplest implementation; works natively in most browsers but may be disabled on mobile |
| `parallax-v2.html` | JavaScript scroll listener | Manually calculates background position on scroll for cross-browser consistency |
| `parallax-v3.html` | JS with `requestAnimationFrame` + cached offsets | Optimized version with debounced resize handling and viewport culling for better performance |

## How to Use

Open any `.html` file directly in a browser — no build step or server required.

## Technique Notes

- **CSS approach** (`parallax.html`): Uses `background-attachment: fixed` so the background stays in place while content scrolls over it. Simple but unsupported on iOS Safari.
- **JS approach** (`v2`, `v3`): Listens for scroll events and adjusts `background-position` dynamically using `calc(50% + Npx)`. Consistent across browsers and devices.
- **v3 optimizations**: Caches element `offsetTop` values on load, uses `requestAnimationFrame` to batch DOM writes, and debounces the resize handler to avoid layout thrashing.

## Tech Stack

- Vanilla HTML, CSS, JavaScript — no frameworks or dependencies
- [Roboto](https://fonts.google.com/specimen/Roboto) via Google Fonts
- Background images via [Unsplash](https://unsplash.com)
