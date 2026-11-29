# factory-pr-ordering Specification

## Purpose

How the PRs that deliver one factory change across repos (workspace, specs, .github, factory-specs) declare which PRs must merge first, and how GitHub refuses to merge a PR before its prerequisites.

## Requirements

### Requirement: Declaring prerequisites
A factory PR SHALL declare each prerequisite PR on its own line in the PR body, exactly `Merge after: ai-os-org/<repo>#<number>`. A PR with no such line has no prerequisites.

#### Scenario: One prerequisite
- **WHEN** a specs PR body contains the line `Merge after: ai-os-org/workspace#7`
- **THEN** workspace PR #7 is that PR's only prerequisite

#### Scenario: No declaration
- **WHEN** a PR body has no `Merge after:` line
- **THEN** the `merge-order` check passes

### Requirement: Malformed declarations fail
A body line starting with `Merge after:` that does not match the exact form, or names a repo outside `ai-os-org`, SHALL fail the `merge-order` check, naming the line.

#### Scenario: Typo
- **WHEN** the body contains `Merge after: workspace#7`
- **THEN** the check fails with "malformed Merge after line: Merge after: workspace#7"

#### Scenario: Another org
- **WHEN** the body contains `Merge after: other-org/tool#3`
- **THEN** the check fails, because only ai-os-org repos are allowed

### Requirement: Open prerequisites block
The `merge-order` check SHALL fail while any declared prerequisite PR is open. It SHALL name the PR and say to re-run the check, or edit the PR body, once that PR merges.

#### Scenario: Prerequisite still open
- **WHEN** a PR declares `Merge after: ai-os-org/workspace#7` and workspace #7 is open
- **THEN** the check fails with "waiting for ai-os-org/workspace#7 to merge; re-run this check (or edit the PR body) after it merges"

#### Scenario: Prerequisite merged, check re-run
- **WHEN** workspace #7 has merged and the check is re-run
- **THEN** the check passes

### Requirement: Closed prerequisites block
A declared prerequisite closed without merging SHALL fail the `merge-order` check until the line is removed or replaced. A PR number that doesn't exist SHALL fail the same way.

#### Scenario: Prerequisite abandoned
- **WHEN** the declared PR was closed without merging
- **THEN** the check fails with "ai-os-org/<repo>#<n> was closed without merging: remove or replace the Merge after line"

### Requirement: When the check runs
The `merge-order` check SHALL run when a PR is opened, reopened, edited or gets new commits. It SHALL NOT re-run on its own when a prerequisite merges, so a person re-runs it.

#### Scenario: Body edited
- **WHEN** someone removes the `Merge after:` line from a failing PR
- **THEN** the check runs again and passes

### Requirement: The body is data
The check SHALL only parse `Merge after:` lines and read PR state through the GitHub API. It SHALL NOT run, evaluate or follow any other text from the PR, and SHALL run with read-only permissions.

#### Scenario: Shell text in the body
- **WHEN** the body contains `$(rm -rf /)` or a backtick command
- **THEN** the check treats it as text and ignores it

### Requirement: Required in the factory repos
The `main` rulesets of workspace, specs, .github and factory-specs SHALL require the `merge-order` check. Product feature PRs need no declaration, so the check passes for them.

#### Scenario: Merging too early
- **WHEN** a specs PR declares an open workspace PR as a prerequisite
- **THEN** GitHub refuses to merge the specs PR

#### Scenario: Product spec PR
- **WHEN** a `spec/<prd>` PR in specs has no `Merge after:` line
- **THEN** `merge-order` passes and only `validate` and review gate it

### Requirement: Factory changes declare their order
When one PR of a factory change needs another's file or key, the dependent PR's body SHALL carry a `Merge after:` line for it. factory-specs' agent guide and task rules SHALL say so.

#### Scenario: Two-repo change
- **WHEN** a change removes a key in specs that workspace still reads until its own PR lands
- **THEN** the specs PR body says `Merge after: ai-os-org/workspace#<n>`
