# Guide for coding agents

This repo is a directory of post-quantum bitcoin work. The content is one file, `directory.yaml`; `web1/index.html` is a basic viewer.

Read "Contributing" in [README.md](README.md) first: it has the content and format rules. Also:

## YAML pitfalls

- The file must be valid standard YAML, and also work with the simple parser in `web1/index.html`.
- Quote a value that contains `: ` or starts with a quote character, or use a `|` block.
- Don't use the `\"` or `''` escapes: the simple parser shows them literally. Wrap the value in the other kind of quote instead.

## Checks before committing

- Validate (needs PyYAML): `python3 -c "import yaml; yaml.safe_load(open('directory.yaml'))"`
- Spell-check the text you added.
- Preview: run `python3 -m http.server 8000` in the repo root and open http://localhost:8000/web1/
- Check claims against the linked sources. Don't add facts that you could not verify.

## Publishing

- https://pqbitcoin.fans/ loads `directory.yaml` from `main`, so a push is live within minutes.
- That site is built from a separate repo, https://github.com/optout21/pq-bitcoin-fans. Its `render.mjs` has a copy of the parser and renderer in `web1/index.html`: keep the two in step.
- A new field is not shown until both renderers support it. Deploy the site before pushing data that uses it.
- Commit or push only when asked.
