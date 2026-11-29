# org-administration Specification

## Purpose
How the ai-os-org GitHub organisation is set up and described: `admin/org-setup.sh` creates the Project, teams, repos, settings, environments, secrets and rulesets, and the `.github` repo-index workflow builds the org's repository index from each repo's REPOSITORY.md.

## Requirements

### Requirement: Idempotent, ordered setup
`admin/org-setup.sh` SHALL offer the subcommands `project`, `repos <src-dir>` and `app <app-id> <client-id> <key.pem>`, run in that order. Each step SHALL check what exists before creating or changing it, so re-running is safe.

#### Scenario: Re-run project
- **WHEN** `org-setup.sh project` runs and the Project's Status options are already right
- **THEN** it changes nothing and prints the project_number

### Requirement: Free plan needs public repos
Repos SHALL default to public. The script SHALL warn when `VISIBILITY=private` is used on the Free plan, since rulesets and environments are not enforced there.

#### Scenario: Private on Free
- **WHEN** `VISIBILITY=private` and the org plan is free
- **THEN** the script prints the warning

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

### Requirement: App environments
`app` SHALL require the App to be installed on all repositories. It SHALL create a `factory` environment, deployable from main only, in specs, workspace and .github, holding `FACTORY_APP_CLIENT_ID` as a variable and `FACTORY_APP_KEY` as a secret, never as org or repo secrets.

#### Scenario: App on selected repos
- **WHEN** the App's repository selection is not "all"
- **THEN** `app` stops with "STOP: the App … is not installed on all repositories"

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

### Requirement: Org repo index
`repo-index` in `.github` SHALL run nightly and on dispatch. It SHALL read REPOSITORY.md from every non-archived repo the App can see and require front matter `name` (equal to the repo), `kind`, `owner` and `summary`. It SHALL fail for catalog repos that lack one, list the other repos that lack one as missing, and commit the built index as the App.

#### Scenario: Repo outside the catalog without REPOSITORY.md
- **WHEN** a repo not in specs/repos.yaml has no REPOSITORY.md
- **THEN** it is listed as missing and the run does not fail for it
