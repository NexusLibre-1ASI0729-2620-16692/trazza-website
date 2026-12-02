# Security Policy

## Supported versions

Security fixes are applied to the latest released version of the Trazza landing page, published from the `main` branch.

## Reporting a vulnerability

Do not open a public issue for a security problem.

Report it privately to the NexusLibre maintainers through the GitHub private vulnerability reporting feature of this repository, or contact a maintainer directly. Include:

- A description of the problem and its impact.
- Steps to reproduce it.
- The affected page or commit.

The team will acknowledge the report, assess it and publish a fix in a patch release when it is confirmed.

## Guidelines for contributors

- Never commit credentials, tokens or personal data.
- Do not inject untrusted content with `innerHTML`; use `data-i18n` for plain text and reserve `data-i18n-html` for trusted markup written by the team.
- Add `rel="noopener"` to links that open in a new tab.
