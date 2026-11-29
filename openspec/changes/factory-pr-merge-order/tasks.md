# Tasks

## 1. factory-specs

- [x] 1.1 Add `.github/workflows/merge-order.yml` (job `merge-order`, read-only permissions, body passed via env, the parsing and states from design.md). Verify `actionlint` is clean, and a fixture run of the parse step against sample bodies (none, ok, open, closed, malformed, other org, shell text) gives the expected results
- [x] 1.2 Add the `Merge after:` convention to `AGENTS.md` and to the proposal/tasks rules in `openspec/config.yaml`, replacing the prose merge-order note. Verify `openspec validate --all --strict` still passes

## 2. workspace

- [x] 2.1 Add the identical `.github/workflows/merge-order.yml`. Verify it matches the factory-specs copy (`diff` is empty) and that `actionlint` is clean
- [x] 2.2 Open a PR from fresh `origin/main` and verify the `merge-order` check runs on it and passes (no declaration)

## 3. specs

- [x] 3.1 Add the identical `.github/workflows/merge-order.yml`. Verify `diff` against the factory-specs copy is empty
- [x] 3.2 Open a PR from fresh `origin/main` and verify `merge-order` runs and passes

## 4. .github

- [x] 4.1 Add the identical `.github/workflows/merge-order.yml`. Verify `diff` against the factory-specs copy is empty
- [x] 4.2 Open a PR from fresh `origin/main` and verify `merge-order` runs and passes

## 5. workspace (rulesets, after `org-setup-factory-specs` and the four workflow PRs merge)

- [x] 5.1 `admin/org-setup.sh`: add `merge-order` (Actions, 15368) as a required check to the workspace, specs, .github and factory-specs rulesets, and update `admin/README.md`. Verify with `shellcheck`, and that the generated JSON contains the check for exactly those four repos
- [x] 5.2 Open a PR from fresh `origin/main` that carries a `Merge after:` line for the `org-setup-factory-specs` PR if that PR is still open, and verify `merge-order` passes once that PR has merged

## Workflow follow-up

- The org owner runs `./admin/org-setup.sh app …` to apply the rulesets, then checks that a PR with an open prerequisite can't be merged.
- Archive after `org-setup-factory-specs`.
