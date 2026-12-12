# Local Development

## Requirements

- A modern browser.
- Node.js for a local static server. Node is optional but recommended.

## Run the site

```bash
npx serve .
```

Open the URL that the server prints, usually `http://localhost:3000`.

You can also open `index.html` directly. Some browsers restrict local file
requests, so a server is safer.

## Edit content

- Text: `index.html` and `projects.html`.
- Projects: `js/projects-data.js`.
- Look and feel: `css/styles.css`.

## No build step

The repository has no package manifest and no bundler. Save a file and reload
the browser to see the change.
