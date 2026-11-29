# feature-build Specification

## Purpose
How a developer and agent build one change locally: pick up the card and branches, verify against the full stack as QA will, check that every spec scenario has a passing e2e test, open one PR per repo, and merge main in when behind.

## Requirements

### Requirement: Pickup checks the card
`pickup.sh <issue>` SHALL refuse an issue that is not an App-created card, a card assigned to someone else, and a change whose `x-depends-on` entries are neither archived on specs main nor verified-on-main.

#### Scenario: Dependency not verified
- **WHEN** the change depends on `x`, and `x` is not archived and its card lacks the App's verified-on-main
- **THEN** pickup exits with "Blocked: <id> depends on x, which isn't verified-on-main yet"

### Requirement: Pickup claims the card safely
Pickup SHALL assign the card to the caller, re-read the assignees, and withdraw if someone else claimed it at the same moment.

#### Scenario: Race
- **WHEN** after assigning, the assignees are two people
- **THEN** pickup removes its own assignment and stops

### Requirement: Feature branches
Pickup SHALL put specs and every repo in `x-repos` on `feat/<id>`. It SHALL track `origin/feat/<id>` when that exists, otherwise branch from the default branch after deleting a leftover local branch whose PR merged. It SHALL stop on uncommitted changes. It SHALL record `.factory/active-feature` and `.factory/active-prd` and print the change id last.

#### Scenario: Started on another machine
- **WHEN** `origin/feat/<id>` exists in svc-orders
- **THEN** pickup switches svc-orders to a local `feat/<id>` tracking it

### Requirement: Local verify mirrors QA
`verify.sh <id>` SHALL:
- put untouched repos on their up-to-date default branch, noting any it can't;
- check `compose.yaml` against the allow-list;
- run unit tests for touched services and frontends;
- run the stack and the full e2e suite under a compose project name unique to the checkout;
- run the scenario check.

It SHALL write `.factory/verify/<id>.json` with `status: passed|failed`, and it SHALL be advisory only.

#### Scenario: Unit tests fail
- **WHEN** `./scripts/test.sh svc-orders` fails
- **THEN** the report has `unit: [{repo: svc-orders, unit: failed}]`, status failed, and verify exits 1

### Requirement: Every scenario has a passing test
`scenario-check.sh` SHALL turn each `#### Scenario:` title in the change's delta specs into a slug: lower case, each run of other characters replaced by `-`, edges trimmed. It SHALL then require a Playwright test tagged `@<id>/<slug>` whose runs are all `expected` or `flaky`.

#### Scenario: Missing tag
- **WHEN** "User pings the API" has no passing test tagged `@<id>/user-pings-the-api`
- **THEN** the check prints a `MISSING` line for it and exits 1

### Requirement: Opening PRs
`open-prs.sh <id>` SHALL require an App-created card. It SHALL exit 4 unless local verify passed or `--anyway` is given. For each touched repo on `feat/<id>` with changes against the default branch, it SHALL push and open a PR titled `feat(<id>): <repo>` referencing the card, or update the open one. It SHALL skip repos not on the branch or without changes.

#### Scenario: Verify not run
- **WHEN** `.factory/verify/<id>.json` is missing and `--anyway` is not given
- **THEN** open-prs prints a warning and exits 4

### Requirement: Sync merges, never rebases
`sync-main.sh <id>` SHALL merge the default branch into `feat/<id>` in specs and each touched repo. It SHALL skip repos that already contain it. On a conflict it SHALL leave the merge in progress and list the conflicted files.

#### Scenario: Conflict
- **WHEN** merging origin/main into svc-orders conflicts
- **THEN** sync prints "CONFLICT in svc-orders:" and the files, and exits 1 without aborting the merge

### Requirement: Factory tripwire
pickup, open-prs, sync-main and the other mutating scripts SHALL refuse to run when `scripts`, `.claude`, `.codex`, `.agents`, `.github`, `admin`, `bootstrap.sh`, `Makefile` or `compose.yaml` differ from origin/main. When offline, they SHALL warn and carry on.

#### Scenario: Edited script
- **WHEN** `scripts/verify.sh` has a local edit
- **THEN** `pickup.sh` stops with "factory files differ from origin/main"
