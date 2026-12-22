<p align="center">
  <img src="assets/open-sales-engineering.svg" alt="Open Sales Engineering monogram: a forest-green [o] on sunflower yellow" width="96" height="96">
</p>

# Open Sales Engineering website

[![Deploy static site](https://github.com/open-sales-engineering/open-sales-engineering.synctune.it/actions/workflows/pages.yml/badge.svg?branch=main)](https://github.com/open-sales-engineering/open-sales-engineering.synctune.it/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE.md)

[Website](https://open-sales-engineering.synctune.it) · [Docs](docs/README.md) · [Issues](https://github.com/open-sales-engineering/open-sales-engineering.synctune.it/issues) · [Open Field Engineer](https://github.com/open-sales-engineering/open-field-engineer)

![The Open Sales Engineering landing page: the headline "Less busywork. More fieldwork." next to a sunflower field-kit card](docs/images/website.png)

The landing page for [Open Sales Engineering](https://github.com/open-sales-engineering),
the Synctune branch that builds open-source tools for pre-sales, post-sales, customer success, product and other
customer-facing teams. It introduces the organization and spotlights
[Open Field Engineer](https://github.com/open-sales-engineering/open-field-engineer).

The whole site is one HTML file, one stylesheet and local assets. There is no
JavaScript, package install, build step, analytics, cookie or third-party
request.

## Contents

[Quickstart](#quickstart) · [Why this website](#why-this-website) · [How it works](#how-it-works) · [Get started / configuration](#get-started--configuration) · [Features](#features) · [Documentation](#documentation) · [AI policy](#ai-policy) · [Contributing](#contributing) · [Security](#security) · [License](#license)

## Quickstart

Open [`index.html`](index.html) directly in a browser. To preview it over HTTP,
use Git and Python 3:

```sh
git clone https://github.com/open-sales-engineering/open-sales-engineering.synctune.it.git
cd open-sales-engineering.synctune.it
python3 -m http.server 8080 --bind 127.0.0.1
```

Visit <http://127.0.0.1:8080>. The page loads with its fonts and artwork, and
the browser's network panel shows no request outside `127.0.0.1`. Stop the
server with Ctrl+C.

## Why this website

- **Nothing to install or update.** No dependencies to audit or patch.
- **No tracking.** No scripts, analytics or external fonts, so visitors are not
  sent anywhere they did not choose.
- **Portable.** Relative paths work at a domain root, under a subpath or from
  `file://`.

The tradeoff is hand-edited HTML. There is no templating, CMS or component
system.

## How it works

| Path | Role |
| --- | --- |
| [`index.html`](index.html) | Page copy, structure, metadata and links |
| [`styles.css`](styles.css) | Palette, typography and responsive layout |
| [`assets/`](assets/) | Monogram, sunflower, workbench screenshot, bundled fonts and license notices |
| [`.github/workflows/pages.yml`](.github/workflows/pages.yml) | Packages the public files and deploys them to GitHub Pages from `main` |

Pull requests check packaging without deploying. Changes to the public files on
`main` publish to <https://open-sales-engineering.synctune.it>.

## Get started / configuration

There is nothing to configure. Edit copy in `index.html` and styling in
`styles.css`, then run the [checks](docs/open-sales-engineering.md#checks).
The [site guide](docs/open-sales-engineering.md) covers publishing, the GitHub
Pages and DNS setup, and where each asset comes from.

## Features

- An organization introduction and an Open Field Engineer spotlight, with a
  full-size synthetic workbench screenshot
- Works without JavaScript, including the skip link and section anchors
- Responsive layout checked from 320 to 1440 pixels wide
- Bundled fonts with their SIL Open Font License notices
- Canonical URL and Open Graph metadata with a local share image

## Documentation

The [docs index](docs/README.md) links the site guide: preview, publishing,
asset provenance and pre-publish checks.

## AI policy

You are responsible for everything you contribute, including AI-assisted code,
documentation and assets. Review and test your contribution. You must be able
to explain what it does and why it is needed.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Coding agents start with
[AGENTS.md](AGENTS.md). Everyone follows the [Code of Conduct](CODE_OF_CONDUCT.md)
and the [accessibility guidance](ACCESSIBILITY.md).

## Security

Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md),
never in public issues.

## License

The website is licensed under the [MIT License](LICENSE.md), copyright 2026
Synctune. Bundled fonts keep their
[SIL Open Font License notices](assets/fonts/licenses/), and the Open Field
Engineer artwork and screenshot keep their
[MIT notice](assets/LICENSE-open-field-engineer.txt).
