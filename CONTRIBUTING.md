# Contributing to the Trazza Landing Page

Thank you for contributing to the Trazza landing page by NexusLibre.

## Project rules

- The site is static: HTML, CSS and vanilla JavaScript, with no build step and no dependencies.
- Every visible text needs an English and a Spanish version. See [docs/i18n-guide.md](docs/i18n-guide.md).
- Styles live in `assets/styles/style.css` and use the design tokens defined in `:root`. See [docs/design-tokens.md](docs/design-tokens.md).
- Behavior lives in `assets/scripts/main.js`; translations live in `assets/scripts/i18n.js`.

## Git workflow

The team follows Git Flow:

- `main`: released versions, tagged with SemVer (for example `v1.0.0`).
- `develop`: integration branch; pull requests target it.
- `feature/<short-description>`: new work, branched from `develop`.
- `release/v<MAJOR.MINOR.PATCH>` and `hotfix/v<MAJOR.MINOR.PATCH>`: release preparation and urgent fixes.

## Conventional Commits

Use the format `<type>(<scope>): <short summary in imperative mood>`.

| Type | Use |
|:--|:--|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting or CSS-only changes |
| `refactor` | Code change that is neither a fix nor a feature |
| `chore` | Maintenance tasks |

Write commit messages in English.

## Pull requests

1. Branch from `develop`.
2. Check the page in English and Spanish, on desktop and mobile widths.
3. Open the pull request against `develop` and complete the template.
