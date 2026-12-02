# Unslop — UI Design Craft & Redline Polish Skill

Turns AI-generated ("vibecoded") interfaces into deliberate, bespoke products — fixing spacing, color harmony, iconography, copywriting, typography, layout proportions, data visualizations, visual storytelling, and subtle motion across **9 ordered design passes**.

Works seamlessly on **React, Tailwind CSS, HTML/CSS, dashboards, SaaS apps, and landing pages** (including full RTL script support).

> **Attribution & License**: Created by **Damir Sokolovsky** ([@heydamir](https://x.com/heydamir) · [heydamir.design/unslop](https://heydamir.design/unslop)).  
> Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — please preserve this credit in all copies or adaptations.

---

## Visual Reference Preview

| Landing Hero Polish | Dashboard Craft |
|---|---|
| ![Hero Unslop Reference](./references/refs/unslop-hero-after.webp) | ![Dashboard Unslop Reference](./references/refs/unslop-dashboard-after.webp) |

---

## How the 9-Pass Workflow Works

1. **Inspect & Snapshot**: View rendered screens (or capture live sites cleanly with `scripts/snapshot.mjs`).
2. **Audit Slop Tells**: Scan against `references/signs.md` (neon glows, gradient text, emoji clutter, inconsistent spacing, hype copy, template layout proportions). Applies `references/rtl.md` automatically for Arabic, Persian, Urdu, or Hebrew.
3. **Set Product Direction**: Define **Product, Character, World, Moments, and Signature** grounded in what the product actually does — never generic trends.
4. **Execute 9 Ordered Passes** (values curated in `references/tokens.md`):
   1. **Spacing** — `4px` grid rhythm, aligned columns, sidebar density
   2. **Color** — One tinted neutral ramp, quiet chrome, `>= 4.5:1` accent contrast, zero rainbow washes
   3. **Icons** — Uniform stroke (`1.5px`), single icon library (e.g., Lucide), zero emoji badges
   4. **Copy** — Specific value headlines, no exclamation hype, tabular real metrics
   5. **Type** — Character-matched families, calm weights (`400–600`), sentence case, `tabular-nums`
   6. **Layout** — Real viewport proportions, optical scene heroes, clear hierarchy
   7. **Details** — Nested radii math, focused single lead chart, clean active/focus states
   8. **Visuals** — Real product previews or scenes (`references/visuals.md`) replacing abstract blobs
   9. **Motion** — Purposeful state transitions (`opacity` / `transform` / color), removing idle bounce/pulse
5. **Verify & Ship**: Re-render and validate against the 18-point checklist at the bottom of `SKILL.md` (plus optional redlined CSS morph story videos via `scripts/story.mjs`).

---

## Installation

### Antigravity / Claude Code / Codex / Agent Skills CLI
Clone directly into your project's `.agents/skills/` or global skills folder:

```bash
git clone https://github.com/Lumin-Labs-Digital/unslop.git .agents/skills/unslop
```

Or copy into your user-level skills directory (`~/.gemini/config/skills/unslop` or `~/.claude/skills/unslop`).

### Optional Script Dependencies (`snapshot.mjs` & `story.mjs`)
Only needed if capturing live URLs or rendering animated story videos:
```bash
npm install -D playwright && npx playwright install chromium
# macOS video rendering also uses ffmpeg:
brew install ffmpeg
```

---

## Included Utilities (`scripts/`)
- **`scripts/snapshot.mjs`**: Captures a clean local HTML snapshot + `original.live.png` from any live URL or local HTML file (`node scripts/snapshot.mjs <url> unslop/original.html`).
- **`scripts/story.mjs`**: Renders step-by-step CSS morph comparison videos with animated redline measurements (`node scripts/story.mjs unslop-story/story.html unslop-story.mp4`).

---

## Repository Structure
- [`SKILL.md`](./SKILL.md) — Core instructions, direction template, 9 passes, story spec & QA checklist
- [`references/`](./references/) — Visual tells (`signs.md`), design tokens (`tokens.md`), visual style rules (`visuals.md`), code effects (`effects.md`), RTL guide (`rtl.md`), and before/after artwork (`refs/`)
- [`scripts/`](./scripts/) — Playwright snapshot and CSS morph story video renderer
- [`agents/openai.yaml`](./agents/openai.yaml) — Agent interface descriptor
- [`LICENSE`](./LICENSE) — CC BY 4.0 license & attribution notice
