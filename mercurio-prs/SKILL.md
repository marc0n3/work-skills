---
name: mercurio-prs
description: Prepare or publish coordinated Azure DevOps pull requests for a change spanning multiple repositories. Use for English PR titles and architecture notes, draft PRs with real cross-references and backlog links, and resolved inline notes for reviewers.
---

# Mercurio

## Establish scope

- Identify each affected repository, the source branch, the intended target branch, and the feature changes against that target. Inspect staged, unstaged, and untracked files before committing anything. Include only changes attributable to the feature.
- Use the backlog ID, phase wording, and branch names supplied by the user. For a staged delivery, say what this phase establishes and use the exact phase numbers. Keep example IDs out of real PRs.
- Treat preparation and publication as distinct requests. Preparing text can include reading existing PRs. Commit, push, create or update PRs, and post comments only within the authorization the user has given.

## Prepare the descriptions

- Write a specific English title for each repository. Open with the behavior or contract it contributes to the feature. When requested, use “This preparatory change for #<work-item-id> is phase <n> of <total>.”
- Add an **Architecture notes** section covering responsibilities, contracts, lifecycle, and failure handling that matter in this repository. Include version or dependency changes where they affect the other PRs. Keep build and test notes out unless the user requests them.
- When the PR diff is available, add a **Changes by file** section in Virgilio’s walkthrough style. Group entries by feature and cover every changed file. For each file, give its repository-relative path and status (added, modified, renamed, or deleted), then briefly explain what changed and how it affects the feature.
- Use Azure DevOps `#ID` syntax for backlog references and `!ID` syntax for related PRs. When preparing text before PR creation, mark unknown IDs as placeholders in the draft text.

## Publish drafts and cross-link them

1. If authorized, commit outstanding in-scope changes and push the source branches that need publishing. Verify the pushed tips. Check Azure DevOps for a PR with the same repository and source and target refs before creating one. On an uncertain result, look it up before retrying.
2. Use the Azure DevOps PR write tool to create the requested PRs. Default to draft and use the confirmed target branch, such as `refs/heads/master`. When the user supplies a backlog ID to link, associate that work item during creation as well as referencing it in the description.
3. Collect the real PR IDs. Update each description with a **Related PRs** section containing the other PRs and their actual `!ID` references. Use the real IDs from the outset when they already exist. Read each PR back and check the target, draft state, backlog association, and cross-references.

## Leave reviewer notes

- When the user requests architecture notes on the diff, add them only where the local rationale helps explain a choice. Explain why the implementation is shaped that way, such as why a runtime caches failures or why a check belongs in the host. Anchor each comment to the relevant changed line on the right side of the current PR diff.
- For informational notes, mark each new thread resolved in Azure DevOps. Use `Fixed` when the thread tool requires that status to represent resolution. Verify that the thread is resolved. Leave any separately requested actionable review findings in their appropriate state.

Report the PR links, any commits or pushes performed, and any partial result. Stop once the requested drafts, references, and notes are in place.
