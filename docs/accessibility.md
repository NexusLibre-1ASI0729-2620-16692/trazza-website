# Accessibility Notes

Practices already used by the landing page and the rules to keep them.

## Structure

- Use semantic elements: `header`, `main`, `section`, `article` and `footer`.
- Keep one `h1` per page and a logical heading order.
- Give every image a meaningful `alt` text, translated through `data-i18n-attr`.

## Interactive components

| Component | Practice |
|:--|:--|
| Burger menu | Updates `aria-expanded` and `aria-label` on every toggle and on language change; closes with `Escape` |
| "How it works" tabs | Use `role="tab"` and `role="tabpanel"` with `aria-selected` |
| Video box | Is a `button` with a descriptive label and injects the iframe only on click |
| Language switch | Is a labelled group of buttons |

## Color and contrast

Text and background combinations come from the tokens in [design-tokens.md](design-tokens.md). Check contrast when adding a new combination.

## Keyboard

- Every control must be reachable with the keyboard.
- Do not remove focus outlines without a visible replacement.

## Checklist for new content

- [ ] Images have `alt` text in English and Spanish.
- [ ] Icon-only buttons have an `aria-label`.
- [ ] The page works at 320 px width without horizontal scrolling.
