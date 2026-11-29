# Proposal

## Why

A factory change often spans repos (workspace, specs, .github, factory-specs), and one PR can depend on another's key or file. Today the only ordering is a sentence in the PR body. On 2026-11-29, specs #6 (which removed `default_store`) merged two minutes before workspace #7 (which stopped reading it), against the order both PR bodies stated; for that window `bootstrap.sh` on main read a missing key. Product changes have `x-order`, `x-depends-on` and the QA plan gate; factory PRs have nothing. The gate should be lightweight and mechanical rather than relying on a reviewer reading prose.

## What Changes

- A PR in a factory repo can declare its prerequisites with one line per dependency in its body: `Merge after: ai-os-org/<repo>#<number>`.
- A new `merge-order` check runs on every PR in workspace, specs, .github and factory-specs. It fails while any declared prerequisite is open or closed without merging, and passes when there are none or all have merged. It reads only lines that match the exact pattern, only for repos in `ai-os-org`, and treats the rest of the body as data.
- The check re-runs when the PR body is edited, and can be re-run once a prerequisite merges (the trigger for the re-run is a design decision).
- The org rulesets for workspace, specs and .github require `merge-order` (via `admin/org-setup.sh`), and factory-specs' ruleset requires it too.
- factory-specs' guide and task rules require a `Merge after:` line whenever one PR of a change needs another, replacing the prose "merge order" note.
- Product feature PRs (`feat/*`, `revert/*`, `spec/*`) need no line, so the check passes for them. Their order stays with `merge-feature.sh` and QA.

## Capabilities

### New Capabilities

- `factory-pr-ordering`: how PRs that deliver a factory change declare and enforce their merge order across repos.

### Modified Capabilities

(none). The requirement that the rulesets of workspace, specs, .github and factory-specs need `merge-order` lives in `factory-pr-ordering`, so this change doesn't touch the org-administration "Rulesets" requirement that `org-setup-factory-specs` also modifies.

## Impact

- New workflow (and a small script it calls) in workspace, specs, .github and factory-specs. Where it lives and how it is shared (copied per repo vs a reusable workflow in `.github`) is a design decision.
- `repos/workspace/admin/org-setup.sh`: rulesets gain the check. The factory-specs ruleset is updated by hand until org-setup knows that repo (a separate change).
- factory-specs `AGENTS.md` and `openspec/config.yaml` rules: the `Merge after:` convention.
- These are guardrail files (workflows, rulesets, `org-setup.sh`) and need explicit human review.
- Design decisions taken with the user:
  - Decided on 2026-11-29: a blocked PR is re-checked manually (re-run the check or edit the PR body), and a prerequisite closed without merging blocks until the line is removed or replaced.
