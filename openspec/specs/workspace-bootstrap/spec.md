# workspace-bootstrap Specification

## Purpose
How a developer machine gets and keeps the factory: `bootstrap.sh` sets up `~/ai-os` (clones, pinned OpenSpec, store registration, skills, repo index) and `scripts/update.sh` brings it up to date with GitHub without ever discarding local work.

## Requirements

### Requirement: Tool check
`bootstrap.sh` SHALL stop with an install message when git, gh, yq, jq, node, docker or gitleaks is missing, and SHALL refuse a yq that is not mikefarah yq v4. It SHALL also refuse a gitleaks that has no `gitleaks git` command (gitleaks older than 8.19), naming the release binary or brew as the install path rather than Ubuntu's apt package.

#### Scenario: Python yq installed
- **WHEN** `yq --version` does not mention mikefarah
- **THEN** bootstrap exits 1 with "Install mikefarah/yq v4"

#### Scenario: gitleaks too old
- **WHEN** the installed gitleaks has no `git` command (for example Ubuntu's apt 8.16)
- **THEN** bootstrap exits 1 with a message saying gitleaks 8.19 or later is required, from the release binary or brew, not apt

#### Scenario: gitleaks current
- **WHEN** `gitleaks git --help` succeeds
- **THEN** the tool check passes, whatever version string the build reports

### Requirement: Clone layout
`bootstrap.sh` SHALL clone `specs` first into `repos/specs`, then every catalog repo except `workspace` and `specs` into `repos/<name>`. A repo that is already cloned SHALL only be fetched.

#### Scenario: Re-run on a set-up machine
- **WHEN** bootstrap runs and every `repos/<name>/.git` exists
- **THEN** it fetches each repo, clones nothing, and prints `ok   <repo>` per repo

### Requirement: Pinned OpenSpec
The OpenSpec version SHALL be pinned on a line starting with `OPENSPEC=` in `bootstrap.sh`. Bootstrap SHALL install that version when the installed one differs, and `update.sh` SHALL warn when it differs.

#### Scenario: Version drift
- **WHEN** `openspec --version` differs from the pin
- **THEN** `update.sh` prints "note  OpenSpec is not <pin> — run ./bootstrap.sh"

### Requirement: Store registration
`bootstrap.sh` SHALL register `repos/specs` as the OpenSpec store named by its own metadata (`repos/specs/.openspec-store/store.yaml`, id `ai-os`). When that id is registered at another path, bootstrap SHALL move the registration to `repos/specs`. It SHALL NOT set a global `defaultStore`, and SHALL remove one that names this store. The workspace and every service repo SHALL carry `openspec/config.yaml` with `store: ai-os`.

#### Scenario: OpenSpec from the workspace
- **WHEN** `openspec list` runs in `~/ai-os` after bootstrap
- **THEN** it reports `Using OpenSpec root: ai-os (<path>/repos/specs)`

#### Scenario: Stale registration
- **WHEN** `ai-os` is registered at a path other than `repos/specs` (after resolving symlinks)
- **THEN** bootstrap unregisters it and registers `repos/specs` under the same id

#### Scenario: Matching registration
- **WHEN** `ai-os` is already registered at `repos/specs`, directly or through a symlink
- **THEN** bootstrap leaves the registration unchanged

#### Scenario: Default store from an older bootstrap
- **WHEN** the global `defaultStore` is `ai-os`
- **THEN** bootstrap removes it, and `openspec list` in a directory without its own `openspec/` no longer resolves to the product store

#### Scenario: Someone else's default store
- **WHEN** the global `defaultStore` names a different store
- **THEN** bootstrap leaves it unchanged

### Requirement: Agent skills install
`bootstrap.sh` SHALL install the openspec-* skills for Claude Code and Codex at project scope, link each one into `.claude/skills/`, and restore the committed `openspec/config.yaml` afterwards.

#### Scenario: Init rewrites the store pointer
- **WHEN** `openspec init` changes `openspec/config.yaml`
- **THEN** bootstrap restores it with `git checkout -- openspec/config.yaml`

### Requirement: Repo index
`make index` SHALL download the org index (`REPOSITORY.md` of `INDEX_REPO`, default `.github`) to `REPOS.md`, replacing it only on success. Bootstrap SHALL fail if it can't.

#### Scenario: Index unreachable during update
- **WHEN** `make -s index` fails inside `update.sh`
- **THEN** update prints a note and still finishes

### Requirement: Update never loses work
`scripts/update.sh` SHALL only fast-forward branches. It SHALL never discard, stash, rebase or force-update local work, and SHALL print a `keep` line for each repo it leaves alone. A failure in one repo SHALL NOT stop the others.

#### Scenario: Local commits on main
- **WHEN** a repo's local main has commits that block a fast-forward
- **THEN** update prints "keep  <repo> (local changes or commits on main block a fast-forward)" and goes on to the next repo

### Requirement: Workspace first, then hand-over
`update.sh` SHALL update the workspace first. When that brings new commits, it SHALL re-exec the new `update.sh --rest`, and SHALL note when the agent setup changed (`bootstrap.sh`, `.agents`, `.claude/skills`, `.codex`).

#### Scenario: Skills changed on main
- **WHEN** the pulled commits touch `.claude/skills`
- **THEN** update prints "note  agent setup changed — run ./bootstrap.sh, then restart your agent"

### Requirement: Merged feature branches are cleaned up
On a feature branch whose PR merged as-is (clean tree, HEAD equals or is contained in the merged PR head), `update.sh` SHALL switch to the default branch, fast-forward it, and delete the feature branch.

#### Scenario: feat branch merged
- **WHEN** `repos/svc-orders` is clean on `feat/x` and the PR from `feat/x` merged with that head
- **THEN** update prints "clean svc-orders  (feat/x merged; now on main)"

### Requirement: Active feature cleared when done
`update.sh` SHALL remove `.factory/active-feature` once the change's card is closed.

#### Scenario: Card closed
- **WHEN** the card for the active feature is CLOSED
- **THEN** update removes `.factory/active-feature` and prints that the feature is done
