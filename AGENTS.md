# Agents

## Cursor Cloud specific instructions

### Project overview

Static HTML/CSS landing page for "Konstruct" (construction company). No build tools, no package managers, no JavaScript, no backend.

### Files

- `index.html` — main page
- `style.css` — styles
- `*.png` — image assets

### Serving the site

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a browser. No build step required.

### Linting

HTML linting (globally installed `htmlhint`):

```bash
htmlhint index.html
```

CSS linting (globally installed `stylelint` + `stylelint-config-standard`; config in `.stylelintrc.json`):

```bash
npx stylelint style.css
```

Note: existing CSS uses underscore-based class names (e.g. `.o_s`, `.card_we`) and other conventions that generate stylelint warnings — these are pre-existing style choices, not bugs.

### Testing

No automated test framework. Verify changes by visually inspecting the site in a browser.
