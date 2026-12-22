---
name: seb-pr-integration-check
description: Verify an existing Shopping Experience PR on shared integration. Link Linear, check availability on GitHub, test the PR, post evidence and restore the latest master. Use after PR creation when asked for this integration verification workflow.
---

# Verify a Shopping Experience PR on integration

Link the ticket, document rollback, test the PR and publish evidence. Restore the latest `master` after success or failure unless another deployment has taken over. Never merge the PR or deploy to production.

Explicit invocation authorizes updating the PR branch from `master`, integration promotions and cleanup, Linear ticket creation when needed, and PR metadata and evidence updates. For implicit selection, confirm the request covers those actions before external writes. Editing this skill does not authorize running it.

## Establish the target and baseline

1. Resolve the supplied PR or the current branch's PR. Read repository instructions, the diff, linked issue, and deployment workflow. Check GitHub authentication. Load the `pr` skill for description/title updates and the current [deployment skill](https://github.com/fyndiq/.github/blob/master/plugins/qlty/skills/deploy/SKILL.md) and [runbook](https://github.com/fyndiq/.github/blob/master/ci-cd/DEPLOYING.md) for promotion mechanics.
2. Choose platforms from the request, issue and affected configuration. Map Promote input `fyndiq` to GitHub environment `fyndiq-integration` and `cdon-qlty` to `cdon-integration`. Use `all` only when both are in scope and free. Ask if the target is unclear.
3. If the PR branch lacks commits from `master`, merge the latest `master` into the PR branch and push it without force. Stop on conflicts. Pin the resulting full head SHA and wait for its build, tests and required checks to pass. If the head changes, repeat these checks and identify the new SHA before testing.
4. Keep a local record of the repo, PR, target SHA, platforms, deployment IDs and SHAs, baseline health, validation checks, evidence link and workflow run IDs. Update it after external actions so an interrupted run can resume safely. Store only non-sensitive metadata.

## Ticket and rollback instructions

Reuse a relevant Linear issue from the PR, branch or conversation. Otherwise search for an existing matching issue before creating one in the owning Shopping Experience team, inferred from repository ownership and existing service tickets. Ask only if ownership is ambiguous. Describe the concrete problem, proposed behavior and completion criteria; link the PR. Keep the issue open while merge or production rollout remains outstanding.

Use the `pr` skill to link the issue in the description and include its identifier in the title if absent. Preserve the existing title wording, manual edits and draft status. Do not commit unrelated local changes as a side effect of a metadata-only update.

Add a **Rollback** section before deployment, containing:

- The integration cleanup command below for each selected platform. Use the latest `master` even if it advances during the test.
- How to watch the rollback and verify deployed SHA, readiness, service behavior and any relevant load-balancer health.
- Any material limit: redeploying a SHA does not undo migrations, data writes, external IAM or other infrastructure changes. Identify incompatible or irreversible changes before testing; request a safe test/rollback plan if necessary.
- After merge, restoring code durably requires a reviewed revert PR plus redeployment; promotion alone does not revert Git history. Do not create a revert or merge anything during this workflow.

For future production rollback guidance, say to capture production's own pre-deployment SHA and use the approved production workflow. Never present an integration baseline as the production rollback target or execute production promotion here.

## Check availability on GitHub

Follow the [SEB agreement](https://cdon-group.slack.com/archives/C0C6E6H9508/p1797941068193389). Skip routine Slack announcements and completion replies. If a test could disrupt others, such as taking down a shared service, coordinate a warning in #team-se-be (`C0C6E6H9508`) before proceeding. Get permission before posting unless already authorized.

Immediately before promotion, check each selected environment separately. Set `repo` to the owner/repository and `environment` to the GitHub environment name.

```sh
gh run list -R "$repo" --workflow promote.yml --limit 5
gh api "repos/$repo/deployments?environment=$environment&per_page=1" --jq '.[0] | {id,sha}'
```

Check for queued or active integration promotions covering this platform, including `all`, beyond the five recent runs if needed. Verify the running SHA from deployment statuses and available workload metadata. A pending or failed record may not reflect the live version. Resolve discrepancies before proceeding. Record baseline health and report pre-existing failures.

With `sha` set to the confirmed deployed SHA, run

```sh
gh api "repos/$repo/compare/$sha...master" --jq .status
gh api "repos/$repo/commits/$sha/pulls" --jq '.[].html_url'
```

Proceed only if no conflicting promotion is pending or running and either condition holds.

- The comparison returns `identical` or `ahead`. The deployed commit is current or older `master`.
- The deployment belongs to a PR and that PR already has an integration evidence comment for this exact SHA and platform. Check with `gh pr view "$pr" -R "$repo" --comments`.

Otherwise wait and recheck, or ask the user to coordinate with the PR author. Treat unknown availability as busy.

## Deploy and validate

Use the repository's existing Promote workflow with a pinned SHA. For repositories on the shared workflow:

```sh
gh workflow run promote.yml -R "$repo" --ref master \
  -f environment=integration -f ref="$target_sha" -f platform="$platform"
```

Capture the dispatched run URL directly, or uniquely match the run to this dispatch; do not blindly take the newest run. Read its resolved target/environment, watch it to completion, and verify the actual deployed SHA. A green build can still require an image rebuild during promotion. If a run fails, inspect the cause and any partial rollout before deciding cleanup; do not blindly redispatch.

Choose checks from the change and issue, rather than a universal endpoint checklist:

- Confirm workload rollout/readiness and intended configuration using narrowly selected non-secret fields.
- Test the changed behavior and at least one relevant existing route or behavior. For a bug fix, reproduce the formerly failing condition safely where practical. Do not claim a code-specific fix is verified from pod readiness alone.
- For GCLB routing or health changes, inspect real backend health and externally routed requests. Account for probe intervals and thresholds with a bounded wait; report convergence and persistent failures separately.
- For workers, jobs or non-HTTP services, use relevant processing/output evidence instead of inventing a health endpoint. Use existing safe fixtures; ask before tests that write shared data or trigger external side effects outside the agreed scope.
- Keep healthy workloads separate from healthy dependencies and end-to-end availability. A static nginx health endpoint proves nginx responsiveness, not GCS availability.

Capture timestamps, commands, actual sanitized output, expected versus observed results, and CI/deployment URLs. Do not publish raw logs, secrets, private request data or environment dumps. A failed or inconclusive check is evidence too; do not describe it as a pass. Limit retries to expected convergence, with a stated deadline based on the configured checks.

## Publish evidence before cleanup

Post a **new PR comment** for this validation run. Check for an existing comment with the same tested SHA and promotion URL before posting; on resumption, update that comment instead of duplicating it. Include:

- Tested full SHA, platform/environment, timestamps and promotion/CI links.
- Compact actual output from the checks, including backend health and route statuses when relevant.
- A clear pass/fail/inconclusive verdict and limitations, including pre-existing failures.

Link the comment from the PR description using the `pr` skill. Keep detailed diagnostics in the comment and preserve any requested incident context. If posting fails, report it and proceed with cleanup.

## Restore the latest master even when validation fails

Clean up every platform this run changed, including partial rollouts. On cancellation, stop testing and follow explicit cleanup instructions. Before each restoration, recheck deployment history, running SHA and active promotions. If another deployment has started or taken over, even at the same SHA, skip that platform and report the handoff. If ownership is unclear, stop and report the conflict. Restore platforms individually so a handoff on one does not block cleanup on the other.

```sh
gh workflow run promote.yml -R "$repo" --ref master \
  -f environment=integration -f ref=master -f platform="$platform"
```

Verify the run succeeded, the deployed SHA matches the master commit resolved by that run, and readiness and behavior are healthy. If restoration fails, inspect the cause and report the current state and recommended recovery. Do not retry blindly or change permissions to mask a failure.

Update the same evidence comment with restoration links, verified SHAs and health, or the reason cleanup was skipped or failed. Retry missing evidence after cleanup if needed, checking for duplicates first. Do not send a routine Slack reply.

Report the PR, ticket, evidence and promotion/restoration links to the user, with remaining actions. Do not mark the PR approved, promote it out of draft, resolve review threads, merge it or deploy production as part of this skill.
