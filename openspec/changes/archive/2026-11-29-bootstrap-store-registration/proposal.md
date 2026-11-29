# Proposal

## Why

Workspace PR #7 (merged 2026-11-29) changed how `bootstrap.sh` registers the OpenSpec store, and specs PR #6 dropped `default_store` from `repos.yaml`, but the baseline `workspace-bootstrap` spec still describes the old behavior. A machine whose `ai-os` store was registered at a stale path (e.g. before the move to `repos/`) silently kept it, and the global `defaultStore` sent OpenSpec runs in *any* directory into the product store. The spec must say what the code now guarantees, so later changes are deltas against the truth.

## What Changes

- Store registration: the store id comes from `repos/specs/.openspec-store/store.yaml`, not `repos.yaml`.
- A registration of that id at another path is moved to `repos/specs`; a matching one (compared after `realpath`) is left alone.
- Bootstrap no longer sets a global `defaultStore`, and removes it when it names this store (from an older bootstrap). A default naming some other store is left alone.
- OpenSpec run outside a directory with its own `openspec/` no longer resolves to the product store. Factory repos still reach it through `openspec/config.yaml` (`store: ai-os`).
- No code changes: the behavior already shipped in workspace #7 and specs #6. This change only brings the spec up to date and exercises the propose → archive loop.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `workspace-bootstrap`: the "Store registration" requirement changes (stale-path move, store id from store metadata, no global defaultStore).

## Impact

- `openspec/specs/workspace-bootstrap/spec.md` in factory-specs only.
- Code it describes: `repos/workspace/bootstrap.sh` step 4 (on main since #7), `repos/specs/repos.yaml` (no `default_store` since #6).
- Developer machines bootstrapped before #7 have their `defaultStore` removed by the next `./bootstrap.sh` run.
