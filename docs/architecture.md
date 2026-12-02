# Architecture

The Trazza landing page is a static multilingual (EN/ES) site with no build step and no dependencies.

## Files

| File | Responsibility |
|:--|:--|
| `index.html` | Landing page markup, SVG icon sprite, section anchors and `data-i18n` hooks |
| `terms.html` | Terms and conditions, privacy policy and complaints book, in English and Spanish |
| `assets/styles/style.css` | Design tokens, base styles, components, sections and responsive rules |
| `assets/scripts/i18n.js` | Translation engine, language switch and language persistence |
| `assets/scripts/main.js` | Burger menu, "How it works" tabs, testimonials slider and video embed |
| `assets/img/` | Photographs and logos |

## Load order

1. The browser loads `index.html` and `style.css`.
2. `i18n.js` captures the English text from the DOM and applies the initial language.
3. `main.js` wires the interactive components when the DOM is ready.

## Communication between scripts

`i18n.js` exposes `window.TrazzaI18n` with `t`, `setLang` and `getLang`. After every language change it dispatches the `trazza:langchange` event on `document`, and components such as the burger menu listen to it to update their labels.

## Page sections

| Section | Anchor |
|:--|:--|
| Hero | `#top` |
| How it works | `#how-it-works` |
| For carriers | `#carriers` |
| For merchants | `#merchants` |
| Comparison | `#comparison` |
| Plans | `#plans` |
| Testimonials | `#testimonials` |
| Video | `#video` |
| Footer and contact | `#contact` |

## Calls to action

Sign-in and sign-up buttons redirect to the Trazza web application under its `iam` routes, passing `role=carrier` or `role=merchant` when the profile is known.
