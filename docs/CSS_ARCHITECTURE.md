# CSS Architecture

One stylesheet holds the design system.
Order matters.

## File order

1. Reset and base elements.
2. Design tokens.
3. Layout and page shell.
4. Components.
5. Utilities.
6. Responsive overrides.

## Naming

Use short, descriptive class names. Group
related rules under a banner comment.

## Rules

- No `!important` without a documented reason.
- Prefer tokens over raw values.
- Test both themes after a change.
