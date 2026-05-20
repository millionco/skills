# tailwind-token-consolidation

Shrink the number of CSS custom properties / Tailwind v4 design tokens in a `globals.css` file while preserving visual fidelity.

Triggers on requests like "reduce tokens", "dedupe globals.css", "shrink @theme inline", "collapse similar colors", or any task whose goal is fewer tokens with the same look. Covers `@theme inline`, `--color-*` aliases, scoped blocks (`:root`, `.dark`, `.dashboard-page`, …), dead-token analysis, value-similar collapse, single-use inlining, and the Tailwind v4 arbitrary-value escape syntax.

See [`SKILL.md`](./SKILL.md) for the required audit-first pass order and the two reduction levers (dead deletion → value-similar collapse).

## Install

```bash
npx skills add millionco/skills/tailwind-token-consolidation
```
