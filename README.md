# mandrusia-personalweb

My personal website, published with GitHub Pages at [www.mandrusia.com](https://www.mandrusia.com).

## Files

- `index.html`: the homepage. It has semantic landmarks, skip navigation and scroll-reveal animations.
- `styles.css`: the dark-mode stylesheet. Responsive grid/flex layout, plus reduced-motion, forced-colors and print rules.
- `fedora.html`: a standalone quick guide to installing Fedora Workstation Linux.
- `CNAME`: the custom domain for GitHub Pages (`www.mandrusia.com`).
- `tests/smoke.test.mjs`: Node.js smoke tests with zero dependencies. They check HTML structure, links, CSS sanity and inline JS syntax.

## Local preview

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Verification

```sh
node --test tests/smoke.test.mjs
```
