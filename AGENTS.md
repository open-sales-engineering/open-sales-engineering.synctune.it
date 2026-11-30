# Agent guidance

Read this file and [CONTRIBUTING.md](CONTRIBUTING.md) before editing.

## Repository map

- `index.html`: all page copy, structure, metadata and links.
- `styles.css`: palette, typography and responsive layout.
- `assets/`: monogram, sunflower, workbench screenshot, fonts and license notices.
- `.github/workflows/pages.yml`: packages and deploys the public files to GitHub Pages.
- `docs/`: site guide (preview, publishing, assets, checks) and README images.
  `README.md` and `docs/` are not published.

## Workflow

There is no install, build or test runner. Preview with:

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Run the [checks](docs/open-sales-engineering.md#checks) before handing off:
open the page directly and at a subpath, test 320, 390, 768 and 1440 pixel
widths, test keyboard navigation with JavaScript disabled, and confirm there are
no console errors, failed requests or requests outside the site.

## Rules

- Keep the site dependency-free. Never add JavaScript, packages, CDNs, external
  fonts, analytics or tracking.
- Keep asset paths relative and assets local. Preserve every license notice in
  `assets/`.
- Use only synthetic data in screenshots and examples.
- Preserve the accessibility behavior described in [ACCESSIBILITY.md](ACCESSIBILITY.md).
- Update [the site guide](docs/open-sales-engineering.md) when assets,
  publishing or checks change.
- Use focused branches and draft pull requests. Do not push to `main`, merge,
  change repository settings, Pages, DNS or visibility without explicit
  authorization.
- Use `git commit --no-gpg-sign` and no tool or agent attribution.
