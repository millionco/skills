# skills

Agent skills published by Million Software, Inc.

## Install

Install everything in this repo into your local agent (Claude Code, Cursor, Codex, etc.):

```bash
npx skills add millionco/skills
```

Or pick a single skill:

```bash
npx skills add millionco/skills/<skill-name>
```

## Skills

| Skill | What it does |
|---|---|
| [`budge`](./skills/budge) | Drop a floating control bar on the page after an atomic CSS / Tailwind change so the user can fine-tune the value with arrow keys |
| [`grug`](./skills/grug) | Respond in grug voice — simple, blunt, cave-developer wisdom on any topic |
| [`interactive-hit-areas`](./skills/interactive-hit-areas) | Kill hover/click dead zones between spaced interactive elements by separating the hit area from the visual area (flush full-slot targets, spacing moved inside) |
| [`paper-flex`](./skills/paper-flex) | Convert Paper canvas / design nodes from absolute positioning to flex without losing pixels |
| [`paper-to-code-components`](./skills/paper-to-code-components) | Turn Paper designs into React/Next code with component boundaries identified before JSX grows |
| [`reconcile-paper-sync`](./skills/reconcile-paper-sync) | Make a built Paper-derived app match the design, using a local paper-sync project as the canonical render: port real fonts, then screenshot-diff against `?preview#<frame>` |
| [`tailwind-token-consolidation`](./skills/tailwind-token-consolidation) | Shrink the number of CSS custom properties / Tailwind v4 tokens in `globals.css` while preserving visuals |

Each skill folder has its own `README.md` (short summary) and `SKILL.md` (full agent instructions).

## License

MIT © Million Software, Inc.
