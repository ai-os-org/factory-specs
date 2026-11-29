# factory-specs

Spec-driven development of the ai-os software factory itself, with plain [OpenSpec](https://openspec.dev).
The product's specs live in the `ai-os` store (`ai-os-org/specs`); this repo holds the specs of the factory
that builds the product.

- `openspec/specs/`: what the factory does today, one capability per folder.
- `openspec/changes/`: proposed factory changes. Each ships as one PR per touched repo (`workspace`, `specs`,
  `.github`), then is archived here.
- `docs/`: the v1 design (rev 3).

Setup: clone this repo, then clone the org repos into `repos/` (gitignored). Run Claude Code or Codex from the
root. See `AGENTS.md`.
