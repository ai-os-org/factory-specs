# Tasks

## 1. workspace

- [x] 1.1 `bootstrap.sh`: in the tool check, refuse a gitleaks without `gitleaks git` with an 8.19+/release binary/brew (not apt) hint, and update the `needs:` header. Verify that `shellcheck` and `bash -n` pass and that the check passes with gitleaks 8.30.1
- [x] 1.2 `scripts/checkpoint.sh`: compute `git rev-list --count "$base..HEAD"` as its own command and stop on failure before scanning. Verify with a fixture repo where `$base` doesn't resolve: checkpoint's save step stops with a range message, and nothing is pushed
- [x] 1.3 `scripts/checkpoint.sh`: run gitleaks with `--exit-code 3`, report exit 3 as "found a secret" and any other non-zero as "gitleaks couldn't scan <repo>" with stderr and an upgrade hint. Verify with fixture repos: a planted token gives the found message, an unknown-flag run gives the couldn't-scan message, and a clean repo passes
- [x] 1.4 `README.md`: set the gitleaks minimum to 8.19 and warn that Ubuntu's apt package is too old. Verify the table row reads `≥ 8.19`
- [x] 1.5 Open a PR from fresh `origin/main` in workspace and verify it is open with shellcheck clean on the changed scripts

## 2. factory-specs

- [x] 2.1 Validate the change: `openspec validate gitleaks-capability-check --strict` passes

## Workflow follow-up

- After the workspace PR merges, archive the change. Archive `bootstrap-store-registration` first, since both modify `workspace-bootstrap`.
