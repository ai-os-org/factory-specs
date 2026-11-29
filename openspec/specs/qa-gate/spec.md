# qa-gate Specification

## Purpose
How a change is tested on GitHub before and after merging: `qa-e2e` in workspace, started only from main, tests exactly the planned commits in an untrusted job, and a trusted job reports the result as the `factory/qa` status, card moves and the `verified-on-main` label.

## Requirements

### Requirement: Green PRs first
`feature-status.sh <id> [revert]` SHALL judge every open PR from `feat/<id>` (or `revert/<id>`) in the org's own repos on its required checks, excluding `factory/qa`. It SHALL exit 0 when all pass, 1 when any fails or no PRs are open, and 2 when any is pending (no checks reported counts as pending).

#### Scenario: Checks not reported yet
- **WHEN** a PR has no required checks reported
- **THEN** it prints `PENDING  <repo>#<n>` and exits 2

### Requirement: Requesting QA
`request-qa.sh <id> [--main] [--revert]` SHALL require an App-created card and, in PR mode, green PRs. It SHALL dispatch `qa-e2e.yml` on workspace main and record the new run id in `.factory/qa-run`. It finds that run by its title (`QA specs#N`, `Main e2e specs#N`, with ` revert` when reverting).

#### Scenario: PR mode with a red PR
- **WHEN** feature-status exits 1
- **THEN** request-qa stops with "PRs are not all green — QA not requested"

### Requirement: Bounded waiting
`qa-result.sh` SHALL wait at most `QA_WAIT_SECONDS` (default 480) per call and exit 3 while the run is still going. On completion it SHALL exit 0 for success or 1 otherwise, naming the failed jobs and steps.

#### Scenario: Long run
- **WHEN** the run is still in progress after 480 seconds
- **THEN** qa-result prints "STILL RUNNING: <link> — run this again" and exits 3

### Requirement: Trusted plan
The `plan` job SHALL run only on refs/heads/main in the `factory` environment. It SHALL refuse:
- an issue that is not an open App-created card;
- a change that is not open on specs main;
- in PR mode (not revert), a change with an unverified dependency;
- PRs whose required checks are not green;
- in main mode, a change with open PRs or none merged.

It SHALL pin each repo to an exact commit: the PR head, or else the default branch's HEAD.

#### Scenario: Main mode with an open PR
- **WHEN** svc-orders still has an open `feat/<id>` PR in main mode
- **THEN** plan fails with "svc-orders still has an open feat/<id> PR"

### Requirement: Untrusted test job
The `test` job SHALL have no environment, no secrets and no App token. It SHALL run `compose.yaml`, `scripts` and `.github` from workspace main, and SHALL fail if the unpacked code changes them. From workspace it SHALL take only `env/` and `seed/`. It SHALL check the compose allow-list, run the full e2e suite, and, except for reverts, the scenario check.

#### Scenario: PR edits compose.yaml
- **WHEN** a workspace PR under test changes compose.yaml
- **THEN** QA runs main's compose.yaml, since the unpack step takes only env/ and seed/ from the PR

### Requirement: Compose allow-list
`compose_ok` SHALL reject a service key outside the allow-list (no ports, privileged, cap_add, network_mode…). It SHALL also reject bind mounts, volume drivers or external volumes, build keys other than context/dockerfile/target/args, and top-level secrets or configs.

#### Scenario: Port mapping
- **WHEN** a service adds `ports:`
- **THEN** compose_ok returns false and QA fails "Compose allow-list"

### Requirement: Trusted report
The `report` job SHALL never run feature code. Depending on the mode:
- **PR mode:** set `factory/qa` (success or failure) on each tested PR head, and for non-revert runs move the card to Ready to Merge or QA Failed.
- **Main mode:** first remove `verified-on-main`, then add it back on success, or set QA Failed on failure.
- **Main revert:** remove the label and set QA Failed.

It SHALL comment the result with the tested commits.

#### Scenario: Main e2e passes
- **WHEN** a main-mode run succeeds
- **THEN** the App removes and re-adds `verified-on-main`, so its own `labeled` event is the latest

### Requirement: One run per target
Runs SHALL be grouped by mode, revert and issue with cancel-in-progress, and a cancelled run SHALL post nothing.

#### Scenario: QA started twice
- **WHEN** QA is requested twice in a row for one card
- **THEN** the first run is cancelled and only the second reports
