# Internationalization Guide

The site uses a zero-dependency translation engine in `assets/scripts/i18n.js`. English is the default language and Spanish is applied on top of it.

## How it works

- On load, the script captures the original English text from the DOM.
- When the language changes, the Spanish dictionary replaces the content of every element with a `data-i18n*` attribute.
- Switching back to English restores the captured text, so English strings are never duplicated in JavaScript.
- The chosen language is stored in `localStorage` under `trazza-lang`.

## Language precedence

1. The `?lang=` query parameter, for example `index.html?lang=es`.
2. The value saved in `localStorage`.
3. English.

## Attributes

| Attribute | Effect |
|:--|:--|
| `data-i18n` | Replaces `textContent` |
| `data-i18n-html` | Replaces `innerHTML`, for trusted markup such as `<br>` or `<span>` |
| `data-i18n-attr` | Replaces attributes, for example `alt:carriers.photo`; separate several with `;` |

## Adding a new text

1. Add `data-i18n="my.key"` to the element, with the English text written inline.
2. Add the Spanish text to the `es` object in `assets/scripts/i18n.js`:

```js
'my.key': 'Mi texto en español',
```

## Public API

```js
window.TrazzaI18n.getLang();
window.TrazzaI18n.setLang('es');
window.TrazzaI18n.t('nav.plans');
```

## Terms page

`terms.html` contains both languages in the markup, so its content does not go through the dictionary.
