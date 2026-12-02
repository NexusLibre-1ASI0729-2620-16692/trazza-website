# Design Tokens

All tokens are CSS custom properties defined in `:root` at the top of `assets/styles/style.css`. Use them instead of hardcoded values.

## Brand

| Token | Value | Use |
|:--|:--|:--|
| `--primary` | `#0037B0` | Trazza blue, main actions |
| `--primary-hover` | `#002C8F` | Hover state of primary actions |
| `--primary-tint` | `#E6EBFF` | Soft blue backgrounds |
| `--primary-soft` | `#F2F3FF` | Lightest blue backgrounds |
| `--secondary` | `#B54708` | Merchant orange |
| `--secondary-hover` | `#963B06` | Hover state of secondary actions |
| `--secondary-tint` | `#FFF1E6` | Soft orange backgrounds |

## Status

| Token | Value | Use |
|:--|:--|:--|
| `--green` | `#006C4A` | Success and rates |
| `--green-tint` | `#D6FBEA` | Soft green backgrounds |
| `--amber` | `#8A4B00` | Warnings and detours |
| `--amber-tint` | `#FFF1D6` | Soft amber backgrounds |
| `--star` | `#F59E0B` | Rating stars |

## Text

| Token | Value |
|:--|:--|
| `--text-dark` | `#131B2E` |
| `--text-body` | `#434655` |
| `--text-light` | `#434655` |

## Surfaces and borders

| Token | Value |
|:--|:--|
| `--white` | `#FFFFFF` |
| `--bg-light` | `#F7F8FF` |
| `--border-color` | `#D5D9EE` |
| `--border-soft` | `#EAEDFF` |

## Dark areas

| Token | Value |
|:--|:--|
| `--footer-bg` | `#131B2E` |
| `--footer-text` | `#AEB6D0` |
| `--footer-line` | `#2A3350` |

## Typography

The site uses Plus Jakarta Sans, loaded from Google Fonts with weights 400, 500, 600 and 700.

## Rule

Do not add new colors directly in a rule. Define a token in `:root` first and reference it.
