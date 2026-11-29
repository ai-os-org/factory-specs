# factory-specs: developing the ai-os factory

This repo specifies the factory itself, with plain OpenSpec (`openspec-*` skills). It is **factory development,
not a factory session**.

## Layout
- `openspec/`: this project (config, `specs/` = current factory behavior, `changes/`). Not a store, not in
  `repos/specs/repos.yaml`, so the factory never makes cards for it.
- `docs/`: the rev 3 design. The code on `main` wins where they differ.
- `repos/` (gitignored): dev clones of the org repos. Factory code lives in `repos/workspace`, `repos/specs`
  and `repos/.github`.
- `~/ai-os` is the runtime checkout. Don't edit it; pull merged changes there with `./scripts/update.sh`.

## Rules
- The `AGENTS.md`/`CLAUDE.md` files inside `repos/*` are written for factory sessions. Their facts about the code
  hold; their workflow rules (`./scripts/git.sh`, `/factory:*`, no plain git) do not apply here.
- Never edit `repos/specs/openspec/`: that is the product store.
- Each repo's part of a change is its own PR, branched from fresh `origin/main`. Never stack PRs: repos are
  squash-only.
- When one PR needs another's key or file, put `Merge after: ai-os-org/<repo>#<number>` on its own line in the
  dependent PR's body. The required `merge-order` check blocks the merge until that PR has merged; re-run the check
  (or edit the body) once it has. A prerequisite closed without merging blocks until the line is removed or replaced.
- Guardrail files need explicit human review, so call them out: `.claude/`, `.codex/`, `scripts/hooks/`,
  workflows, `GUARDRAILS.md`, `CODEOWNERS`, `admin/org-setup.sh`.
- Run `shellcheck` and `bash -n` on every changed script.
- OpenSpec is pinned to 2.2.0. A new capability needs a `## Purpose` of at least 50 characters.
- Before merging an archive here, run `openspec validate --all --strict`.
