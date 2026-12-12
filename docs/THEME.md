# Theme Switching

## Behaviour

1. On the first visit, the theme follows the
   system preference.
2. A toggle lets the user change the theme.
3. The choice is saved in `localStorage`.
4. On the next visit, the saved choice wins.

## Implementation

- The theme is a `data-theme` attribute on
  the root element.
- Colour tokens are declared per theme.
- The toggle updates the attribute and the
  stored value.

## Rule

Set the theme before the first paint. Do not
flash the wrong theme.
