# Tasks

## 1. factory-specs

- [x] 1.1 Confirm step 4 of `bootstrap.sh` on workspace `origin/main` reads the store id from `.openspec-store/store.yaml`, moves a stale registration, and only unsets a `defaultStore` that names this store: verify by running that step against a scratch `~/ai-os` layout for the stale, matching (symlink) and default-store scenarios
- [x] 1.2 Confirm specs `origin/main:repos.yaml` has no `default_store` and nothing in any repo reads it: verify with `git grep -n default_store origin/main` in workspace and specs (no hits)
- [x] 1.3 Validate the change: `openspec validate bootstrap-store-registration --strict` passes

## Workflow follow-up

- Archive the change (`openspec archive bootstrap-store-registration`) before `gitleaks-capability-check`, which also modifies `workspace-bootstrap`.
