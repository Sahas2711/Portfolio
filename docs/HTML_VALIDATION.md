# HTML Validation

## Why

Valid markup prevents layout bugs and helps
assistive technology.

## Check

- Use the W3C Nu HTML Checker.
- Or run a local validator:

```bash
npx html-validate index.html projects.html
```

## Common issues

- Duplicate `id` values.
- Unclosed tags.
- Images without `alt` text.
- Links with an empty `href`.
- More than one `h1` per page.

## Rule

Fix errors before you merge.
