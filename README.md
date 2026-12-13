# Ramil Personal Website

Static site in `docs/`, served by GitHub Pages directly from the `main` branch `/docs` folder (no build step).

`docs/index.html` contains the default Chinese text as static HTML so the page works without JavaScript and in link previews; `app.js` re-renders it from `zh.js` / `en.js` at runtime. When you change Chinese text in `zh.js`, update the matching text in `index.html` too.
