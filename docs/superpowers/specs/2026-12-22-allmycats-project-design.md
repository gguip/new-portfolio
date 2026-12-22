# Add AllMyCats to the Projects section

## Intent

AllMyCats now lives at its own domain, `https://allmycats.gguip.dev/`, but the
portfolio's Projects section does not list it. Add it as a project card so
visitors can find it.

## Goals

- A fourth project card for AllMyCats, linking to `https://allmycats.gguip.dev/`.
- Title and description in all three locales (pt, en, es).
- A screenshot consistent with the existing cards.
- Bonus, in the AllMyCats repo: replace the README placeholder
  `Live: add deploy URL here` with the new domain.

## Non-goals

- No change to the Projects component, card layout, or other projects.
- No new routes, redirects, or styling.

## Approaches

1. **Follow the existing data pattern (chosen).** Add an entry to
   `src/content/projects.ts`, copy to `messages/{pt,en,es}.json`, and an image
   in `public/screenshots/`. The component already renders whatever the list
   holds, so nothing else changes.
2. Hard-code a card in `Projects.tsx`. Rejected: breaks the data-driven
   pattern and the i18n flow every other card uses.

## Decisions (approved)

- **Id:** `proj-4` (next free id; ids are keys, not display order).
- **Position:** second in the array, right after TirzeFlow.
- **URL:** `https://allmycats.gguip.dev/`
- **Image:** `/screenshots/allmycats.png`, a capture of the live site's hero
  at 1200×924, matching `tirzeflow.png`.
- **Technologies:** `Vue.js`, `Quasar`, `TypeScript`, `vue-i18n`, `Vitest`.
- **Title:** `AllMyCats` in every locale.
- **Description (pt):** "Site da Catastrophe, uma casa com dezessete gatos
  resgatados: galeria com a personalidade de cada um, linha do tempo de como a
  família cresceu e área de apoio à adoção. Em três idiomas."
- **Description (en/es):** translations of the pt text in the same tone as the
  existing entries.

## Left to the builder

- Exact en/es wording.
- How the screenshot is captured, as long as it is the live hero at 1200×924.

## Verification

- `npm run lint` and `npm run build` pass.
- The dev server shows the card second in `/pt`, `/en` and `/es`, with image,
  link and badges.
