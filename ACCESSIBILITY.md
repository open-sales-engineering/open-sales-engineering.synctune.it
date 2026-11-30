# Accessibility

The Open Sales Engineering website targets
[WCAG 2.2](https://www.w3.org/TR/WCAG22/) Level AA. This is a contribution
target, not a certification. No formal audit has been performed.

## What the site does today

- Uses `lang="en"`, a skip link to the main content, and `header`, `nav`,
  `main` and `footer` landmarks.
- Works fully without JavaScript, including navigation and section anchors.
- Shows a visible focus indicator on links and buttons.
- Gives meaningful images text alternatives and hides decorative icons from
  assistive technology.
- Uses no animation. Decorative rotations are static.
- Reflows from 320 pixels wide without horizontal scrolling.

## Contributing accessibly

- Keep heading levels in order and keep one `h1`.
- Use real links and buttons with descriptive text. Do not rely on color alone.
- Keep text contrast at least 4.5:1, or 3:1 for large text and UI boundaries.
- Write alt text for informative images. Use empty alt text or `aria-hidden`
  for decorative ones.
- Keep touch targets at least 24 by 24 CSS pixels.
- If you add motion, respect `prefers-reduced-motion`.

## Checking a change

No automated accessibility tooling is configured. Before opening a pull
request, check manually:

1. Tab through the page with JavaScript disabled. Every control is reachable,
   the focus is visible and the skip link works.
2. Zoom to 200% and test a 320 pixel wide window. Nothing overlaps or scrolls
   sideways.
3. Spot-check headings, landmarks and image descriptions with a screen reader,
   such as VoiceOver or NVDA.
4. Check the contrast of any new color pair.

The full pre-publish list is in the [site guide](docs/open-sales-engineering.md#checks).

## Reporting a barrier

Open an [issue](https://github.com/open-sales-engineering/open-sales-engineering.synctune.it/issues)
describing the page section, your browser, assistive technology and what
happened. Fixes are best effort, with no response-time commitment.
