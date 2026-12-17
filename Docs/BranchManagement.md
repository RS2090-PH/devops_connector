# Branch Management

## Branch Roles and Flow

`main` is the production release branch; `develop` is the integration branch. Treat both as read-only for active development. Normal changes start from the latest `develop` and reach it through reviewed pull requests. Never commit directly to `main`, self-promote to production, force-push either long-lived branch, or delete either branch.

| Branch | Start | PR Target | Purpose |
| --- | --- | --- | --- |
| `feature/name` | `develop` | `develop` | New capability, workflow, or behavior |
| `bugfix/name` | `develop` | `develop` | Non-production defect fix |
| `docs/name` | `develop` | `develop` | Documentation only |
| `chore/name` | `develop` | `develop` | Maintenance, refactoring, tooling, tests, administration |
| `release/version` | `develop` | `main` | Stabilization and production promotion |
| `hotfix/name` | `main` | `main` | Urgent production correction |

Use lowercase, hyphen-separated suffixes and one coherent change per branch. Promote only `release/*` or `hotfix/*` to `main`, through a pull request with explicit human approval. Establish semantic release tags when versioning is introduced; task identifiers are not release versions.

After a release or hotfix, synchronize its changes back to `develop` through reviewed PRs from `release/*`, `hotfix/*`, or `main`. Do not lose production fixes when normal development resumes.

## Planning and Development on a Working Branch

For a selected roadmap milestone, create the appropriate working branch from its prescribed base when milestone-specific planning begins, or resume the existing branch. Commit planning artifacts, approved implementation, verification, and roadmap completion records to that same branch. Do not create separate planning and development branches or merge planning independently merely to switch modes. Returning to Planning for scope clarification retains the same branch. Read-only preliminary investigation and project-wide roadmap planning may precede branch creation. Existing approval, review, and integration requirements remain unchanged.

## Change Protocol

Before tracked changes, choose the appropriate branch and read this policy. Inspect the working tree and preserve existing work. Refresh remote references before selecting the starting point when remote access is available; do not claim a local reference is current without checking.

Work that only uses existing workflows does not require Git changes merely to record transient execution. Keep local settings, emulator state, build output, and other temporary execution artifacts out of commits.

Make focused commits with meaningful messages. Run applicable validation, open the PR against the correct target, resolve review conversations, and satisfy required reviews and checks. Do not bypass protections. A behavior-changing PR states the problem and resulting behavior, affected areas, validation, compatibility or migration concerns, relevant security or data implications, and whether reusable knowledge or documentation changed. Keep it small enough to review and omit unrelated execution artifacts.

## Final Pull Request Review

Open or reopen a pull request targeting `develop` only when all approved work is complete, applicable verification is finished, and all required roadmap completion, archival and changelog updates are committed on the working branch. Do not open intermediate or draft pull requests for unfinished work or merge partial milestones. Every final pull request targeting `develop` requires explicit Developer code review and approval before merging. Present the completed changes, verification evidence, and known limitations for review. Address feedback on the same working branch and obtain renewed approval after substantive changes. Do not self-approve, infer approval from implementation authorization or passing checks, or merge before the user approves. All applicable server-side policies and checks must also pass.

## Enforcement

Use Azure DevOps Git for branch management. Configure Azure DevOps branch policies and permissions to require PRs for `main` and `develop`, prevent force pushes and deletion, and require the branch-policy status check when that check is installed. Enforce required reviews and applicable build validation on the server; written policy alone does not configure these protections.

Related: [Coding Standards](CodingStandards.md).
