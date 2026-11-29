# Design

## Context

See proposal.md. These repos are public, and their rulesets already require checks by name and app id (`validate` from Actions, 15368). The check needs only public PR state (open / merged / closed) from repos in the same org.

## Goals / Non-Goals

**Goals:** a required check that encodes merge order, with no secrets and no App token.

**Non-Goals:**
- automatic re-checks when a prerequisite merges (decided: manual re-run);
- ordering for product `feat/*` PRs (`merge-feature.sh` and QA already handle that);
- dependency cycles beyond what GitHub shows.

## Decisions

- **One identical workflow per repo, not a reusable workflow in `.github`.** `.github/workflows/merge-order.yml`, workflow `merge-order`, job `merge-order`, so the check context is `merge-order`. A reusable workflow would itself be a cross-repo dependency, since each caller would break until `.github` merged it. It would also give the check a nested name (`caller / called`). The cost is four copies; a comment at the top says to change them together.
- **Triggers: `pull_request` with types opened, reopened, edited, synchronize.** `pull_request` (not `pull_request_target`) runs the workflow file from the PR's base, with a read-only token. The body comes from the event payload.
- **The body reaches the shell only through an environment variable** (`BODY: ${{ github.event.pull_request.body }}`), never through `${{ }}` inside the script, so the text can't be injected as code. Lines are matched with `grep -E '^Merge after:'`, each match is checked against `^Merge after: ai-os-org/[A-Za-z0-9._-]+#[0-9]+[[:space:]]*$`, and only the captured repo and number are used.
- **PR state comes from `gh api repos/ai-os-org/<repo>/pulls/<n>`** with the job's `GITHUB_TOKEN` (`permissions: { contents: read, pull-requests: read }`). Public repos are readable with any token. A 404 counts as "doesn't exist" and fails.
- **Messages:** one line per prerequisite (`ok`, `waiting`, `closed`, `malformed`), plus an `::error::` annotation for each failure so it shows on the PR. Exit 1 if any failed.
- **Rollout order:**
  1. merge the workflow in all four repos;
  2. require the check in the rulesets.

  A required check that never reports would block every PR, so step 1 comes first. The org-setup ruleset edit must also follow `org-setup-factory-specs`, which adds the factory-specs ruleset in the same file.

## Risks / Trade-offs

- [Risk] If the repos go private, `GITHUB_TOKEN` can't read PRs in other repos. → Mitigation: the check fails closed (a 404 counts as failure), so the gate never silently opens; switching to an App token would be a follow-up.
- [Risk] Forgetting to re-run after the prerequisite merges leaves the PR blocked. → The failure message says exactly what to do. That's acceptable at this team size (decided).
- [Risk] The four copies drift. → A header comment, and a tasks step that diffs them.

## Migration Plan

1. Open workflow PRs in workspace, specs, .github and factory-specs; merge them in any order (with no ruleset yet, the check is only advisory).
2. After `org-setup-factory-specs` merges, open the org-setup PR that adds `merge-order` to the four rulesets.
3. The org owner runs `./admin/org-setup.sh app …` to apply the rulesets.

Rollback: remove `merge-order` from the rulesets, then delete the workflows.
