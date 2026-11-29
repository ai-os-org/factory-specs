# spec-authoring Specification

## Purpose
How product specs are written and checked before they become cards: templates for brief, PRD and plan, the `spec-check.sh` rules (ids, plan agreement, scenarios, purpose, size), the `validate` CI workflow in specs, and `open-spec-pr.sh` that opens the spec PR.

## Requirements

### Requirement: Templates
The specs repo SHALL provide `templates/brief.md`, `templates/prd.md` and `templates/plan.yaml`, and a PRD's files SHALL live in `briefs/<prd>/`.

#### Scenario: New PRD
- **WHEN** a PRD `discounts` is started
- **THEN** its brief, PRD and plan are `briefs/discounts/brief.md`, `prd.md` and `plan.yaml`

### Requirement: Change ids
`spec-check.sh` SHALL fail any change whose id is not kebab-case or is longer than 43 characters.

#### Scenario: Long id
- **WHEN** a plan lists a 44-character change id
- **THEN** spec-check prints "FAIL <id>: kebab-case id, at most 43 characters" and exits 1

### Requirement: Metadata agrees with the plan
For each open change in `briefs/<prd>/plan.yaml`, `spec-check.sh` SHALL require `.openspec.yaml` to have `x-prd` equal to the PRD, `x-order` equal to its 1-based position, and `x-repos` and `x-depends-on` equal to the plan's (order-insensitive). Every repo SHALL be in the catalog, excluding `specs`.

#### Scenario: Wrong order
- **WHEN** the second change in the plan has `x-order: 3`
- **THEN** spec-check prints "FAIL <id>: x-order must be 2"

### Requirement: Dependencies come first
A dependency SHALL be an earlier change in the same plan, or a change (open or archived) on `origin/main`.

#### Scenario: Forward dependency
- **WHEN** change 1 depends on change 2 of the same plan
- **THEN** spec-check fails with "depends on <dep>, which comes later"

### Requirement: Scenarios and purpose
Each open change SHALL have at least one `#### Scenario:` in its delta specs. A delta spec for a capability not yet in `openspec/specs/` SHALL have a `## Purpose` of at least 50 characters.

#### Scenario: New capability without purpose
- **WHEN** a change adds `specs/payments/spec.md`, no `openspec/specs/payments/` exists, and its Purpose is 20 characters
- **THEN** spec-check fails, naming the capability

### Requirement: Size limits
A change SHALL have at most `MAX_TASKS` (default 25) tasks, `MAX_GROUPS` (default 6) task groups, and `MAX_KB` (default 40) of Markdown. Any change over a limit SHALL fail with "split it".

#### Scenario: Too many tasks
- **WHEN** `tasks.md` has 26 checkbox lines
- **THEN** spec-check fails with "tasks=26/25 … — split it"

### Requirement: Archived changes are done
A change in the plan that has no folder but is archived (`openspec/changes/archive/<date>-<id>`, locally or on origin/main) SHALL pass without further checks.

#### Scenario: Re-checking a finished PRD
- **WHEN** every change of a plan is archived
- **THEN** spec-check prints `done <id> (archived)` for each and runs strict validate

### Requirement: Strict validation and full report
`spec-check.sh` SHALL end with `openspec validate --all --strict`, and SHALL report every failure in one run rather than stopping at the first.

#### Scenario: Two failures
- **WHEN** two changes each break a rule
- **THEN** both FAIL lines are printed and the exit code is 1

### Requirement: validate CI
On every pull request, specs' `validate` workflow SHALL run `openspec validate --all --strict` with the pinned OpenSpec version, plus `spec-check.sh` for every PRD whose brief or open change the PR touches. `validate` SHALL be a required check on specs.

#### Scenario: PR touching one PRD
- **WHEN** a PR changes `briefs/discounts/plan.yaml`
- **THEN** CI runs `./scripts/spec-check.sh discounts`

### Requirement: Spec PR
`open-spec-pr.sh <prd>` SHALL refuse to run when factory files differ from origin/main or spec-check fails. It SHALL require specs on `spec/<prd>` with no other uncommitted changes, commit the PRD's brief, plan and changes, push, and open or update one PR whose body lists the changes in plan order.

#### Scenario: PR already open
- **WHEN** an open PR from `spec/<prd>` exists
- **THEN** the push updates it and the script prints "updated <url>"
