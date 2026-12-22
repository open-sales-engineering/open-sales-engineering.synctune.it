# Contributing

Thanks for helping improve the Open Sales Engineering website. Copy fixes,
accessibility and layout improvements, broken links and asset updates are all
welcome.

Read the [Code of Conduct](CODE_OF_CONDUCT.md) first. Coding agents must read
[AGENTS.md](AGENTS.md) before editing. Contributors are accountable for all
work, including AI-assisted code, docs and assets: review and test it, and be
able to explain what it does and why it is needed.

## Issues and proposals

Search the [existing issues](https://github.com/open-sales-engineering/open-sales-engineering.synctune.it/issues)
before opening a new one. Open an issue to discuss larger changes, such as a new
section or a change to the page structure, before implementing them.
Report vulnerabilities privately through [SECURITY.md](SECURITY.md), never in a
public issue.

Product feedback about Open Field Engineer itself belongs in
[its repository](https://github.com/open-sales-engineering/open-field-engineer/issues).

## Making a change

No install or build is needed. Preview the site by opening `index.html`, or:

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Keep the site dependency-free:

- No JavaScript, package manager, build step, CDN, external font, analytics or
  tracking pixel.
- Keep every asset local and every path relative, so the site works from
  `file://`, a domain root and a subpath.
- Keep the font and artwork license notices with the files they cover.
- Use only synthetic data in screenshots.

Run the [pre-publish checks](docs/open-sales-engineering.md#checks) and follow the
[accessibility guidance](ACCESSIBILITY.md). Update the
[site guide](docs/open-sales-engineering.md) when you change assets, publishing
or checks.

## Pull requests

Use a focused branch and open a draft pull request against `main`. Describe the
change, the checks you ran and the widths and browsers you tested. The
[Deploy static site workflow](.github/workflows/pages.yml) packages the site on
pull requests without deploying it. Merging to `main` publishes it.

Address review feedback on the current revision. Reviews are best effort, with
no response-time commitment.
