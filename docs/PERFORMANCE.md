# Performance

## Goals

- Fast first paint on a slow mobile connection.
- No layout shift after load.
- No render-blocking third-party scripts.

## Practices

- One CSS file, served with the page.
- System fonts for body text. No web font
  request.
- JavaScript is deferred and small.
- Scroll effects use one `IntersectionObserver`.

## Checks

Run Lighthouse in Chrome DevTools. Target a
score of 90 or higher. Re-check after adding
images or scripts.
