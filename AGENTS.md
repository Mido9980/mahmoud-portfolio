# Repository notes (Base44 sandbox)

Static site: plain HTML/CSS/JS, no build step, no package manager, no server code.

## Running it here
- `docker-compose.base44.yml` serves the repo from a `python:3.12-slim` container with
  `python -m http.server 3000` on host port 3000, repo bind-mounted at `/app`.
- No hot reload. After editing, refresh the preview (`reload_preview`) — files are read
  fresh on each request, so nothing needs rebuilding.
- No secrets and no environment variables are required.

## Structure
- `index.html` — every page is a `<section class="page" id="...">`, hash routing
  (`#playbook`), nav links carry `data-i="nav_*"` keys.
- `app.js` — routing (`pages` array must include any new page id), rendering and i18n binding.
  Text nodes are filled from `data-i` keys; repeated content is built from data files.
- `i18n.js` — five language blocks (`en, ar, fr, de, es`). A new UI string must be added to
  **all five** blocks, otherwise it falls back to English.
- `playbook.js` — `window.PLAYBOOK`: the game-build workflow stages, each with its own
  strings in all five languages (`t, s, r, d, g, p`).
- `data.js` — portfolio items, social links, email, WhatsApp number.

## Verify a change
- Open `http://localhost:3000/#<page>` and check the section renders (pages other than the
  routed one are hidden).
- Switch the language selector to Arabic to confirm RTL text and no English leftovers.
