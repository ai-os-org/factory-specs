# Design

## Context

`admin/org-setup.sh` drives everything from two arrays: `REPOS` (every org repo, used for creation, settings and platform access) and `CODE` (repos gated by QA). In `repos <src-dir>`, it looks for each repo at `<src-dir>/<repo>` to do the first push. factory-specs is checked out *above* the dev clones (`~/work/pub/ai-os-org`, with the clones in `repos/`), so `<src-dir>/factory-specs` doesn't exist.

## Goals / Non-Goals

**Goals:** factory-specs is created, configured, given to platform and protected by org-setup, the same way as the other repos. Re-running against the live org changes nothing.

**Non-Goals:**
- a `factory` environment or App secrets for factory-specs (it runs no App workflows);
- adding it to `specs/repos.yaml`;
- the `merge-order` check (change `factory-pr-merge-order`).

## Decisions

- **Add `factory-specs` to `REPOS`, not to `CODE`.** It gets the shared settings and platform `maintain` for free, and no QA gate.
- **Find its checkout via `FACTORY_SPECS_DIR`, default `<src-dir>/..`.** That default matches the layout we use. Alternatives:
  - require `<src-dir>/factory-specs`: it would force a second clone;
  - hard-code `~/work/pub/ai-os-org`: personal, and wrong on other machines.

  The directory is used only for the first push, which is skipped once GitHub has a main.
- **Its ruleset uses the same helper as specs: `pr_rule 1 true` plus `checks_rule` with `validate` from Actions (15368).** Only `ruleset()` writes rulesets, so `BYPASS_ADMINS` behaves the same as elsewhere.
- **Update the admin README:** list factory-specs in step 4's repo list and step 6's ruleset summary.

## Risks / Trade-offs

- [Risk] A re-run against the live org overwrites the hand-made ruleset. → It uses the same rules and the `main` name, so it's an update in place; the tasks diff the ruleset before and after.
- [Risk] `BYPASS_ADMINS` is unset on a re-run, which would drop the admin bypass the hand-made ruleset has. That applies to every repo's ruleset, not just this one. → Run with the same `BYPASS_ADMINS` value the org was set up with (noted in tasks).

## Migration Plan

Merge the workspace PR. The org owner re-runs `./admin/org-setup.sh repos <src>` and `./admin/org-setup.sh app …` when convenient. Nothing breaks if they don't, since the live state already matches.
