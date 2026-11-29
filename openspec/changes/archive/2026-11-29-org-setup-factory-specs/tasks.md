# Tasks

## 1. workspace

- [x] 1.1 `admin/org-setup.sh`: add `factory-specs` to `REPOS`, and look up its checkout through `FACTORY_SPECS_DIR` (default `<src-dir>/..`) for the first push. Verify that `shellcheck` and `bash -n` pass and that platform access and repo settings loop over it
- [x] 1.2 `admin/org-setup.sh`: in `app`, add a factory-specs ruleset (`pr_rule 1 true` + `validate` from Actions). Verify the generated rules JSON matches the live ruleset (`gh api repos/ai-os-org/factory-specs/rulesets/<id>`) except for ids
- [x] 1.3 `admin/README.md`: list factory-specs in the repos step and the rulesets summary, and document `FACTORY_SPECS_DIR`. Verify the README mentions both
- [x] 1.4 Open a PR from fresh `origin/main` in workspace and verify it is open

## 2. factory-specs

- [x] 2.1 Validate the change: `openspec validate org-setup-factory-specs --strict` passes

## Workflow follow-up

- After the PR merges, the org owner may re-run `repos` and `app` with the same `BYPASS_ADMINS` value as the original setup; expect "ruleset factory-specs: updated" and no rule changes.
- Archive this change before `factory-pr-merge-order`, which also modifies the "Rulesets" requirement.
