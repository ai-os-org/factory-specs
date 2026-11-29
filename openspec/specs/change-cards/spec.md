# change-cards Specification

## Purpose
How a merged spec becomes work: the factory App creates one card (issue) per open change on the org Project, keeps its Status in step with assignment, and is the only actor whose cards and labels the scripts trust.

## Requirements

### Requirement: One card per open change
On every push to specs main that touches `openspec/changes/**` or `briefs/**`, `spec-merged` SHALL make sure each open change has exactly one App-created issue labelled `feature` and `change:<id>`. Changes SHALL be handled in PRD, then `x-order`, order. Existing cards SHALL NOT be duplicated.

#### Scenario: Re-run after merge
- **WHEN** spec-merged runs twice for the same open changes
- **THEN** the second run creates no new issues

### Requirement: Card content
A new card SHALL be titled `Feature: <id> (<prd> #<order>)`. Its body SHALL carry the PRD, order, dependencies, goal, repos, branch `feat/<id>`, the next step `/factory:feature-start`, and up to 50,000 bytes of the proposal.

#### Scenario: Card body
- **WHEN** a card is created for `discounts-1-pricing-api`
- **THEN** its body names branch `feat/discounts-1-pricing-api`

### Requirement: Cards start in Todo
A card that is not on the Project yet SHALL be added with Status `Todo`.

#### Scenario: Card off the Project
- **WHEN** an existing card has no Project item
- **THEN** spec-merged sets its Status to Todo

### Requirement: Assignment moves the card
`card-sync` SHALL move an App-created card from Todo to In Progress when it is assigned, and from In Progress to Todo when its last assignee is removed. It SHALL ignore issues without a `change:` label or not created by `ai-os-factory[bot]`.

#### Scenario: Unassigned while others remain
- **WHEN** one of two assignees is removed from an In Progress card
- **THEN** the Status stays In Progress

### Requirement: Status options
The Project's Status field SHALL have exactly Todo, In Progress, QA, QA Failed, Ready to Merge, Done.

#### Scenario: Unknown status
- **WHEN** `set-status.sh <url> Blocked` runs
- **THEN** it prints "unknown status Blocked" and exits 1

### Requirement: Only the App moves cards
`set-status.sh` SHALL be run only by workflows with an App token. Agent settings SHALL deny `gh project` and `gh issue edit/close/comment`.

#### Scenario: Agent tries to move a card
- **WHEN** an agent in `~/ai-os` runs `gh project item-edit …`
- **THEN** Claude Code's deny list (or Codex's forbidden rule) blocks the command

### Requirement: Trusted cards and labels
Scripts SHALL treat an issue as a change's card only if the App created it with `change:<id>`. They SHALL treat `verified-on-main` as set only if its latest labeled/unlabeled event is a `labeled` by the App bot.

#### Scenario: Hand-added label
- **WHEN** a person adds `verified-on-main` to a card
- **THEN** `verified` in lib.sh returns false
