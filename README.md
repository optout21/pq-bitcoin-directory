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

## License

[CC0 1.0 Universal](LICENSE)
