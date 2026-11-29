## MODIFIED Requirements

### Requirement: Repo settings
Every repo, including factory-specs, SHALL allow only squash merges (title from the PR), delete branches on merge, and have Projects off. Only specs SHALL allow auto-merge. Secret scanning and push protection SHALL be on where the plan allows.

#### Scenario: Merge commit attempted
- **WHEN** someone tries a merge commit on any factory repo
- **THEN** GitHub doesn't offer it

#### Scenario: factory-specs settings drift
- **WHEN** someone turns on merge commits in factory-specs and `org-setup.sh repos` runs again
- **THEN** factory-specs is back to squash-only

### Requirement: Teams and access
The teams architects, product-leads, platform and qa SHALL exist. Platform SHALL maintain every repo, including factory-specs. Architects and product-leads SHALL be able to push to specs, qa to e2e-tests, and architects to the services and web-app.

#### Scenario: Platform access
- **WHEN** `repos` runs
- **THEN** platform has maintain on every repo in REPOS, factory-specs included

### Requirement: Rulesets
Every default branch SHALL forbid deletion and force-push. In addition:
- specs, factory-specs: a PR with 1 code-owner approval plus `validate`;
- workspace: a PR with 1 code-owner approval;
- services and web-app: a PR, plus `ci` from Actions and `factory/qa` from the App;
- e2e-tests: the same, with 1 code-owner approval;
- .github: a PR, with the App allowed to bypass.

With `BYPASS_ADMINS=1`, org admins MAY merge PRs without the required approvals.

#### Scenario: Direct push
- **WHEN** someone pushes directly to workspace main
- **THEN** GitHub rejects it

#### Scenario: factory-specs without validate
- **WHEN** a factory-specs PR's `validate` check fails
- **THEN** GitHub refuses to merge it

#### Scenario: Re-run on the live org
- **WHEN** `org-setup.sh app` runs against ai-os-org, where the factory-specs ruleset was created by hand with the same rules
- **THEN** it reports "ruleset factory-specs: updated" and the ruleset's rules are unchanged
