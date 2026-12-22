# AllMyCats Project Card Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** List AllMyCats as the second card in the portfolio's Projects section, linking to `https://allmycats.gguip.dev/`.

**Architecture:** Data-only change. `src/components/sections/Projects.tsx` already renders every entry of `projects` from `src/content/projects.ts`, reading title and description from `messages/<locale>.json` under `projects.<id>`. Add one entry, its copy in three locales, and a screenshot. A second, separate task fixes the README placeholder in the AllMyCats repo.

**Tech Stack:** Next.js 16 (App Router, Turbopack), next-intl, TypeScript, Tailwind. No test runner in this repo; verification is `npm run lint`, `npm run build`, and rendered HTML.

**Spec:** `docs/superpowers/specs/2026-12-22-allmycats-project-design.md`

## Global Constraints

- Id `proj-4`; array position second, right after `proj-3` (TirzeFlow).
- URL exactly `https://allmycats.gguip.dev/`.
- Image path `/screenshots/allmycats.png`, 1200×924 PNG.
- Technologies exactly `["Vue.js", "Quasar", "TypeScript", "vue-i18n", "Vitest"]`.
- Title `AllMyCats` in pt, en and es.
- pt description verbatim: "Site da Catastrophe, uma casa com dezessete gatos resgatados: galeria com a personalidade de cada um, linha do tempo de como a família cresceu e área de apoio à adoção. Em três idiomas."
- No new dependencies (`rules.md`). No changes to `Projects.tsx` or other projects.
- Node comes from nvm: prefix shell commands with `export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"; unset -f npm node 2>/dev/null;` and call `command npm ...`.

## Review Focus

- Missing message key in one locale: next-intl throws or prints the raw key `projects.proj-4.title` on that locale's page. Task 1 Step 5 greps all three locales.
- Screenshot captured before the page finished animating, giving a blank or half-faded hero. Task 1 Step 2 has the implementer look at the image.
- Wrong order: card appended last instead of second. Task 1 Step 5 checks order in the HTML.
- JSON trailing comma or broken escaping in `messages/*.json` breaks the whole build. Task 1 Step 4 runs the build.
- en/es copy drifting from the pt meaning (e.g. dropping "rescued" or "three languages"). Reviewer compares against the pt text.

---

### Task 1: AllMyCats card in the portfolio

**Files:**
- Create: `public/screenshots/allmycats.png`
- Modify: `src/content/projects.ts` (insert after the `proj-3` object)
- Modify: `messages/pt.json`, `messages/en.json`, `messages/es.json` (key `projects.proj-4`)

**Interfaces:**
- Consumes: `ProjectMeta` from `src/types/index.ts` (`id: string; url?: string; image?: string; technologies: string[]`).
- Produces: nothing other tasks use.

- [ ] **Step 1: Capture the screenshot**

Run from the repo root:
```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
  --window-size=1200,924 --virtual-time-budget=8000 \
  --screenshot="$PWD/public/screenshots/allmycats.png" "https://allmycats.gguip.dev/#/"
sips -g pixelWidth -g pixelHeight public/screenshots/allmycats.png
```
Expected: `pixelWidth: 1200`, `pixelHeight: 924`.

- [ ] **Step 2: Inspect the screenshot**

Open `public/screenshots/allmycats.png` and confirm it shows the olive hero with "Gatos. Caos. Carinho." fully visible. If blank or faded, raise `--virtual-time-budget` and repeat Step 1.

- [ ] **Step 3: Add the data and copy**

- `src/content/projects.ts`: new object `{ id: "proj-4", url, image, technologies }` with the Global Constraints values, placed second.
- `messages/pt.json`: `"proj-4": { "title": "AllMyCats", "description": "<pt text from Global Constraints>" }` inside `projects`.
- `messages/en.json` / `messages/es.json`: same key, title `AllMyCats`, description translated from the pt text in the tone of the neighboring entries.

- [ ] **Step 4: Lint and build**

Run: `command npm run lint && command npm run build`
Expected: lint exits 0; build ends with the route table and no errors.

- [ ] **Step 5: Verify rendered output in every locale**

With `command npm run dev -- -p 3001` running in the background:
```bash
for l in pt en es; do
  html=$(curl -s http://localhost:3001/$l)
  echo "$l card=$(echo "$html" | grep -c 'allmycats.gguip.dev') rawkey=$(echo "$html" | grep -c 'projects.proj-4')"
  echo "$html" | grep -oE 'href="https://(tirzeflow.app|allmycats.gguip.dev|gohoot.vercel.app|roqueos.com.br)[^"]*"' | uniq | head -4
done
```
Expected per locale: `card` ≥ 1, `rawkey=0`, and hrefs in order tirzeflow.app, allmycats.gguip.dev, gohoot.vercel.app, roqueos.com.br. Stop the dev server afterwards.

- [ ] **Step 6: Commit**

```bash
git add public/screenshots/allmycats.png src/content/projects.ts messages/pt.json messages/en.json messages/es.json
git commit -m "feat(projects): add AllMyCats project card"
```

### Task 2: README live link in the AllMyCats repo

Repo: `~/Desktop/Projects/new-all-my-cats`, branch `fix/custom-domain` (already exists, holds the meta-tag fix).

**Files:**
- Modify: `README.md:7`

- [ ] **Step 1: Replace the placeholder**

Line 7 becomes exactly: `🔗 **Live:** [allmycats.gguip.dev](https://allmycats.gguip.dev/)`

- [ ] **Step 2: Verify**

Run: `grep -n "Live:" README.md && grep -c "add deploy URL here" README.md`
Expected: line 7 shows the new link; count is `0`.

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs(readme): add live site link"
```
