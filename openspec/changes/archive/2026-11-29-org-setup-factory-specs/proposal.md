# Proposal

## Why

`ai-os-org/factory-specs` was created by hand on 2026-11-29: repo settings, platform `maintain`, secret scanning, and a `main` ruleset requiring a PR with 1 code-owner approval and the `validate` check. `admin/org-setup.sh` is the org's idempotent record of setup, and it doesn't know this repo. Re-running it won't restore or repair the repo's settings, and a fresh org built from it would lack the repo entirely. Because the org-administration spec says org-setup covers every repo, the code and the spec disagree.

## What Changes

- `admin/org-setup.sh` knows `factory-specs` as an org repo.
- `repos` step:
  - creates it if it's missing;
  - applies the standard settings (squash only, delete branch on merge, no auto-merge, Projects off, secret scanning and push protection where the plan allows);
  - gives platform `maintain`.
- It is pushed from its own location, not `<src-dir>/factory-specs`: the factory-specs checkout is the parent of the dev clones (`~/work/pub/ai-os-org`), not a sibling of them. How org-setup finds it is a design decision.
- `app` step: a `main` ruleset with no deletion, no force-push, a PR with 1 code-owner approval (squash), and the `validate` check from Actions. This matches what was set by hand, so re-running changes nothing.
- No `factory` environment: factory-specs runs no App workflows.
- factory-specs stays out of `specs/repos.yaml`, so the factory scripts never touch it.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `org-administration`: "Repo settings", "Teams and access" and "Rulesets" cover factory-specs. The index requirement already handles it as a repo outside the catalog.

## Impact

- `repos/workspace/admin/org-setup.sh`, plus `admin/README.md` if it lists the repos. A guardrail file, so it needs explicit human review.
- Live org: a re-run of `repos` and `app` should report "updated" for factory-specs with no effective change. Verify by diffing `gh api repos/ai-os-org/factory-specs/rulesets/<id>` before and after.
- If `factory-pr-merge-order` lands first, its `merge-order` check is added to this ruleset too. Whichever change merges second includes it.
