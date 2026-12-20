# Encove specifications

The specifications are written in [kramdown-rfc] Markdown, in the style of
IETF Internet-Drafts.

| File | Document |
| --- | --- |
| [architecture.md](architecture.md) | Encove: Architecture and Threat Model for End-to-End Encrypted Storage and Synchronization |
| [objects.md](objects.md) | Encove: Objects and Revisions |

## Building

The HTML is built with [rfc-tools], a Rust port of kramdown-rfc and xml2rfc.
Install it once:

```sh
cargo install --locked --git https://github.com/djc/rfc-tools
```

Then run `make` in this directory. The HTML renderings are written to
`build/<name>.html`, with an index page at `build/index.html`; `make xml`
produces RFCXML as well.

rfc-tools doesn't fetch references, so the Makefile downloads the RFCs and
Internet-Drafts the specs cite from bib.ietf.org and datatracker.ietf.org into
`.refcache/`. Run `make distclean` to fetch them again, for example to pick up
a new revision of a cited draft.

Every push to `main` that touches `specs/` publishes the HTML to GitHub Pages,
and every pull request that does gets a preview under `pr-preview/pr-<N>/`,
linked from a comment on the PR (see `.github/workflows/specs.yml`).

[kramdown-rfc]: https://github.com/cabo/kramdown-rfc
[rfc-tools]: https://github.com/djc/rfc-tools
