# JavaScript Architecture

`js/site.js` is one small script with clear
sections.

## Order

1. Theme setup and toggle.
2. Mobile navigation.
3. Scroll reveal.
4. Project filtering.
5. Footer year.
6. Back to top.

## Rules

- Use no framework and no build step.
- Guard every query so a missing node does
  not break the page.
- Use event delegation for lists.
- Keep functions small and named.

## Data

`js/projects-data.js` only defines data. It
runs no logic.
