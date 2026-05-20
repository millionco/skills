# paper-flex

Convert Paper canvas / design nodes from absolute positioning into flex (auto-layout) without losing pixels.

Triggers when restructuring Paper layouts to flex via Paper MCP. Covers `x-paper-clone` preservation, clone z-order, computed spacing, shadow cleanup, SVG/image fidelity, layered cards, and screenshot verification.

See [`SKILL.md`](./SKILL.md) for the full pass order and [`SPEC.md`](./SPEC.md) / [`references/`](./references) for examples.

## Install

```bash
npx skills add millionco/skills/paper-flex
```
