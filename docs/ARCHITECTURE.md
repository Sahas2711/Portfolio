# Architecture

The site is a small static application. There is no server code.

## Layers

1. **Markup** — `index.html` and `projects.html` hold the structure and the
   static content.
2. **Presentation** — `css/styles.css` holds the design system, layout, and
   theme variables.
3. **Behaviour** — `js/site.js` adds theme switching, navigation, filtering,
   and scroll reveal on top of working markup.
4. **Data** — `js/projects-data.js` exports the project list as a plain array.

## Data flow

`projects.html` loads the dataset first, then the behaviour script. The
behaviour script reads `window.PROJECTS` and renders the directory. If the
script fails, the static markup remains readable.

## Assets

- `assets/favicon.svg` — site icon.
- `latex/` — source files for the CV variants.
