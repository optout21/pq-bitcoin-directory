# Post-Quantum Bitcoin Directory

Collection of various Work-in-progress for Post-Quantum Post-EllipticCurve Post-AI bitcoin.
The selection is incomplete, and subjective by the author, but aims to be neutral. This is not a place for discussions or expressing opinions.

Author: @optout21 .

## Contents

- [directory.yaml](directory.yaml) — the directory itself: categories of proposals, cryptographic primitives, output types, etc., each with items holding a name, description, links and related BIPs.
- [web1/](web1/) — a basic web viewer for the directory.

## Web viewer

[web1/index.html](web1/index.html) is a single, dependency-free HTML page. It loads `../directory.yaml`, parses it in the browser, and renders it as a list of collapsible categories with item cards, links and BIP badges. It follows the system light/dark theme.

### Running locally

The page fetches the YAML file, so it must be served over HTTP (opening it via `file://` won't work in most browsers). From the repository root, start any static file server, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/web1/> in a browser.

## Contributing

Additions and corrections are welcome, as pull requests that edit [directory.yaml](directory.yaml).

- Keep it neutral: describe what a proposal does, without arguing for or against it.
- Keep it short: at most 2–3 sentences per description.
- Link a source for every item, and make sure that it supports what the description says.
- For proposals, put the author and date in the name, e.g. `(Delving, Dec 11, 2026)`.

An item looks like this. Only `name` is required; `link` and `bip` can be repeated:

```yaml
      - item:
        - name: Example proposal, by A. Author (Delving, Dec 11, 2026)
        - desc: |
            What it is, in 2-3 sentences.
        - link: https://example.com/post
        - bip:
          - number: 360
          - link: https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki
```

Use `number: ???` for a BIP draft that has no number yet. The file must be valid YAML.
If you use an AI agent, point it to [AGENTS.md](AGENTS.md), and check its output yourself.

## License

[CC0 1.0 Universal](LICENSE)
