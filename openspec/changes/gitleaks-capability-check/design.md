# Design

## Context

See proposal.md for why. Measurements on 2026-11-29, gitleaks 8.30.1:

| Case | Exit code (default) | Exit code with `--exit-code 3` |
| --- | --- | --- |
| leak found | 1 | 3 |
| clean scan | 0 | 0 |
| unreadable repo path | 1 | 1 |
| unknown flag | 126 | 126 |
| `--log-opts` range git can't resolve (`nope..HEAD`) | 0 | 0 |
| empty range (`HEAD..HEAD`) | 0 | 0 |

gitleaks 8.16 (Ubuntu apt) has no `git` command at all, so `gitleaks git …` exits non-zero. Today checkpoint treats any non-zero exit as a found secret.

`checkpoint.sh` already counts `$base..HEAD` before scanning, but inside `[ "$(git rev-list …)" -eq 0 ]`. When git fails, the count is empty, the test errors out, `if` takes the false branch, and the script carries on to the scan, which then passes.

## Goals / Non-Goals

**Goals:** a leak, a scan error and a bad range each get their own outcome, and none of them pushes.

**Non-Goals:** pinning a gitleaks version, installing gitleaks from bootstrap, or scanning anything other than the commits to push.

## Decisions

- **Exit codes: `--exit-code 3` for leaks.** Leaks then exit 3, and any other non-zero code counts as "couldn't scan". This is better than parsing the output, which changes between versions.
- **Resolve the range before scanning.** Run `git rev-list --count "$base..HEAD"` as its own command and stop if it fails. Reuse the count for the existing "nothing new" check. That fixes the fall-through, and since gitleaks then only sees a range git has already resolved, its fail-open behavior on bad ranges no longer matters.
- **Test the capability, not the version.** Bootstrap runs `gitleaks git --help >/dev/null 2>&1`. Distro builds report "version is set by build process", so comparing versions would wrongly refuse good builds or accept bad ones. Alternative considered: parse `gitleaks version` and compare against 8.19. Rejected, because the string isn't reliable.
- **Show stderr when the scan fails.** On "couldn't scan", print the last lines of gitleaks' stderr, so the user sees why without re-running it.

## Risks / Trade-offs

- [Risk] A future gitleaks drops `--exit-code`. → Mitigation: the bootstrap check could test for it too. For now, the shellcheck plus fixture tests in tasks cover the current CLI.
- [Risk] A developer on an old gitleaks can't checkpoint after this change. → That is intended. Checkpoint already failed for them, just with the wrong message, and bootstrap now tells them before they get that far.

## Migration Plan

Merge the workspace PR. Developers whose gitleaks is older than 8.19 see bootstrap fail with the upgrade hint on their next `./bootstrap.sh`; update.sh already asks them to run it when agent setup changes. Rollback is reverting the PR.
