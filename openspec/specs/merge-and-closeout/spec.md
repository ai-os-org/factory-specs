# merge-and-closeout Specification

## Purpose
How a QA-green change lands and finishes: PRs squash-merge in catalog order behind GitHub's `factory/qa` gate, a broken main is undone with revert PRs in reverse order, and close-out archives the change in specs, which closes the card.

## Requirements

### Requirement: Ordered merge behind the gate
`merge-feature.sh <id>` SHALL merge each open `feat/<id>` PR in `repos.yaml` order with squash. It SHALL first check that `factory/qa` is SUCCESS on the PR head, and stop at the first PR that lacks it or that GitHub refuses.

#### Scenario: QA missing on a new head
- **WHEN** a commit was pushed after QA, so the head has no `factory/qa`
- **THEN** merge stops with "factory/qa is MISSING on its head — run QA first"

### Requirement: Rulesets enforce the gate
The code repos SHALL require the `ci` check from Actions and the `factory/qa` status from the factory App, so a hand merge without QA is refused by GitHub.

#### Scenario: Hand merge
- **WHEN** a person merges a svc-orders PR with no factory/qa
- **THEN** GitHub refuses it

### Requirement: Reverts
`revert-feature.sh <id>` SHALL, for every repo with a merged `feat/<id>` PR, rebuild `revert/<id>` from the default branch with one revert of that squash commit, force-push with lease, and open the PR if none is open. A conflict SHALL abort the revert and recommend fixing forward. `merge-feature.sh --revert` SHALL merge revert PRs in reverse catalog order.

#### Scenario: Revert conflicts
- **WHEN** later work on main builds on the change
- **THEN** revert-feature aborts with "CONFLICT reverting <repo>: … fix forward instead"

### Requirement: Close-out requires verification
`closeout-feature.sh <id>` SHALL refuse until the App's `verified-on-main` is on the card.

#### Scenario: Label added by hand
- **WHEN** a person added verified-on-main
- **THEN** closeout stops with "isn't verified-on-main yet"

### Requirement: Archive PR
Close-out SHALL save the last task ticks on `feat/<id>`. It SHALL build `spec/archive-<id>` from specs main with the final `tasks.md`, run `openspec archive` and strict validate, push with lease, and open a PR whose body says `Closes #<card>`, set to auto-merge with squash. It SHALL be safe to re-run.

#### Scenario: Re-run with the PR open
- **WHEN** an archive PR is already open
- **THEN** closeout reuses it and opens no second PR

### Requirement: Branch cleanup without loss
After close-out, specs and every repo on `feat/<id>` SHALL be back on an up-to-date default branch. A local `feat/<id>` SHALL be deleted only if it points at its merged PR head; otherwise it SHALL be kept and reported. `.factory/active-feature` SHALL be removed.

#### Scenario: Unmerged local commit
- **WHEN** svc-orders' `feat/<id>` has a commit after the merged head
- **THEN** closeout prints "keep  svc-orders (feat/<id> has unmerged commits)"

### Requirement: Definition of done
A change SHALL be done when every PR merged with green `factory/qa`, the main run added `verified-on-main`, and the archive PR merged, closing the card (Done).

#### Scenario: Archive merged
- **WHEN** the archive PR with `Closes #N` merges
- **THEN** card N is closed and the Project moves it to Done
