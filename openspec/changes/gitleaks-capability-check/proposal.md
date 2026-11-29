# Proposal

## Why

`checkpoint.sh` scans the commits it is about to push with `gitleaks git`, a command added in gitleaks 8.19. Older builds don't have it, such as Ubuntu's apt package (8.16.0, which reports its version as "version is set by build process"). On those, checkpoint stops with "gitleaks found a secret in the commits to push", which is wrong.

`bootstrap.sh` only checks that a `gitleaks` binary exists, and the workspace README gives the minimum as "≥ 8.18", which is too low. So any developer who installs gitleaks with apt passes bootstrap and then hits a false secret alarm on their first checkpoint.

Separately, gitleaks 8.30.1 exits 0 when `--log-opts` names a range that doesn't exist (tested 2026-11-29 with `nonexistent..HEAD`), so a bad range passes as a clean scan. Checkpoint's secret scan is a safety step: it must fail for the right reason and must never pass without scanning.

## What Changes

- `bootstrap.sh` checks that gitleaks supports `gitleaks git`, not just that the binary exists. The check tests the command, because distro builds don't report a usable version. When it fails, bootstrap stops with an install hint: the release binary or brew, not Ubuntu's apt package.
- `checkpoint.sh` tells apart a scan that found a secret from a scan that couldn't run. When gitleaks can't run, checkpoint stops (it never pushes unscanned) and says to upgrade gitleaks.
- `checkpoint.sh` resolves the scan range with git before running gitleaks, and stops if the range is invalid, so an empty or broken range can't count as a clean scan.
- The workspace README gives the real minimum (8.19) and warns that Ubuntu's apt package is too old.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `workspace-bootstrap`: in the "Tool check" requirement, gitleaks must support `gitleaks git`.
- `checkpoint-resume`: in the "Secrets never pushed" requirement, a scan that can't run or has an invalid range stops the checkpoint with its own message, and never reports a false "found a secret".

## Impact

- In `repos/workspace`: `bootstrap.sh`, `scripts/checkpoint.sh` and `README.md`. These are factory scripts covered by `guard_factory`, not hooks or agent settings.
- Machines that already have gitleaks ≥ 8.19 see no difference. Machines with an older one fail bootstrap until they upgrade.
- The design must confirm gitleaks' exit codes: 1 means leaks found by default, and `--exit-code` can change that. Checkpoint should pass an explicit `--exit-code` so that "leak" and "error" can't be confused.
