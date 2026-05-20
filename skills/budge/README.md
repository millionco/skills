# budge

Floating control bar that appears after an atomic CSS / Tailwind change, so the user fine-tunes the value with ↑↓/←→ and copies a clean prompt back to the agent. Proactive in Next.js App Router projects: when an edit boils down to a single CSS property or Tailwind utility token, this skill activates automatically — no need to say "use budge".

The runtime ships as a self-contained IIFE served from [budge.design](https://budge.design); the skill just makes the visual edit and (when needed) wires up a fallback `data-budge` config element.

> Source of truth for the runtime + skill lives at [millionco/budge](https://github.com/millionco/budge). This copy is mirrored here so it installs via the `millionco/skills` collection.

See [`SKILL.md`](./SKILL.md) for the trigger gate, slide-building rules, and design-token snapping behavior. Framework install snippets live in [`references/INSTALL.md`](./references/INSTALL.md).

## Install

```bash
npx skills add millionco/skills/budge
```
