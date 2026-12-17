# GitHub Connector Capability Analysis

## Baseline

Observed 2026-12-17 in the connected ChatGPT GitHub integration. Connector release/version: **0.1.13-77c10e110b37** (verified from the user-provided ChatGPT GitHub app details screenshot dated 2026-12-17; developer: OpenAI). Do not confuse the GitHub REST API version 2022-11-28 (referenced in some contracts) with the connector version. This dated inventory is the reproducible capability baseline. 89 exposed tools were inspected. The inventory describes exposed contracts, not exhaustive runtime testing.

## Scope and findings

Git repository, file, branch, commit, pull request and code search capabilities are in scope. Identity and discovery are supporting capabilities. Standalone issues, reactions, Actions, artifacts and unrelated services are outside the initial Azure DevOps Git scope; PR-specific comments and review operations remain relevant. No dedicated repository creation or branch deletion tool was observed; these are potential extensions, not established parity requirements. Generic fetch supports allowlisted GET endpoints only, including repository directories, Git data and branch policy reads subject to permissions. Binary handling differs by tool; generic fetch rejects non-UTF-8 and oversized responses. Code search is default-branch only. Atomic multi-file changes use blob/tree/commit/ref operations; a single Azure DevOps push may simplify this workflow, subject to RM-002 verification. Expected-head checks, pagination, compact responses and explicit error outcomes are important.

## Functional requirements matrix

Required denotes baseline Git functionality; Supporting enables access; Conditional requires Azure-specific relevance and feasibility analysis; Excluded is outside scope. Mixed-purpose tools are restricted to Git/PR context. These groups are not final MCP tool names. Each exposed tool is assigned once; read/write classification is in the inventory.

| Capability | Scope | Observed tools | RM-002 design direction |
| --- | --- | --- | --- |
| Identity/discovery | Supporting | `get_profile`, `get_user_login`, `list_installations`, `list_installed_accounts`, `list_user_org_memberships`, `list_user_orgs` | Resolve authorized context. |
| Repositories | Required | `get_repo`, `get_repo_collaborator_permission`, `list_repositories`, `list_repositories_by_affiliation`, `list_repositories_by_installation`, `search_installed_repositories_streaming`, `search_installed_repositories_v2`, `search_repositories` | Consolidate discovery and filters. |
| File/directory reads | Required | `fetch_file`, `fetch_blob`, `fetch` | Typed reads at explicit ref; bounded directory and Git metadata. |
| Atomic writes | Required | `create_file`, `update_file`, `delete_file`, `create_blob`, `create_tree`, `create_commit`, `update_ref` | Shared atomic changeset with expected head, if supported. |
| Branches | Required | `search_branches`, `create_branch` | Filter and create from explicit source. |
| Commits | Required | `fetch_commit`, `compare_commits`, `search_commits` | Metadata, history and comparison. |
| Code search | Required | `search` | Document indexing and branch limits. |
| PR inspection | Required | `fetch_pr`, `get_pr_info`, `search_prs`, `get_users_recent_prs_in_repo`, `fetch_pr_patch`, `fetch_pr_file_patch`, `get_pr_diff`, `list_pr_changed_filenames`, `fetch_pr_comments`, `list_pull_request_reviews`, `list_pull_request_review_threads` | Consolidate detail levels, diffs and pagination. |
| PR lifecycle | Required | `create_pull_request`, `update_pull_request`, `convert_pull_request_to_draft`, `mark_pull_request_ready_for_review`, `merge_pull_request`, `enable_auto_merge` | Explicit transitions and policy-aware completion. |
| PR discussion/review | Required | `add_review_to_pr`, `dismiss_pull_request_review`, `request_pull_request_reviewers`, `remove_pull_request_reviewers`, `add_comment_to_issue`, `reply_to_review_comment`, `update_review_comment`, `resolve_review_thread`, `unresolve_review_thread`, `update_issue_comment`, `fetch_issue_comments` | Top-level and inline discussions, reviewers and decisions. |
| PR metadata/status | Conditional | `label_pr`, `add_issue_assignees`, `remove_issue_assignees`, `add_issue_labels`, `remove_issue_label`, `update_issue`, `fetch_issue`, `lock_issue_conversation`, `unlock_issue_conversation`, `get_commit_combined_status` | PR-only equivalents; no standalone issue or CI management. |
| Issues | Excluded | `create_issue`, `list_recent_issues`, `search_issues` | Outside scope. |
| Reactions | Excluded | `add_reaction_to_issue_comment`, `add_reaction_to_pr`, `add_reaction_to_pr_review_comment`, `get_issue_comment_reactions`, `get_pr_reactions`, `get_pr_review_comment_reactions`, `remove_reaction_from_issue_comment`, `remove_reaction_from_pr`, `remove_reaction_from_pr_review_comment` | Outside scope. |
| Actions/artifacts | Excluded | `download_workflow_artifact`, `fetch_commit_workflow_runs`, `fetch_workflow_job_logs`, `fetch_workflow_job_steps`, `fetch_workflow_run_artifacts`, `fetch_workflow_run_jobs`, `rerun_failed_workflow_run_jobs`, `rerun_workflow_job` | Outside scope. |
| Attachments | Conditional | `download_user_content` | Evaluate only for PR discussions. |

## Consolidation requirements

Prefer typed bounded operations over a generic HTTP proxy. Consolidate overlapping discovery and detail tools; use a shared atomic commit path for file writes if supported. Separate reads and writes, enforce resource authorization, preserve expected-head checks, distinguish definitive rejection from unknown outcomes, and return compact paginated results with explicit truncation. Repository creation and branch deletion are extensions rather than observed dedicated parity tools. Azure API support, permissions, indexing, binary limits, review semantics and policy enforcement remain RM-002 questions. No final tool design is approved by this matrix.

## Observed tool contracts

The following inventory preserves the exposed tool names and parameter/response declarations (including documentation comments). Category grouping is analytical; mixed-purpose tools may span categories. Read/write classification is based on the operation contract, not a live mutation test.

### issues

#### `add_comment_to_issue` — Write

Create a top-level PR Conversation comment (Issue comment).

```ts
add_comment_to_issue(args: // add_comment_to_issue_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Comment
//
// Top-level comment body to add to the issue thread.
comment: string,
}): Promise<// add_comment_to_issue_output
{
// GithubCommentResponse
result: {
// Id
//
// Identifier of the created GitHub comment.
id: integer,
},
}>;
```

#### `add_issue_assignees` — Write

Add assignees to an issue or pull request. Returns a normalized issue snapshot after the mutation. Docs: https://docs.github.com/en/rest/issues/assignees?apiVersion=2022-11-28#add-assignees-to-an-issue

```ts
add_issue_assignees(args: // add_issue_assignees_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Issue Number
//
// Issue number in the repository.
issue_number: integer,
// Assignees
//
// GitHub usernames to add as assignees. GitHub's endpoint supports up to 10 assignees and adds to the existing set.
assignees: string[],
}): Promise<// add_issue_assignees_output
{
// WriteIssueResponse
result: {
// Issue
//
// GitHub issue payload after the write operation.
issue: { [key: string]: any },
// Url
//
// Canonical URL for the GitHub issue.
url?: string | null, // default: null
// Title
//
// Title of the GitHub issue.
title?: string | null, // default: null
},
}>;
```

#### `add_issue_labels` — Write

Add labels to an issue or pull request. On GitHub.com, use `fetch` to list the repository's existing labels. Returns a normalized issue snapshot after the mutation. Docs: https://docs.github.com/en/rest/issues/labels?apiVersion=2022-11-28#add-labels-to-an-issue

```ts
add_issue_labels(args: // add_issue_labels_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Issue Number
//
// Issue number in the repository.
issue_number: integer,
// Labels
//
// Labels to add to the issue or pull request. This is additive, unlike `update_issue(labels=...)` which replaces the full set.
labels: string[],
}): Promise<// add_issue_labels_output
{
// WriteIssueResponse
result: {
// Issue
//
// GitHub issue payload after the write operation.
issue: { [key: string]: any },
// Url
//
// Canonical URL for the GitHub issue.
url?: string | null, // default: null
// Title
//
// Title of the GitHub issue.
title?: string | null, // default: null
},
}>;
```

#### `add_reaction_to_issue_comment` — Write

Add a reaction to an issue comment.

```ts
add_reaction_to_issue_comment(args: // add_reaction_to_issue_comment_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Comment Id
//
// Numeric issue or review comment ID.
comment_id: integer,
// Reaction
//
// Reaction identifier such as `+1` or `eyes`.
reaction: string,
}): Promise<// add_reaction_to_issue_comment_output
{
// GithubReaction
//
// Reaction on an issue or pull request.
result: {
// Id
id: integer,
// Node Id
node_id: string,
// GithubUser
user: {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
},
// Content
content: string,
// Created At
created_at: string,
},
}>;
```

#### `create_issue` — Write

Create a GitHub issue. Returns a normalized issue snapshot, not GitHub's raw REST payload. Docs: https://docs.github.com/en/rest/issues/issues?apiVersion=2022-11-28#create-an-issue

```ts
create_issue(args: // create_issue_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Title
//
// Issue title.
title: string,
// Body
//
// Optional Markdown body for the issue.
body?: string | null, // default: null
// Assignees
//
// Optional GitHub usernames to assign when creating the issue.
assignees?: string[] | null, // default: null
// Labels
//
// Optional labels to apply when creating the issue.
labels?: string[] | null, // default: null
// Milestone
//
// Optional milestone number to associate with the issue.
milestone?: integer | null, // default: null
}): Promise<// create_issue_output
{
// WriteIssueResponse
result: {
// Issue
//
// GitHub issue payload after the write operation.
issue: { [key: string]: any },
// Url
//
// Canonical URL for the GitHub issue.
url?: string | null, // default: null
// Title
//
// Title of the GitHub issue.
title?: string | null, // default: null
},
}>;
```

#### `fetch_issue` — Read

Fetch a GitHub issue. You must populate exactly one of `repository_full_name`, `repository_id`, or `repository_url` to select the issue's repository.

```ts
fetch_issue(args: // fetch_issue_input
{
// Issue Number
//
// Issue number in the repository.
issue_number: integer,
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name?: string | null, // default: null
// Repository Id
//
// Numeric GitHub repository ID, such as `1296269`. Use this only when the stable repository `id` from a GitHub repository object is available: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_id?: integer | null, // default: null
// Repository Url
//
// GitHub repository URL, or a nested repository URL such as a pull request, issue, branch, or file URL. Examples: `https://github.com/octocat/Hello-World/pull/123`, `https://api.github.com/repos/octocat/Hello-World`, `https://github.example.com/api/v3/repos/octo/repo`. Supports GitHub Enterprise Server custom hostnames and GHE.com API hosts. Docs: https://docs.github.com/en/rest/repos/repos#get-a-repository and https://docs.github.com/en/enterprise-server@latest/rest/using-the-rest-api/getting-started-with-the-rest-api and https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency#api-access
repository_url?: string | null, // default: null
}): Promise<// fetch_issue_output
{
// FetchIssueResponse
result: {
// Issue
//
// Fetched GitHub issue payload.
issue: { [key: string]: any },
// Url
//
// Canonical URL for the GitHub issue.
url?: string | null, // default: null
// Title
//
// Title of the GitHub issue.
title?: string | null, // default: null
// Display Url
//
// Browser URL for this GitHub issue; empty when unavailable.
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Display title for this GitHub issue.
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `fetch_issue_comments` — Read

Fetch comments for a GitHub issue across all pages.

```ts
fetch_issue_comments(args: // fetch_issue_comments_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Issue Number
//
// Issue number in the repository.
issue_number: integer,
}): Promise<// fetch_issue_comments_output
{
// FetchPrCommentsResponse
result: {
// Comments
//
// Comments associated with the pull request.
comments: Array<
{
// Native GitHub browser URL for this individual issue comment, pull-request comment, or review; empty when unavailable.
url?: string,
[key: string]: any,
}
>,
// Url
//
// Canonical URL for the pull request.
url?: string | null, // default: null
// Title
//
// Title of the pull request.
title?: string | null, // default: null
},
}>;
```

#### `get_issue_comment_reactions` — Read

Fetch reactions for an issue comment.

```ts
get_issue_comment_reactions(args: // get_issue_comment_reactions_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Comment Id
//
// Numeric issue or review comment ID.
comment_id: integer,
// Per Page
//
// Maximum number of results to return.
per_page?: integer | null, // default: null
// Page
//
// 1-based page number for pagination.
page?: integer | null, // default: null
}): Promise<// get_issue_comment_reactions_output
{
// GithubReactionsResponse
result: {
// Reactions
//
// Reactions returned for the requested GitHub entity.
reactions: Array<
// GithubReaction
//
// Reaction on an issue or pull request.
{
// Id
id: integer,
// Node Id
node_id: string,
// GithubUser
user: {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
},
// Content
content: string,
// Created At
created_at: string,
}
>,
},
}>;
```

#### `list_recent_issues` — Read

Return the most recent GitHub issues the user can access. `top_k` is the final result limit. The connector transparently paginates GitHub's issues API until that limit is reached or no more pages exist.

```ts
list_recent_issues(args: // list_recent_issues_input
{
// Top K
top_k?: integer, // default: 20
}): Promise<// list_recent_issues_output
{
// ListIssuesResponse
result: {
// Issues
//
// Issues returned by the GitHub listing operation.
issues: Array<
{
// Native GitHub browser URL for this issue or pull request; empty when unavailable.
display_url?: string,
// Title or number to display when citing this issue or pull request.
display_title?: string,
[key: string]: any,
}
>,
},
}>;
```

#### `lock_issue_conversation` — Write

Lock an issue or pull request conversation. Allowed `lock_reason` values are `off-topic`, `too heated`, `resolved`, and `spam`. Docs: https://docs.github.com/en/rest/issues/issues?apiVersion=2022-11-28#lock-an-issue

```ts
lock_issue_conversation(args: // lock_issue_conversation_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Issue Number
//
// Issue number in the repository.
issue_number: integer,
// Lock Reason
//
// Optional reason for locking the conversation.
lock_reason?: ("off-topic" | "too heated" | "resolved" | "spam") | null, // default: null
}): Promise<// lock_issue_conversation_output
{
// GithubSuccessResponse
result: {
// Success
//
// Whether the GitHub action completed successfully.
success: boolean,
},
}>;
```

#### `remove_issue_assignees` — Write

Remove assignees from an issue or pull request. Returns a normalized issue snapshot after the mutation. Docs: https://docs.github.com/en/rest/issues/assignees?apiVersion=2022-11-28#remove-assignees-from-an-issue

```ts
remove_issue_assignees(args: // remove_issue_assignees_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Issue Number
//
// Issue number in the repository.
issue_number: integer,
// Assignees
//
// GitHub usernames to remove from assignees.
assignees: string[],
}): Promise<// remove_issue_assignees_output
{
// WriteIssueResponse
result: {
// Issue
//
// GitHub issue payload after the write operation.
issue: { [key: string]: any },
// Url
//
// Canonical URL for the GitHub issue.
url?: string | null, // default: null
// Title
//
// Title of the GitHub issue.
title?: string | null, // default: null
},
}>;
```

#### `remove_issue_label` — Write

Remove one label from an issue or pull request. Returns a normalized issue snapshot after the mutation. Docs: https://docs.github.com/en/rest/issues/labels?apiVersion=2022-11-28#remove-a-label-from-an-issue

```ts
remove_issue_label(args: // remove_issue_label_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Issue Number
//
// Issue number in the repository.
issue_number: integer,
// Label
//
// Single label to remove from the issue or pull request.
label: string,
}): Promise<// remove_issue_label_output
{
// WriteIssueResponse
result: {
// Issue
//
// GitHub issue payload after the write operation.
issue: { [key: string]: any },
// Url
//
// Canonical URL for the GitHub issue.
url?: string | null, // default: null
// Title
//
// Title of the GitHub issue.
title?: string | null, // default: null
},
}>;
```

#### `remove_reaction_from_issue_comment` — Write

Remove a reaction from an issue comment.

```ts
remove_reaction_from_issue_comment(args: // remove_reaction_from_issue_comment_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Comment Id
//
// Numeric issue or review comment ID.
comment_id: integer,
// Reaction Id
//
// Reaction ID to remove.
reaction_id: integer,
}): Promise<// remove_reaction_from_issue_comment_output
{
// GithubReactionActionResponse
result: {
// Success
//
// Whether the reaction action completed successfully.
success: boolean,
},
}>;
```

#### `search_issues` — Read

Search one repository or every repository the linked account can access. Supply at most one repository selector. Empty lists mean no repository filter. A `repo:owner/name` query does not require a separate repository selector.

```ts
search_issues(args: // search_issues_input
{
// Query
//
// GitHub issue search query. Supports repo:, org:, and other GitHub qualifiers. Without a repository selector, search all repositories available to the linked account.
query: string,
// Repository Full Name
//
// Optional repository or repositories in owner/name form.
repository_full_name?: string | string[] | null, // default: null
// Repository Id
//
// Optional GitHub repository ID or IDs.
repository_id?: integer | integer[] | null, // default: null
// Repository Url
//
// Optional GitHub repository URL or URLs.
repository_url?: string | string[] | null, // default: null
// Topn
//
// Maximum number of results to return.
topn?: integer, // default: 20
// Optional GitHub issue result sort.
// default: null
sort?:
// GithubIssueSort
 | ("best-match" | "created" | "updated" | "comments" | "reactions" | "interactions")
 | null
,
// Optional ascending or descending result order.
// default: null
order?:
// GithubSearchResultOrder
 | ("desc" | "asc")
 | null
,
// State
//
// Optional issue state filter.
state?: ("open" | "closed") | null, // default: null
}): Promise<// search_issues_output
{
// SearchIssuesResponse
result: {
// Issues
//
// Issues matching the GitHub search query.
issues: Array<
{
// Native GitHub browser URL for this issue or pull request; empty when unavailable.
display_url?: string,
// Title or number to display when citing this issue or pull request.
display_title?: string,
[key: string]: any,
}
>,
},
}>;
```

#### `unlock_issue_conversation` — Write

Unlock an issue or pull request conversation. Docs: https://docs.github.com/en/rest/issues/issues?apiVersion=2022-11-28#unlock-an-issue

```ts
unlock_issue_conversation(args: // unlock_issue_conversation_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Issue Number
//
// Issue number in the repository.
issue_number: integer,
}): Promise<// unlock_issue_conversation_output
{
// GithubSuccessResponse
result: {
// Success
//
// Whether the GitHub action completed successfully.
success: boolean,
},
}>;
```

#### `update_issue` — Write

Update a GitHub issue, including title/body, state, labels, assignees, or milestone. Returns a normalized issue snapshot after the patch. Docs: https://docs.github.com/en/rest/issues/issues?apiVersion=2022-11-28#update-an-issue

```ts
update_issue(args: // update_issue_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Issue Number
//
// Issue number in the repository.
issue_number: integer,
// Title
//
// Optional replacement issue title.
title?: string | null, // default: null
// Body
//
// Optional replacement Markdown body.
body?: string | null, // default: null
// State
//
// Optional issue state. Use closed to close or open to reopen.
state?: ("open" | "closed") | null, // default: null
// State Reason
//
// Optional state reason. GitHub uses this only with state changes. This wrapper supports `completed`, `not_planned`, `duplicate`, and `reopened`.
state_reason?: ("completed" | "not_planned" | "duplicate" | "reopened") | null, // default: null
// Assignees
//
// Optional full assignee list to set on the issue. This replaces the assignee set rather than adding to it.
assignees?: string[] | null, // default: null
// Labels
//
// Optional full label list to set on the issue. This replaces the label set rather than adding to it.
labels?: string[] | null, // default: null
// Milestone
//
// Optional milestone number to set on the issue. This wrapper does not expose an explicit way to clear an existing milestone.
milestone?: integer | null, // default: null
}): Promise<// update_issue_output
{
// WriteIssueResponse
result: {
// Issue
//
// GitHub issue payload after the write operation.
issue: { [key: string]: any },
// Url
//
// Canonical URL for the GitHub issue.
url?: string | null, // default: null
// Title
//
// Title of the GitHub issue.
title?: string | null, // default: null
},
}>;
```

#### `update_issue_comment` — Write

Update a top-level PR Conversation comment (Issue comment).

```ts
update_issue_comment(args: // update_issue_comment_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Comment Id
//
// Numeric issue or review comment ID.
comment_id: integer,
// Comment
//
// Replacement comment body.
comment: string,
}): Promise<// update_issue_comment_output
{
// GithubCommentResponse
result: {
// Id
//
// Identifier of the created GitHub comment.
id: integer,
},
}>;
```

### pullRequests

#### `add_reaction_to_pr` — Write

Add a reaction to a GitHub pull request.

```ts
add_reaction_to_pr(args: // add_reaction_to_pr_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Reaction
//
// Reaction identifier such as `+1` or `eyes`.
reaction: string,
}): Promise<// add_reaction_to_pr_output
{
// GithubReaction
//
// Reaction on an issue or pull request.
result: {
// Id
id: integer,
// Node Id
node_id: string,
// GithubUser
user: {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
},
// Content
content: string,
// Created At
created_at: string,
},
}>;
```

#### `add_reaction_to_pr_review_comment` — Write

Add a reaction to a pull request review comment.

```ts
add_reaction_to_pr_review_comment(args: // add_reaction_to_pr_review_comment_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Comment Id
//
// Numeric issue or review comment ID.
comment_id: integer,
// Reaction
//
// Reaction identifier such as `+1` or `eyes`.
reaction: string,
}): Promise<// add_reaction_to_pr_review_comment_output
{
// GithubReaction
//
// Reaction on an issue or pull request.
result: {
// Id
id: integer,
// Node Id
node_id: string,
// GithubUser
user: {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
},
// Content
content: string,
// Created At
created_at: string,
},
}>;
```

#### `add_review_to_pr` — Write

Add a review to a GitHub pull request. review is required for REQUEST_CHANGES and COMMENT events.

```ts
add_review_to_pr(args: // add_review_to_pr_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// GithubReviewAction
//
// Review action to take. `review` is required for `COMMENT` and `REQUEST_CHANGES`.
action: "COMMENT" | "APPROVE" | "REQUEST_CHANGES",
// Review
//
// Review body to submit. Required when requesting changes or leaving a comment.
review?: string | null, // default: null
// File Comments
//
// Optional inline file comments to include with the review.
// default: null
file_comments?:
 | Array<
// GithubFileComment
{
// Path
//
// Repository path of the file to comment on.
path: string,
// Position
//
// The position in the diff where you want to add a review comment. Note this value is not the same as the line number in the file. The position value equals the number of lines down from the first "@@" hunk header in the file you want to add a comment. The line just below the "@@" line is position 1, the next line is position 2, and so on. The position in the diff continues to increase through lines of whitespace and additional hunks until the beginning of a new file.
position?: integer | null, // default: null
// Body
//
// Body text for the review comment.
body: string,
// Line
//
// File line number for line-based review comments.
line?: integer | null, // default: null
// Side
//
// Diff side for `line`, such as `LEFT` or `RIGHT`.
side?: string | null, // default: null
// Start Line
//
// Starting line number for a multi-line review comment range.
start_line?: integer | null, // default: null
// Start Side
//
// Diff side for `start_line`, such as `LEFT` or `RIGHT`.
start_side?: string | null, // default: null
}
>
 | null
,
// Commit Id
//
// Optional commit SHA to anchor the review.
commit_id?: string | null, // default: null
}): Promise<// add_review_to_pr_output
{
// GithubReviewResponse
result: {
// Success
//
// Whether the review operation completed successfully.
success: boolean,
// Review Id
//
// Identifier of the created or updated review, when available.
review_id?: string | integer | null, // default: null
},
}>;
```

#### `convert_pull_request_to_draft` — Write

Convert an open pull request back to draft state. Returns the connector's normalized PR snapshot after the transition. Docs: https://docs.github.com/en/graphql/reference/mutations#convertpullrequesttodraft

```ts
convert_pull_request_to_draft(args: // convert_pull_request_to_draft_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
}): Promise<// convert_pull_request_to_draft_output
{
// _PullRequest
result: {
// Url
url: string,
// Number
number: integer,
// State
state: string,
// Merged
merged: boolean,
// Mergeable
mergeable: boolean,
// Draft
draft: boolean,
// Body
body?: string | null, // default: null
// Title
title?: string | null, // default: null
// Base
base?: string | null, // default: null
// Base Sha
base_sha?: string | null, // default: null
// Head
head?: string | null, // default: null
// Head Sha
head_sha?: string | null, // default: null
// Head Repo Id
head_repo_id?: integer | null, // default: null
// Head Repo Full Name
head_repo_full_name?: string | null, // default: null
// Merge Commit Sha
merge_commit_sha?: string | null, // default: null
// default: null
user?:
// GithubUser
 | {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
 | null
,
// Requested Reviewers
// default: null
requested_reviewers?:
 | Array<
// GithubUser
{
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
>
 | null
,
// Requested Team Reviewers
// default: null
requested_team_reviewers?:
 | Array<
// GithubTeamReviewer
{
// Slug
slug: string,
// Name
name?: string | null, // default: null
}
>
 | null
,
// Diff
//
// Not included in this metadata response.
diff?: null, // default: null
// Comments
//
// Not included in this metadata response.
comments?: null, // default: null
// Created At
created_at?: string | null, // default: null
// Updated At
updated_at?: string | null, // default: null
// Closed At
closed_at?: string | null, // default: null
// Merged At
merged_at?: string | null, // default: null
// Commits
commits?: integer | null, // default: null
// Changed Files
changed_files?: integer | null, // default: null
// Additions
additions?: integer | null, // default: null
// Deletions
deletions?: integer | null, // default: null
// Display Url
//
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `create_pull_request` — Write

Open a pull request in the repository. Returns the connector's normalized PR snapshot, not the full REST response payload. Docs: https://docs.github.com/en/rest/pulls/pulls?apiVersion=2022-11-28#create-a-pull-request

```ts
create_pull_request(args: // create_pull_request_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Title
//
// Title for the new pull request. Required unless `issue` is supplied.
title?: string | null, // default: null
// Body
//
// Pull request description or summary. GitHub allows omitting this field.
body?: string | null, // default: null
// Head Branch
//
// Compatibility alias for `head`, the branch containing the proposed changes.
head_branch?: string | null, // default: null
// Base Branch
//
// Compatibility alias for `base`, the target branch for the pull request.
base_branch?: string | null, // default: null
// Draft
//
// Create the pull request as a draft.
draft?: boolean, // default: false
// Head
//
// GitHub REST `head` branch containing the proposed changes.
head?: string | null, // default: null
// Base
//
// GitHub REST `base` branch that the pull request targets.
base?: string | null, // default: null
// Issue
//
// Existing issue number to convert into a pull request.
issue?: integer | null, // default: null
// Head Repo
//
// Repository where the head branch lives. Required by GitHub for some same-organization cross-repository pull requests.
head_repo?: string | null, // default: null
// Maintainer Can Modify
//
// Whether maintainers may modify the pull request branch.
maintainer_can_modify?: boolean | null, // default: null
}): Promise<// create_pull_request_output
{
// _PullRequest
result: {
// Url
url: string,
// Number
number: integer,
// State
state: string,
// Merged
merged: boolean,
// Mergeable
mergeable: boolean,
// Draft
draft: boolean,
// Body
body?: string | null, // default: null
// Title
title?: string | null, // default: null
// Base
base?: string | null, // default: null
// Base Sha
base_sha?: string | null, // default: null
// Head
head?: string | null, // default: null
// Head Sha
head_sha?: string | null, // default: null
// Head Repo Id
head_repo_id?: integer | null, // default: null
// Head Repo Full Name
head_repo_full_name?: string | null, // default: null
// Merge Commit Sha
merge_commit_sha?: string | null, // default: null
// default: null
user?:
// GithubUser
 | {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
 | null
,
// Requested Reviewers
// default: null
requested_reviewers?:
 | Array<
// GithubUser
{
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
>
 | null
,
// Requested Team Reviewers
// default: null
requested_team_reviewers?:
 | Array<
// GithubTeamReviewer
{
// Slug
slug: string,
// Name
name?: string | null, // default: null
}
>
 | null
,
// Diff
//
// Not included in this metadata response.
diff?: null, // default: null
// Comments
//
// Not included in this metadata response.
comments?: null, // default: null
// Created At
created_at?: string | null, // default: null
// Updated At
updated_at?: string | null, // default: null
// Closed At
closed_at?: string | null, // default: null
// Merged At
merged_at?: string | null, // default: null
// Commits
commits?: integer | null, // default: null
// Changed Files
changed_files?: integer | null, // default: null
// Additions
additions?: integer | null, // default: null
// Deletions
deletions?: integer | null, // default: null
// Display Url
//
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `dismiss_pull_request_review` — Write

Dismiss a submitted pull request review. Returns the normalized review snapshot after dismissal. Docs: https://docs.github.com/en/graphql/reference/mutations#dismisspullrequestreview

```ts
dismiss_pull_request_review(args: // dismiss_pull_request_review_input
{
// Review Id
//
// GraphQL pull request review node ID.
review_id: string,
// Message
//
// Dismissal message explaining why the review is being dismissed.
message: string,
}): Promise<// dismiss_pull_request_review_output
{
// DismissPullRequestReviewResponse
result: {
// Review
//
// Dismissed review payload returned by GitHub.
review: { [key: string]: any },
},
}>;
```

#### `fetch_pr` — Read

Fetch a pull request with its diff, metadata, and optionally comments.

```ts
fetch_pr(args: // fetch_pr_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
}): Promise<// fetch_pr_output
{
// FetchPullRequestResponse
result: {
// Pull Request
//
// Fetched GitHub pull request payload.
pull_request: { [key: string]: any },
// Url
//
// Canonical URL for the pull request.
url?: string | null, // default: null
// Title
//
// Title of the pull request.
title?: string | null, // default: null
// Diff
//
// Unified diff for the pull request, when requested.
diff?: string | null, // default: null
// Comments
//
// Pull request comments included in the response, when requested.
comments?: { [key: string]: any }[] | null, // default: null
// Display Url
//
// Browser URL for this GitHub pull request; empty when unavailable.
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Display title for this GitHub pull request.
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `fetch_pr_comments` — Read

Fetch a merged PR discussion timeline. The returned list combines issue comments, inline review comments, and review submissions into one normalized array. Docs: https://docs.github.com/en/rest/issues/comments?apiVersion=2022-11-28 Docs: https://docs.github.com/en/rest/pulls/comments?apiVersion=2022-11-28 Docs: https://docs.github.com/en/rest/pulls/reviews?apiVersion=2022-11-28

```ts
fetch_pr_comments(args: // fetch_pr_comments_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
}): Promise<// fetch_pr_comments_output
{
// FetchPrCommentsResponse
result: {
// Comments
//
// Comments associated with the pull request.
comments: Array<
{
// Native GitHub browser URL for this individual issue comment, pull-request comment, or review; empty when unavailable.
url?: string,
[key: string]: any,
}
>,
// Url
//
// Canonical URL for the pull request.
url?: string | null, // default: null
// Title
//
// Title of the pull request.
title?: string | null, // default: null
},
}>;
```

#### `fetch_pr_file_patch` — Read

Fetch the patch for one validated changed file in an accessible pull request. Call `list_pr_changed_filenames` first, then pass an exact returned path. A valid pull request that does not contain the path returns `patch=null`. A 404 means GitHub could not resolve the repository or pull request; do not retry other paths.

```ts
fetch_pr_file_patch(args: // fetch_pr_file_patch_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Path
//
// Exact changed-file path returned by `list_pr_changed_filenames` for this pull request. Do not guess paths or use this action to discover changed files.
path: string,
}): Promise<// fetch_pr_file_patch_output
{
// FetchPrFilePatchSingleResponse
result: {
// Patch for the requested pull request file, if GitHub returned one.
// default: null
patch?:
// GithubFilePatch
 | {
// Filename
filename?: string | null, // default: null
// Patch
patch?: string | null, // default: null
}
 | null
,
},
}>;
```

#### `fetch_pr_patch` — Read

Fetch the patch for a GitHub pull request across all changed-file pages.

```ts
fetch_pr_patch(args: // fetch_pr_patch_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
}): Promise<// fetch_pr_patch_output
{
// FetchPrPatchResponse
result: {
// Patches
//
// Per-file patches for the pull request.
patches: Array<
// GithubFilePatch
{
// Filename
filename?: string | null, // default: null
// Patch
patch?: string | null, // default: null
}
>,
// Url
//
// Canonical URL for the pull request.
url?: string | null, // default: null
// Title
//
// Title of the pull request.
title?: string | null, // default: null
},
}>;
```

#### `get_pr_diff` — Read

Fetch just the diff or patch text for a pull request.

```ts
get_pr_diff(args: // get_pr_diff_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Format
//
// Output format to return. Use `diff` for unified diff or `patch` for patch text.
format?: "diff" | "patch", // default: "diff"
}): Promise<// get_pr_diff_output
{
// GetPrDiffResponse
result: {
// Diff
//
// Unified diff for the pull request.
diff: string,
},
}>;
```

#### `get_pr_info` — Read

Get metadata (title, description, refs, and status) for a pull request. This action does *not* include the actual code changes. If you need the diff or per-file patches, call `fetch_pr_patch` instead (or use `get_users_recent_prs_in_repo` with ``include_diff=True`` when listing the user's own PRs).

```ts
get_pr_info(args: // get_pr_info_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
}): Promise<// get_pr_info_output
{
// _PullRequest
result: {
// Url
url: string,
// Number
number: integer,
// State
state: string,
// Merged
merged: boolean,
// Mergeable
mergeable: boolean,
// Draft
draft: boolean,
// Body
body?: string | null, // default: null
// Title
title?: string | null, // default: null
// Base
base?: string | null, // default: null
// Base Sha
base_sha?: string | null, // default: null
// Head
head?: string | null, // default: null
// Head Sha
head_sha?: string | null, // default: null
// Head Repo Id
head_repo_id?: integer | null, // default: null
// Head Repo Full Name
head_repo_full_name?: string | null, // default: null
// Merge Commit Sha
merge_commit_sha?: string | null, // default: null
// default: null
user?:
// GithubUser
 | {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
 | null
,
// Requested Reviewers
// default: null
requested_reviewers?:
 | Array<
// GithubUser
{
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
>
 | null
,
// Requested Team Reviewers
// default: null
requested_team_reviewers?:
 | Array<
// GithubTeamReviewer
{
// Slug
slug: string,
// Name
name?: string | null, // default: null
}
>
 | null
,
// Diff
//
// Not included in this metadata response.
diff?: null, // default: null
// Comments
//
// Not included in this metadata response.
comments?: null, // default: null
// Created At
created_at?: string | null, // default: null
// Updated At
updated_at?: string | null, // default: null
// Closed At
closed_at?: string | null, // default: null
// Merged At
merged_at?: string | null, // default: null
// Commits
commits?: integer | null, // default: null
// Changed Files
changed_files?: integer | null, // default: null
// Additions
additions?: integer | null, // default: null
// Deletions
deletions?: integer | null, // default: null
// Display Url
//
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `get_pr_reactions` — Read

Fetch reactions for a GitHub pull request.

```ts
get_pr_reactions(args: // get_pr_reactions_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Per Page
//
// Maximum number of results to return.
per_page?: integer | null, // default: null
// Page
//
// 1-based page number for pagination.
page?: integer | null, // default: null
}): Promise<// get_pr_reactions_output
{
// GithubReactionsResponse
result: {
// Reactions
//
// Reactions returned for the requested GitHub entity.
reactions: Array<
// GithubReaction
//
// Reaction on an issue or pull request.
{
// Id
id: integer,
// Node Id
node_id: string,
// GithubUser
user: {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
},
// Content
content: string,
// Created At
created_at: string,
}
>,
},
}>;
```

#### `get_pr_review_comment_reactions` — Read

Fetch reactions for a pull request review comment.

```ts
get_pr_review_comment_reactions(args: // get_pr_review_comment_reactions_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Comment Id
//
// Numeric issue or review comment ID.
comment_id: integer,
// Per Page
//
// Maximum number of results to return.
per_page?: integer | null, // default: null
// Page
//
// 1-based page number for pagination.
page?: integer | null, // default: null
}): Promise<// get_pr_review_comment_reactions_output
{
// GithubReactionsResponse
result: {
// Reactions
//
// Reactions returned for the requested GitHub entity.
reactions: Array<
// GithubReaction
//
// Reaction on an issue or pull request.
{
// Id
id: integer,
// Node Id
node_id: string,
// GithubUser
user: {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
},
// Content
content: string,
// Created At
created_at: string,
}
>,
},
}>;
```

#### `get_users_recent_prs_in_repo` — Read

List the user's recent GitHub pull requests in a repository. `limit` is the final number of PRs returned. The connector paginates the underlying GitHub search endpoint to satisfy larger limits.

```ts
get_users_recent_prs_in_repo(args: // get_users_recent_prs_in_repo_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Limit
//
// Maximum number of results to return.
limit?: integer, // default: 20
// State
//
// Pull request state filter such as `open`, `closed`, or `all`.
state?: string, // default: "all"
// Include Diff
//
// Include the pull request diff in each result.
include_diff?: boolean, // default: false
// Include Comments
//
// Include pull request comments in each result.
include_comments?: boolean, // default: false
}): Promise<// get_users_recent_prs_in_repo_output
{
// ListPullRequestsResponse
result: {
// Pull Requests
//
// Pull requests returned by the listing operation.
pull_requests: { [key: string]: any }[],
},
}>;
```

#### `label_pr` — Write

Label a pull request.

```ts
label_pr(args: // label_pr_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Label
//
// Label to add to the pull request.
label: string,
}): Promise<// label_pr_output
{
// _Success
result: {
// Success
//
// Whether the operation succeeded.
success: boolean,
},
}>;
```

#### `list_pr_changed_filenames` — Read

List changed filenames for a PR across all paginated file-list pages.

```ts
list_pr_changed_filenames(args: // list_pr_changed_filenames_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
}): Promise<// list_pr_changed_filenames_output
{
// ListPrChangedFilenamesResponse
result: {
// Filenames
//
// Changed file paths in the pull request.
filenames: string[],
},
}>;
```

#### `list_pull_request_review_threads` — Read

List inline review threads on a pull request, including resolved state. Returns GraphQL review thread nodes, including comment bodies and resolution metadata. Docs: https://docs.github.com/en/graphql/reference/objects#pullrequestreviewthread

```ts
list_pull_request_review_threads(args: // list_pull_request_review_threads_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
}): Promise<// list_pull_request_review_threads_output
{
// ListPullRequestReviewThreadsResponse
result: {
// Review Threads
//
// Review threads associated with the pull request.
review_threads: { [key: string]: any }[],
},
}>;
```

#### `list_pull_request_reviews` — Read

List review submissions on a pull request. Returns GraphQL review nodes normalized into the connector's review model. Docs: https://docs.github.com/en/graphql/reference/objects#pullrequestreview

```ts
list_pull_request_reviews(args: // list_pull_request_reviews_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
}): Promise<// list_pull_request_reviews_output
{
// ListPullRequestReviewsResponse
result: {
// Reviews
//
// Reviews recorded for the pull request.
reviews: { [key: string]: any }[],
},
}>;
```

#### `mark_pull_request_ready_for_review` — Write

Mark a draft pull request as ready for review. Returns the connector's normalized PR snapshot after the transition. Docs: https://docs.github.com/en/graphql/reference/mutations#markpullrequestreadyforreview

```ts
mark_pull_request_ready_for_review(args: // mark_pull_request_ready_for_review_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
}): Promise<// mark_pull_request_ready_for_review_output
{
// _PullRequest
result: {
// Url
url: string,
// Number
number: integer,
// State
state: string,
// Merged
merged: boolean,
// Mergeable
mergeable: boolean,
// Draft
draft: boolean,
// Body
body?: string | null, // default: null
// Title
title?: string | null, // default: null
// Base
base?: string | null, // default: null
// Base Sha
base_sha?: string | null, // default: null
// Head
head?: string | null, // default: null
// Head Sha
head_sha?: string | null, // default: null
// Head Repo Id
head_repo_id?: integer | null, // default: null
// Head Repo Full Name
head_repo_full_name?: string | null, // default: null
// Merge Commit Sha
merge_commit_sha?: string | null, // default: null
// default: null
user?:
// GithubUser
 | {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
 | null
,
// Requested Reviewers
// default: null
requested_reviewers?:
 | Array<
// GithubUser
{
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
>
 | null
,
// Requested Team Reviewers
// default: null
requested_team_reviewers?:
 | Array<
// GithubTeamReviewer
{
// Slug
slug: string,
// Name
name?: string | null, // default: null
}
>
 | null
,
// Diff
//
// Not included in this metadata response.
diff?: null, // default: null
// Comments
//
// Not included in this metadata response.
comments?: null, // default: null
// Created At
created_at?: string | null, // default: null
// Updated At
updated_at?: string | null, // default: null
// Closed At
closed_at?: string | null, // default: null
// Merged At
merged_at?: string | null, // default: null
// Commits
commits?: integer | null, // default: null
// Changed Files
changed_files?: integer | null, // default: null
// Additions
additions?: integer | null, // default: null
// Deletions
deletions?: integer | null, // default: null
// Display Url
//
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `merge_pull_request` — Write

Merge a pull request immediately. Returns GitHub's merge result payload (`sha`, `merged`, `message`). Docs: https://docs.github.com/en/rest/pulls/pulls?apiVersion=2022-11-28#merge-a-pull-request

```ts
merge_pull_request(args: // merge_pull_request_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Merge Method
//
// Optional merge method.
merge_method?: ("merge" | "squash" | "rebase") | null, // default: null
// Commit Title
//
// Optional override for the merge commit title.
commit_title?: string | null, // default: null
// Commit Message
//
// Optional override for the merge commit message.
commit_message?: string | null, // default: null
// Expected Head Sha
//
// Optional expected head SHA. GitHub rejects the merge if the PR head moved.
expected_head_sha?: string | null, // default: null
}): Promise<// merge_pull_request_output
{
// MergePullRequestResponse
result: {
// Sha
//
// Commit SHA created by the merge, when present.
sha?: string | null, // default: null
// Merged
//
// Whether GitHub reports the pull request as merged.
merged: boolean,
// Message
//
// Status message returned by GitHub.
message?: string | null, // default: null
},
}>;
```

#### `remove_pull_request_reviewers` — Write

Remove individual or team reviewer requests from a pull request. Returns the connector's normalized PR snapshot after the mutation. Docs: https://docs.github.com/en/rest/pulls/review-requests?apiVersion=2022-11-28#remove-requested-reviewers-from-a-pull-request

```ts
remove_pull_request_reviewers(args: // remove_pull_request_reviewers_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Reviewers
//
// Optional GitHub usernames to remove from review requests.
reviewers?: string[] | null, // default: null
// Team Reviewers
//
// Optional team slugs to remove from review requests.
team_reviewers?: string[] | null, // default: null
}): Promise<// remove_pull_request_reviewers_output
{
// _PullRequest
result: {
// Url
url: string,
// Number
number: integer,
// State
state: string,
// Merged
merged: boolean,
// Mergeable
mergeable: boolean,
// Draft
draft: boolean,
// Body
body?: string | null, // default: null
// Title
title?: string | null, // default: null
// Base
base?: string | null, // default: null
// Base Sha
base_sha?: string | null, // default: null
// Head
head?: string | null, // default: null
// Head Sha
head_sha?: string | null, // default: null
// Head Repo Id
head_repo_id?: integer | null, // default: null
// Head Repo Full Name
head_repo_full_name?: string | null, // default: null
// Merge Commit Sha
merge_commit_sha?: string | null, // default: null
// default: null
user?:
// GithubUser
 | {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
 | null
,
// Requested Reviewers
// default: null
requested_reviewers?:
 | Array<
// GithubUser
{
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
>
 | null
,
// Requested Team Reviewers
// default: null
requested_team_reviewers?:
 | Array<
// GithubTeamReviewer
{
// Slug
slug: string,
// Name
name?: string | null, // default: null
}
>
 | null
,
// Diff
//
// Not included in this metadata response.
diff?: null, // default: null
// Comments
//
// Not included in this metadata response.
comments?: null, // default: null
// Created At
created_at?: string | null, // default: null
// Updated At
updated_at?: string | null, // default: null
// Closed At
closed_at?: string | null, // default: null
// Merged At
merged_at?: string | null, // default: null
// Commits
commits?: integer | null, // default: null
// Changed Files
changed_files?: integer | null, // default: null
// Additions
additions?: integer | null, // default: null
// Deletions
deletions?: integer | null, // default: null
// Display Url
//
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `remove_reaction_from_pr` — Write

Remove a reaction from a GitHub pull request.

```ts
remove_reaction_from_pr(args: // remove_reaction_from_pr_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Reaction Id
//
// Reaction ID to remove.
reaction_id: integer,
}): Promise<// remove_reaction_from_pr_output
{
// GithubReactionActionResponse
result: {
// Success
//
// Whether the reaction action completed successfully.
success: boolean,
},
}>;
```

#### `remove_reaction_from_pr_review_comment` — Write

Remove a reaction from a pull request review comment.

```ts
remove_reaction_from_pr_review_comment(args: // remove_reaction_from_pr_review_comment_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Comment Id
//
// Numeric issue or review comment ID.
comment_id: integer,
// Reaction Id
//
// Reaction ID to remove.
reaction_id: integer,
}): Promise<// remove_reaction_from_pr_review_comment_output
{
// GithubReactionActionResponse
result: {
// Success
//
// Whether the reaction action completed successfully.
success: boolean,
},
}>;
```

#### `reply_to_review_comment` — Write

Reply to an inline review comment on a PR (Files changed thread). comment_id must be the ID of the thread’s top-level inline review comment (replies-to-replies are not supported by the API)

```ts
reply_to_review_comment(args: // reply_to_review_comment_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Comment Id
//
// Numeric issue or review comment ID.
comment_id: integer,
// Comment
//
// Reply text to post into the review thread.
comment: string,
}): Promise<// reply_to_review_comment_output
{
// GithubCommentResponse
result: {
// Id
//
// Identifier of the created GitHub comment.
id: integer,
},
}>;
```

#### `request_pull_request_reviewers` — Write

Request individual or team reviewers on a pull request. Returns the connector's normalized PR snapshot after the review request mutation. Docs: https://docs.github.com/en/rest/pulls/review-requests?apiVersion=2022-11-28#request-reviewers-for-a-pull-request

```ts
request_pull_request_reviewers(args: // request_pull_request_reviewers_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Reviewers
//
// Optional GitHub usernames to request for review.
reviewers?: string[] | null, // default: null
// Team Reviewers
//
// Optional team slugs to request for review.
team_reviewers?: string[] | null, // default: null
}): Promise<// request_pull_request_reviewers_output
{
// _PullRequest
result: {
// Url
url: string,
// Number
number: integer,
// State
state: string,
// Merged
merged: boolean,
// Mergeable
mergeable: boolean,
// Draft
draft: boolean,
// Body
body?: string | null, // default: null
// Title
title?: string | null, // default: null
// Base
base?: string | null, // default: null
// Base Sha
base_sha?: string | null, // default: null
// Head
head?: string | null, // default: null
// Head Sha
head_sha?: string | null, // default: null
// Head Repo Id
head_repo_id?: integer | null, // default: null
// Head Repo Full Name
head_repo_full_name?: string | null, // default: null
// Merge Commit Sha
merge_commit_sha?: string | null, // default: null
// default: null
user?:
// GithubUser
 | {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
 | null
,
// Requested Reviewers
// default: null
requested_reviewers?:
 | Array<
// GithubUser
{
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
>
 | null
,
// Requested Team Reviewers
// default: null
requested_team_reviewers?:
 | Array<
// GithubTeamReviewer
{
// Slug
slug: string,
// Name
name?: string | null, // default: null
}
>
 | null
,
// Diff
//
// Not included in this metadata response.
diff?: null, // default: null
// Comments
//
// Not included in this metadata response.
comments?: null, // default: null
// Created At
created_at?: string | null, // default: null
// Updated At
updated_at?: string | null, // default: null
// Closed At
closed_at?: string | null, // default: null
// Merged At
merged_at?: string | null, // default: null
// Commits
commits?: integer | null, // default: null
// Changed Files
changed_files?: integer | null, // default: null
// Additions
additions?: integer | null, // default: null
// Deletions
deletions?: integer | null, // default: null
// Display Url
//
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `resolve_review_thread` — Write

Resolve an inline pull request review thread. Docs: https://docs.github.com/en/graphql/reference/mutations#resolvereviewthread

```ts
resolve_review_thread(args: // resolve_review_thread_input
{
// Thread Id
//
// GraphQL review thread node ID.
thread_id: string,
}): Promise<// resolve_review_thread_output
{
// GithubReviewThreadResponse
result: {
// Review Thread
//
// Single GitHub review thread payload.
review_thread: { [key: string]: any },
},
}>;
```

#### `search_prs` — Read

Search GitHub pull requests globally, by organization, or optionally by repository.

```ts
search_prs(args: // search_prs_input
{
// Query
//
// Search query string.
query: string,
// Repository Full Name
//
// Repository or repositories in `owner/name` form to search within.
repository_full_name?: string | string[] | null, // default: null
// Repository Id
//
// Repository ID or IDs to search within.
repository_id?: integer | integer[] | null, // default: null
// Repository Url
//
// Repository URL or URLs to search within.
repository_url?: string | string[] | null, // default: null
// Org
//
// Optional GitHub organization to scope the search.
org?: string | null, // default: null
// Topn
//
// Maximum number of results to return.
topn?: integer, // default: 20
// Optional pull request sort order.
// default: null
sort?:
// GithubIssueSort
 | ("best-match" | "created" | "updated" | "comments" | "reactions" | "interactions")
 | null
,
// Optional result ordering.
// default: null
order?:
// GithubSearchResultOrder
 | ("desc" | "asc")
 | null
,
// State
//
// Optional pull request state filter: open, closed, or all.
state?: ("open" | "closed" | "all") | null, // default: null
}): Promise<// search_prs_output
{
// SearchIssuesResponse
result: {
// Issues
//
// Issues matching the GitHub search query.
issues: Array<
{
// Native GitHub browser URL for this issue or pull request; empty when unavailable.
display_url?: string,
// Title or number to display when citing this issue or pull request.
display_title?: string,
[key: string]: any,
}
>,
},
}>;
```

#### `unresolve_review_thread` — Write

Mark an inline pull request review thread as unresolved. Docs: https://docs.github.com/en/graphql/reference/mutations#unresolvereviewthread

```ts
unresolve_review_thread(args: // unresolve_review_thread_input
{
// Thread Id
//
// GraphQL review thread node ID.
thread_id: string,
}): Promise<// unresolve_review_thread_output
{
// GithubReviewThreadResponse
result: {
// Review Thread
//
// Single GitHub review thread payload.
review_thread: { [key: string]: any },
},
}>;
```

#### `update_pull_request` — Write

Update PR metadata, base branch, or open/closed state. Returns the connector's normalized PR snapshot. Docs: https://docs.github.com/en/rest/pulls/pulls?apiVersion=2022-11-28#update-a-pull-request

```ts
update_pull_request(args: // update_pull_request_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Title
//
// Optional replacement pull request title.
title?: string | null, // default: null
// Body
//
// Optional replacement pull request body.
body?: string | null, // default: null
// State
//
// Optional pull request state. Use closed to close or open to reopen.
state?: ("open" | "closed") | null, // default: null
// Base Branch
//
// Optional new base branch to retarget the pull request onto.
base_branch?: string | null, // default: null
// Maintainer Can Modify
//
// Whether maintainers may push commits to the head branch.
maintainer_can_modify?: boolean | null, // default: null
}): Promise<// update_pull_request_output
{
// _PullRequest
result: {
// Url
url: string,
// Number
number: integer,
// State
state: string,
// Merged
merged: boolean,
// Mergeable
mergeable: boolean,
// Draft
draft: boolean,
// Body
body?: string | null, // default: null
// Title
title?: string | null, // default: null
// Base
base?: string | null, // default: null
// Base Sha
base_sha?: string | null, // default: null
// Head
head?: string | null, // default: null
// Head Sha
head_sha?: string | null, // default: null
// Head Repo Id
head_repo_id?: integer | null, // default: null
// Head Repo Full Name
head_repo_full_name?: string | null, // default: null
// Merge Commit Sha
merge_commit_sha?: string | null, // default: null
// default: null
user?:
// GithubUser
 | {
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
 | null
,
// Requested Reviewers
// default: null
requested_reviewers?:
 | Array<
// GithubUser
{
// Login
login: string,
// Name
name?: string | null, // default: null
// Email
email?: string | null, // default: null
// Avatar Url
avatar_url?: string | null, // default: null
// Id
id?: integer | null, // default: null
}
>
 | null
,
// Requested Team Reviewers
// default: null
requested_team_reviewers?:
 | Array<
// GithubTeamReviewer
{
// Slug
slug: string,
// Name
name?: string | null, // default: null
}
>
 | null
,
// Diff
//
// Not included in this metadata response.
diff?: null, // default: null
// Comments
//
// Not included in this metadata response.
comments?: null, // default: null
// Created At
created_at?: string | null, // default: null
// Updated At
updated_at?: string | null, // default: null
// Closed At
closed_at?: string | null, // default: null
// Merged At
merged_at?: string | null, // default: null
// Commits
commits?: integer | null, // default: null
// Changed Files
changed_files?: integer | null, // default: null
// Additions
additions?: integer | null, // default: null
// Deletions
deletions?: integer | null, // default: null
// Display Url
//
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `update_review_comment` — Write

Update an inline review comment (or a reply) on a PR.

```ts
update_review_comment(args: // update_review_comment_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Comment Id
//
// Numeric issue or review comment ID.
comment_id: integer,
// Comment
//
// Replacement inline review comment body.
comment: string,
}): Promise<// update_review_comment_output
{
// GithubCommentResponse
result: {
// Id
//
// Identifier of the created GitHub comment.
id: integer,
},
}>;
```

### git

#### `compare_commits` — Read

Compare two commits/refs and return per-file stats plus compare metadata. This is a thin wrapper around `GithubPlugin.compare_commits` to provide a stable, compact response shape to connector consumers.

```ts
compare_commits(args: // compare_commits_input
{
// Repo Full Name
repo_full_name: string,
// Base
base: string,
// Head
head: string,
}): Promise<// compare_commits_output
{
// GithubCompareCommitsResult
//
// Minimal, stable subset of `GET /repos/{owner}/{repo}/compare/{base}...{head}`.
//
// Consumers generally only need commit refs + ahead/behind counts and per-file stats
// (changes/additions/deletions).
result: {
// Repository Full Name
repository_full_name: string,
// Base
base: string,
// Head
head: string,
// Status
status?: string | null, // default: null
// Ahead By
ahead_by?: integer | null, // default: null
// Behind By
behind_by?: integer | null, // default: null
// Total Commits
total_commits?: integer | null, // default: null
// Too Large
too_large?: boolean | null, // default: null
// default: null
base_commit?:
// GithubCompareCommitRef
//
// A lightweight commit reference used by compare endpoints.
 | {
// Sha
sha: string,
// Url
url?: string | null, // default: null
// Html Url
html_url?: string | null, // default: null
}
 | null
,
// default: null
merge_base_commit?:
// GithubCompareCommitRef
//
// A lightweight commit reference used by compare endpoints.
 | {
// Sha
sha: string,
// Url
url?: string | null, // default: null
// Html Url
html_url?: string | null, // default: null
}
 | null
,
// Files
// default: []
files?: Array<
// GithubCompareFileStats
//
// Per-file change stats returned by the compare endpoint.
{
// Filename
filename: string,
// Status
status?: string | null, // default: null
// Additions
additions?: integer | null, // default: null
// Deletions
deletions?: integer | null, // default: null
// Changes
changes?: integer | null, // default: null
// Previous Filename
previous_filename?: string | null, // default: null
}
>,
},
}>;
```

#### `create_branch` — Write

Create a new branch from exactly one existing commit SHA or base ref.

```ts
create_branch(args: // create_branch_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Branch Name
//
// Branch name to create or update.
branch_name: string,
// Sha
//
// Existing commit SHA to use as the new branch's starting point. Provide exactly one of `sha` or `base_ref`.
sha?: string | null, // default: null
// Base Ref
//
// Existing branch, tag, or commit ref to use as the new branch's starting point. Provide exactly one of `base_ref` or `sha`.
base_ref?: string | null, // default: null
}): Promise<// create_branch_output
{
// _Branch
result: {
// Branch
//
// Name of the created branch.
branch: string,
},
}>;
```

#### `create_commit` — Write

Create a commit pointing to tree_sha with one or more parents.

```ts
create_commit(args: // create_commit_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Message
//
// Commit message to use for the new commit.
message: string,
// Tree Sha
//
// Tree SHA to point the new commit at.
tree_sha: string,
// Parent Sha
//
// Parent commit SHA for the new commit.
parent_sha: string,
// Additional Parent Shas
//
// Additional ordered commit parent SHAs. Defaults to no additional parents.
additional_parent_shas?: string[] | null, // default: null
}): Promise<// create_commit_output
{
// _Sha
result: {
// Sha
//
// SHA of the created Git object.
sha: string,
},
}>;
```

#### `fetch_commit` — Read

Fetch a commit with its metadata, diff, and canonical URL.

```ts
fetch_commit(args: // fetch_commit_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Commit Sha
//
// Commit SHA.
commit_sha: string,
}): Promise<// fetch_commit_output
{
// FetchCommitResponse
result: {
// Commit
//
// Fetched GitHub commit payload.
commit: { [key: string]: any },
// Url
//
// Canonical URL for the commit.
url?: string | null, // default: null
// Title
//
// Display title for the commit.
title?: string | null, // default: null
// Diff
//
// Unified diff for the commit, when requested.
diff?: string | null, // default: null
// Display Url
//
// Browser URL for this GitHub commit; empty when unavailable.
// Additional JSON Schema constraints: readOnly=true
display_url: string,
// Display Title
//
// Display title for this GitHub commit.
// Additional JSON Schema constraints: readOnly=true
display_title: string,
},
}>;
```

#### `search_branches` — Read

Search GitHub branches within a repository.

```ts
search_branches(args: // search_branches_input
{
// Owner
//
// GitHub repository owner or organization name.
owner: string,
// Repo Name
//
// Repository name without the owner prefix.
repo_name: string,
// Query
//
// Search query string.
query: string,
// Page Size
//
// Maximum number of results to return.
page_size?: integer, // default: 20
// Cursor
//
// Opaque cursor from a previous branch search.
cursor?: string | null, // default: null
}): Promise<// search_branches_output
{
// GithubBranchSearchResult
result: {
// Branches
branches: Array<
// GithubBranch
{
// Branch
branch: string,
}
>,
// Cursor
cursor: string | null,
},
}>;
```

#### `search_commits` — Read

Search GitHub commits globally, by organization, or optionally by repository. Include at least one non-qualifier search term in the query. To list recent commits without matching text, pass an empty query with `repository_full_name` and use the default descending order.

```ts
search_commits(args: // search_commits_input
{
// Query
//
// Commit search text. Include at least one non-qualifier search term; GitHub rejects queries made only of qualifiers such as `author:` or `committer-date:`. To list recent commits in a repository without matching text, pass an empty string with `repository_full_name` and keep the default descending order.
query: string,
// Repository Full Name
//
// Repository or repositories in `owner/name` form to search within.
repository_full_name?: string | string[] | null, // default: null
// Repository Id
//
// Repository ID or IDs to search within.
repository_id?: integer | integer[] | null, // default: null
// Repository Url
//
// Repository URL or URLs to search within.
repository_url?: string | string[] | null, // default: null
// Org
//
// Optional GitHub organization to scope the search.
org?: string | null, // default: null
// Topn
//
// Maximum number of results to return.
topn?: integer, // default: 20
// Optional commit sort order.
// default: null
sort?:
// GithubCommitSort
 | ("best-match" | "author-date" | "committer-date")
 | null
,
// Optional result ordering.
// default: null
order?:
// GithubSearchResultOrder
 | ("desc" | "asc")
 | null
,
}): Promise<// search_commits_output
{
// SearchCommitsResponse
result: {
// Commits
//
// Commits matching the GitHub search query.
commits: Array<
{
// Native GitHub browser URL for this commit; null when GitHub does not supply one. The separate REST URL is not a browser citation.
html_url?: string | null,
[key: string]: any,
}
>,
},
}>;
```

#### `update_ref` — Write

Move a branch ref to a commit, rejecting a mismatched expected_sha. Inspect the new branch head before retrying a rejected lease.

```ts
update_ref(args: // update_ref_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Branch Name
//
// Branch name to create or update.
branch_name: string,
// Sha
//
// Commit SHA.
sha: string,
// Force
//
// Force the ref update even if it is not a fast-forward.
force?: boolean, // default: false
// Expected Sha
//
// Expected branch head SHA; combine with force=true for force-with-lease.
expected_sha?: string | null, // default: null
}): Promise<// update_ref_output
{
// _Success
result: {
// Success
//
// Whether the operation succeeded.
success: boolean,
},
}>;
```

### files

#### `create_blob` — Write

Create a blob in the repository and return its SHA.

```ts
create_blob(args: // create_blob_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Content
//
// Blob content to store in the repository.
content: string,
// Encoding
//
// One of utf-8 or base64. Default is utf-8.
encoding?: "utf-8" | "base64", // default: "utf-8"
}): Promise<// create_blob_output
{
// _Sha
result: {
// Sha
//
// SHA of the created Git object.
sha: string,
},
}>;
```

#### `create_file` — Write

Create a new UTF-8 text file through GitHub's contents API. To make the first commit in an empty repository, omit branch. Returns only the resulting commit SHA, not GitHub's full content/commit payload. Docs: https://docs.github.com/en/rest/repos/contents?apiVersion=2022-11-28#create-or-update-file-contents

```ts
create_file(args: // create_file_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Path
//
// New file path within the repository. The path must not already exist on the target branch. To replace an existing file, call fetch_file first and pass its current blob SHA to update_file.
path: string,
// Content
//
// Complete UTF-8 text contents to write. This wrapper base64-encodes the text for GitHub's contents API.
content: string,
// Message
//
// Commit message for the new file.
message: string,
// Branch
//
// Optional existing branch for the new file. Omit to use the default branch. To target a new named branch, call create_branch first.
branch?: string | null, // default: null
}): Promise<// create_file_output
{
// _FileCommit
result: {
// Commit Sha
//
// SHA of the commit that changed the file.
commit_sha: string,
},
}>;
```

#### `create_tree` — Write

Create a tree object in the repository from the given elements.

```ts
create_tree(args: // create_tree_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Tree Elements
//
// Tree entries to include in the new tree object.
tree_elements: { [key: string]: any }[],
// Base Tree Sha
//
// Optional base tree SHA to build on. Leave null to create from scratch.
base_tree_sha?: string | null, // default: null
}): Promise<// create_tree_output
{
// _Sha
result: {
// Sha
//
// SHA of the created Git object.
sha: string,
},
}>;
```

#### `delete_file` — Write

Delete a file through GitHub's contents API. Returns only the resulting commit SHA. Docs: https://docs.github.com/en/rest/repos/contents?apiVersion=2022-11-28#delete-a-file

```ts
delete_file(args: // delete_file_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Path
//
// Path for the existing file within the repository.
path: string,
// Message
//
// Commit message for the file deletion.
message: string,
// Sha
//
// Current blob SHA of the file being deleted, usually from `fetch_file`.
sha: string,
// Branch
//
// Optional branch to update. Leave null to use the default branch.
branch?: string | null, // default: null
}): Promise<// delete_file_output
{
// _FileCommit
result: {
// Commit Sha
//
// SHA of the commit that changed the file.
commit_sha: string,
},
}>;
```

#### `fetch_blob` — Read

Fetch blob content by SHA from the given repository.

```ts
fetch_blob(args: // fetch_blob_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Blob Sha
//
// Blob SHA returned by GitHub.
blob_sha: string,
}): Promise<// fetch_blob_output
{
// _Content
result: {
// Content
//
// Fetched content.
content: string,
},
}>;
```

#### `fetch_file` — Read

Fetch file content by repository path, using the default branch when ref is omitted.

```ts
fetch_file(args: // fetch_file_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Path
//
// Repository path for the file to fetch.
path: string,
// Ref
//
// Optional branch, tag, or commit ref to read from. Omit this unless the ref is known; the repository default branch will be used when omitted.
ref?: string | null, // default: null
// Encoding
//
// One of utf-8 or base64. Default is utf-8.
encoding?: "utf-8" | "base64", // default: "utf-8"
// Start Line
//
// Optional 1-based first line to return.
// default: null
start_line?:
 | integer // exclusiveMinimum: 0
 | null
,
// End Line
//
// Optional 1-based last line to return.
// default: null
end_line?:
 | integer // exclusiveMinimum: 0
 | null
,
}): Promise<// fetch_file_output
{
// _File
result: {
// Content
//
// Fetched content.
content: string,
// Encoding
//
// Encoding of the file content.
encoding: string,
// Sha
//
// Blob SHA of the fetched file.
sha: string,
// Display Url
//
// Browser URL for the file.
display_url: string,
// Display Title
//
// File name for display.
display_title: string,
// Git Lfs Pointer
//
// When true, content contains a Git LFS pointer. Fetch the referenced object to read the file.
git_lfs_pointer?: boolean, // default: false
},
}>;
```

#### `search` — Read

Search GitHub files and return matching excerpts when available. Provide a plain string query, avoid GitHub query flags such as ``is:pr``. Include keywords that match file names, functions, or error messages. ``repository_name`` or ``org`` can narrow the search scope. Example: ``query="tokenizer bug" repository_name="openai/tiktoken"`` or ``query="tokenizer bug" repository_name="tiktoken" org="openai"``. Fully qualified repository names keep their explicit owner even when ``org`` is set. Code search covers the default branch. Use ``fetch_file`` for full file contents. ``topn`` is the number of results to return. No results are returned if the query is empty.

```ts
search(args: // search_input
{
// Query
//
// Search query string.
query: string,
// Topn
//
// Maximum number of results to return.
topn?: integer, // default: 20
// Repository Name
//
// Repository or repositories to search within, in owner/name format. Short repository names require org.
repository_name?: string | string[] | null, // default: null
// Org
//
// GitHub organization to search, or owner for short repository names.
org?: string | null, // default: null
}): Promise<// search_output
{
// SearchResponse
result: {
// Results
//
// GitHub search results with file links and text_matches excerpts when available. Match indices are offsets within each fragment, not file line numbers.
results: Array<
{
// Native GitHub browser URL for this matching file.
display_url?: string,
[key: string]: any,
}
>,
},
}>;
```

#### `update_file` — Write

Replace a UTF-8 text file through GitHub's contents API. Returns the resulting commit SHA and content blob SHA. Use `content_sha` for a subsequent sequential update. Do not run update/delete writes for the same path in parallel. Docs: https://docs.github.com/en/rest/repos/contents?apiVersion=2022-11-28#create-or-update-file-contents

```ts
update_file(args: // update_file_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Path
//
// Path for the existing file within the repository.
path: string,
// Content
//
// Complete replacement UTF-8 text contents. This wrapper base64-encodes the text for GitHub's contents API.
content: string,
// Message
//
// Commit message for the file update.
message: string,
// Sha
//
// Current blob SHA of the file being updated, usually from `fetch_file`.
sha: string,
// Branch
//
// Optional branch to update. Leave null to use the default branch.
branch?: string | null, // default: null
}): Promise<// update_file_output
{
// _UpdatedFile
result: {
// Commit Sha
//
// SHA of the commit that changed the file.
commit_sha: string,
// Content Sha
//
// New blob SHA to use for the next update or deletion.
content_sha: string,
},
}>;
```

### other

#### `download_user_content` — Read

Download an image or video attached to a GitHub pull request, issue, comment, or review. Pass the user-attachments link and its source_url to get a reusable file_uri. Direct private-user-images URLs still return inline base64 content. Use fetch_file for repository files.

```ts
download_user_content(args: // download_user_content_input
{
// Url
//
// Exact https://github.com/user-attachments/assets/… link from the source, or a https://private-user-images.githubusercontent.com image URL for inline content.
url: string,
// Source Url
//
// Required for user-attachments links. For a PR or issue body, use its GitHub URL without a section anchor. For a comment or review, use its exact permalink.
source_url?: string | null, // default: null
}): Promise<// download_user_content_output
{
// _UserContent
result: {
// Content
//
// Inline base64 for a direct image URL.
content?: string | null, // default: null
// Reusable file reference for a GitHub user-attachments link.
// default: null
file_uri?:
// _AttachmentFileReference
 | {
// Download Url
//
// User-scoped Sediment URI for reading the attachment.
download_url: string,
// File Id
//
// Reusable identifier for the stored attachment.
file_id: string,
// Mime Type
//
// Media type returned by GitHub.
mime_type?: string | null, // default: null
// File Name
//
// File name derived from the attachment ID and media type.
file_name?: string | null, // default: null
}
 | null
,
},
}>;
```

#### `enable_auto_merge` — Write

Enable auto-merge for a pull request. A branch with a merge queue cannot accept a per-PR merge method. Docs: https://docs.github.com/en/graphql/reference/mutations#enablepullrequestautomerge

```ts
enable_auto_merge(args: // enable_auto_merge_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Pr Number
//
// Pull request number in the repository.
pr_number: integer,
// Merge Method
//
// Requested method (`merge` creates a merge commit). Defaults to squash if allowed, then merge, then rebase.
merge_method?: ("merge" | "squash" | "rebase") | null, // default: null
}): Promise<// enable_auto_merge_output
{
// _Success
result: {
// Success
//
// Whether the operation succeeded.
success: boolean,
},
}>;
```

#### `fetch` — Read

Fetch approved public GitHub repository resources and repository files. Supports repositories, repository label lists, directories, code and issue search, and blob or raw file URLs. Pull requests, issues, commits, branches, workflow runs, releases, Git data, commit statuses, and rulesets include their collections and subresources via GET only, including branch-protection and ruleset reads. Fetch an individual workflow to check whether it is enabled. List a repository's Actions artifacts across workflow runs, with sizes and expiration dates. The active connection's repository permissions still apply. Managed GitHub App installation connections exclude administration access, so they cannot read branch-protection endpoints that require that permission. Unlisted API endpoints and non-public-GitHub hosts are rejected. Sensitive endpoint families, such as user, organization, and secrets APIs, are not supported. Contents URLs without a ref use the repository's default branch. JSON responses are returned unchanged; oversized or non-UTF-8 responses are rejected, so binary downloads are not supported.

```ts
fetch(args: // fetch_input
{
// Url
//
// Approved public GitHub repository, file, directory, issue, pull request, commit, branch, blob, README, workflow run, release, Git data, commit status, ruleset, code-search, or issue-search URL. Includes collections and subresources of pull requests, issues, commits, branches, workflow runs, releases, Git data, statuses, and rulesets. List repository labels at https://api.github.com/repos/owner/repo/labels or Actions artifacts at https://api.github.com/repos/owner/repo/actions/artifacts with page and per_page for pagination. Read a workflow by ID or filename, for example https://api.github.com/repos/owner/repo/actions/workflows/ci.yml. Responses must contain UTF-8 text. Supports github.com, GitHub REST API (api.github.com), and raw.githubusercontent.com URLs. Examples: https://github.com/owner/repo/blob/main/README.md, https://api.github.com/repos/owner/repo/contents/README.md, and https://raw.githubusercontent.com/owner/repo/main/README.md. A blob URL with a line anchor like #L42 or #L42-L50 returns only the selected lines. Remove the anchor to read the whole file. Contents URLs without a ref use the repository's default branch.
url: string,
}): Promise<// fetch_output
{
// FetchResponse
result: {
// Content
//
// Fetched document or page content.
content: string,
// Title
//
// Title inferred for the fetched content.
title?: string | null, // default: null
// Modified Date
//
// Last modified timestamp for the fetched content, when available.
modified_date?: string | null, // default: null
// Url
//
// Canonical GitHub URL for the fetched content.
url?: string | null, // default: null
},
}>;
```

### automation

#### `download_workflow_artifact` — Read

Download a GitHub Actions workflow artifact ZIP archive. GitHub serves this endpoint through a temporary redirect; the underlying client follows that redirect before returning a reusable file reference for the ZIP bytes. Docs: https://docs.github.com/en/rest/actions/artifacts?apiVersion=2022-11-28#download-an-artifact

```ts
download_workflow_artifact(args: // download_workflow_artifact_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Artifact Id
//
// GitHub Actions workflow artifact ID.
artifact_id: integer,
// File Name
//
// Optional ZIP file name for the returned file reference.
file_name?: string | null, // default: null
}): Promise<// download_workflow_artifact_output
{
// DownloadWorkflowArtifactResponse
result: {
// File reference for the downloaded GitHub Actions artifact ZIP.
file_uri:
// ConnectorFileReference
//
// Connector-local file reference payload used for upload/download handoff.
 & {
// Download Url
download_url: string,
// File Id
file_id: string,
// Mime Type
mime_type?: string | null, // default: null
// File Name
file_name?: string | null, // default: null
}
,
// Artifact Id
//
// GitHub Actions workflow artifact ID.
artifact_id: integer,
// File Name
//
// Materialized artifact ZIP file name.
file_name: string,
// Mime Type
//
// MIME type for the materialized artifact ZIP.
mime_type: string,
},
}>;
```

#### `fetch_commit_workflow_runs` — Read

Fetch up to 100 GitHub Actions runs with the given head commit SHA and trigger event. The event defaults to `pull_request`. Use `schedule` for scheduled runs or `push` for runs triggered by a push. Docs: https://docs.github.com/en/rest/actions/workflow-runs?apiVersion=2022-11-28#list-workflow-runs-for-a-repository

```ts
fetch_commit_workflow_runs(args: // fetch_commit_workflow_runs_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Commit Sha
//
// Commit SHA.
commit_sha: string,
// Event
//
// GitHub event that triggered the workflow.
event?: string, // default: "pull_request"
}): Promise<// fetch_commit_workflow_runs_output
{
// FetchCommitWorkflowRunsResponse
result: {
// Workflow Runs
//
// Workflow runs associated with the commit.
workflow_runs: { [key: string]: any }[],
},
}>;
```

#### `fetch_workflow_job_logs` — Read

Fetch decoded logs for a GitHub Actions workflow job. GitHub serves this endpoint through a temporary redirect; the underlying client follows that redirect before decoding the bytes. Docs: https://docs.github.com/en/rest/actions/workflow-jobs?apiVersion=2022-11-28#download-job-logs-for-a-workflow-run-job

```ts
fetch_workflow_job_logs(args: // fetch_workflow_job_logs_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Job Id
//
// GitHub Actions workflow job ID.
job_id: integer,
}): Promise<// fetch_workflow_job_logs_output
{
// FetchWorkflowJobLogsResponse
result: {
// Content
//
// Raw log content for the GitHub workflow job.
content: string,
},
}>;
```

#### `fetch_workflow_job_steps` — Read

Fetch steps for a GitHub Actions workflow job. Returns only step summaries, not the full job payload. Docs: https://docs.github.com/en/rest/actions/workflow-jobs?apiVersion=2022-11-28#get-a-job-for-a-workflow-run

```ts
fetch_workflow_job_steps(args: // fetch_workflow_job_steps_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Job Id
//
// GitHub Actions workflow job ID.
job_id: integer,
}): Promise<// fetch_workflow_job_steps_output
{
// FetchWorkflowJobStepsResponse
result: {
// Steps
//
// Steps belonging to the selected GitHub workflow job.
steps: { [key: string]: any }[],
},
}>;
```

#### `fetch_workflow_run_artifacts` — Read

Fetch artifacts for a GitHub Actions workflow run. This wrapper returns the first page only. Docs: https://docs.github.com/en/rest/actions/artifacts?apiVersion=2022-11-28#list-workflow-run-artifacts

```ts
fetch_workflow_run_artifacts(args: // fetch_workflow_run_artifacts_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Run Id
//
// GitHub Actions workflow run ID.
run_id: integer,
// Name
//
// Optional artifact name to filter by.
name?: string | null, // default: null
}): Promise<// fetch_workflow_run_artifacts_output
{
// FetchWorkflowRunArtifactsResponse
result: {
// Artifacts
//
// Artifacts belonging to the selected GitHub workflow run.
artifacts: { [key: string]: any }[],
},
}>;
```

#### `fetch_workflow_run_jobs` — Read

Fetch jobs for a GitHub Actions workflow run. This wrapper returns the latest attempt's jobs from the first page only. Docs: https://docs.github.com/en/rest/actions/workflow-jobs?apiVersion=2022-11-28#list-jobs-for-a-workflow-run

```ts
fetch_workflow_run_jobs(args: // fetch_workflow_run_jobs_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Run Id
//
// GitHub Actions workflow run ID.
run_id: integer,
}): Promise<// fetch_workflow_run_jobs_output
{
// FetchWorkflowRunJobsResponse
result: {
// Jobs
//
// Jobs belonging to the selected GitHub workflow run.
jobs: { [key: string]: any }[],
},
}>;
```

#### `get_commit_combined_status` — Read

Fetch the combined CI status and individual status checks for a commit.

```ts
get_commit_combined_status(args: // get_commit_combined_status_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Commit Sha
//
// Commit SHA.
commit_sha: string,
}): Promise<// get_commit_combined_status_output
{
// FetchCommitCombinedStatusResponse
result: {
// Statuses
//
// Combined status checks reported for the commit.
statuses: { [key: string]: any }[],
},
}>;
```

#### `rerun_failed_workflow_run_jobs` — Write

Re-run all failed jobs in a GitHub Actions workflow run. Use this to retry only the failed jobs from a workflow run, instead of starting a full new attempt for successful jobs too. The linked GitHub app or token must have GitHub Actions write permission for the repository. Docs: https://docs.github.com/en/rest/actions/workflow-runs?apiVersion=2022-11-28#re-run-failed-jobs-from-a-workflow-run

```ts
rerun_failed_workflow_run_jobs(args: // rerun_failed_workflow_run_jobs_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Run Id
//
// GitHub Actions workflow run ID.
run_id: integer,
}): Promise<// rerun_failed_workflow_run_jobs_output
{
// GithubSuccessResponse
result: {
// Success
//
// Whether the GitHub action completed successfully.
success: boolean,
},
}>;
```

#### `rerun_workflow_job` — Write

Re-run one GitHub Actions workflow job. Use this when a specific failed or cancelled job should be retried without re-running every failed job in the workflow run. The linked GitHub app or token must have GitHub Actions write permission for the repository. Docs: https://docs.github.com/en/rest/actions/workflow-runs?apiVersion=2022-11-28#re-run-a-job-from-a-workflow-run

```ts
rerun_workflow_job(args: // rerun_workflow_job_input
{
// Repo Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repo_full_name: string,
// Job Id
//
// GitHub Actions workflow job ID to re-run.
job_id: integer,
}): Promise<// rerun_workflow_job_output
{
// GithubSuccessResponse
result: {
// Success
//
// Whether the GitHub action completed successfully.
success: boolean,
},
}>;
```

### identity

#### `get_profile` — Read

Retrieve the authenticated user's GitHub profile. To identify the connected account, read the GitHub username from `structuredContent.nickname`. The `name` field is the user's display name. The text response may simply say `Action completed.` on success.

```ts
get_profile(args: // get_profile_input
object): Promise<// get_profile_output
{
// GithubProfile
//
// The authenticated user's GitHub profile.
result: {
// Id
//
// GitHub account ID.
id?: string | null, // default: null
// Name
//
// Display name on the GitHub profile.
name?: string | null, // default: null
// Email
//
// Public email or, if absent, a verified account email that may be private.
email?: string | null, // default: null
// Nickname
//
// Authenticated GitHub username.
nickname?: string | null, // default: null
// Picture
//
// URL of the user's GitHub avatar.
picture?: string | null, // default: null
},
}>;
```

#### `get_user_login` — Read

Return the GitHub login for the authenticated user.

```ts
get_user_login(args: // get_user_login_input
object): Promise<// get_user_login_output
{
// _UserLogin
result: {
// Login
//
// Authenticated GitHub username.
login: string,
// Id
//
// Numeric ID of the authenticated GitHub user.
id: integer,
},
}>;
```

#### `list_installations` — Read

List accessible installations, optionally filtering to managed setup accounts.

```ts
list_installations(args: // list_installations_input
{
// Manageable Only
manageable_only?: boolean, // default: false
// Limit
//
// Maximum installations to return.
// default: null
limit?:
 | integer // minimum: 1
 | null
,
}): Promise<// list_installations_output
{
// ListInstallationsResponse
result: {
// App Installation Url
//
// GitHub page where the user can install the app on another account or manage repository access.
app_installation_url?: string | null, // default: null
// Allow All Repositories For Testing
//
// Whether the current actor has the internal all-repository testing override.
allow_all_repositories_for_testing?: boolean, // default: false
// Installations
//
// GitHub App installations available to the account.
installations: { [key: string]: any }[],
},
}>;
```

#### `list_installed_accounts` — Read

List all accounts that the user has installed our GitHub app on.

```ts
list_installed_accounts(args: // list_installed_accounts_input
object): Promise<// list_installed_accounts_output
{
// ListInstalledAccountsResponse
result: {
// App Installation Url
//
// GitHub page where the user can install the app on another account or manage repository access.
app_installation_url?: string | null, // default: null
// Accounts
//
// GitHub accounts or installations available to the app.
accounts: { [key: string]: any }[],
},
}>;
```

#### `list_user_org_memberships` — Read

List the authenticated user's organization memberships.

```ts
list_user_org_memberships(args: // list_user_org_memberships_input
object): Promise<// list_user_org_memberships_output
{
// _Organizations
result: {
// Orgs
//
// Organization logins for the authenticated user.
orgs: string[],
},
}>;
```

#### `list_user_orgs` — Read

List organizations the authenticated user is a member of.

```ts
list_user_orgs(args: // list_user_orgs_input
object): Promise<// list_user_orgs_output
{
// _Organizations
result: {
// Orgs
//
// Organization logins for the authenticated user.
orgs: string[],
},
}>;
```

### repository

#### `get_repo` — Read

Retrieve metadata for a GitHub repository. You must populate exactly one of `repository_full_name`, `repository_id`, or `repository_url`: - `repository_full_name`: `owner/name`, such as `octocat/Hello-World`. Maps to GitHub REST `owner` and `repo` path parameters. - `repository_id`: numeric GitHub repository ID, such as `1296269`. - `repository_url`: repository URL or nested repository URL, such as a PR, issue, branch, file, REST API, GitHub Enterprise Server `/api/v3`, or GHE.com API URL. GitHub REST repository docs: https://docs.github.com/en/rest/repos/repos#get-a-repository GitHub Enterprise Server REST docs: https://docs.github.com/en/enterprise-server@latest/rest/using-the-rest-api/getting-started-with-the-rest-api GHE.com API host docs: https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency#api-access

```ts
get_repo(args: // get_repo_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name?: string | null, // default: null
// Repository Id
//
// Numeric GitHub repository ID, such as `1296269`. Use this only when the stable repository `id` from a GitHub repository object is available: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_id?: integer | null, // default: null
// Repository Url
//
// GitHub repository URL, or a nested repository URL such as a pull request, issue, branch, or file URL. Examples: `https://github.com/octocat/Hello-World/pull/123`, `https://api.github.com/repos/octocat/Hello-World`, `https://github.example.com/api/v3/repos/octo/repo`. Supports GitHub Enterprise Server custom hostnames and GHE.com API hosts. Docs: https://docs.github.com/en/rest/repos/repos#get-a-repository and https://docs.github.com/en/enterprise-server@latest/rest/using-the-rest-api/getting-started-with-the-rest-api and https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency#api-access
repository_url?: string | null, // default: null
}): Promise<// get_repo_output
{
// GithubRepo
//
// https://docs.github.com/en/rest/repos/repos?apiVersion=2022-11-28#get-a-repository
result: {
// Id
id: string,
// Name
name: string,
// GithubRepoOwner
owner: {
// Login
login: string,
// Id
id: integer,
// Type
type: string,
// Avatar Url
avatar_url: string,
// Url
url: string,
},
// Repository Full Name
repository_full_name: string,
// GithubRepoPermissions
permissions: {
// Admin
admin: boolean,
// Maintain
maintain: boolean,
// Pull
pull: boolean,
// Push
push: boolean,
// Triage
triage: boolean,
},
// Allow Auto Merge
allow_auto_merge: boolean | null,
// Allow Merge Commit
allow_merge_commit: boolean | null,
// Allow Rebase Merge
allow_rebase_merge: boolean | null,
// Allow Squash Merge
allow_squash_merge: boolean | null,
// Allow Update Branch
allow_update_branch: boolean | null,
// Clone Url
clone_url: string,
// Size
size: integer,
// Default Branch
default_branch: string,
// Git Commits Url
git_commits_url: string,
// Git Refs Url
git_refs_url: string,
// Git Url
git_url: string,
// Master Branch
master_branch: string | null,
// Visibility
visibility: string,
// Archived
archived?: boolean | null, // default: null
// Is Code Search Indexed
is_code_search_indexed?: boolean | null, // default: null
},
}>;
```

#### `get_repo_collaborator_permission` — Read

Return the collaborator permission level for a user on a repository.

```ts
get_repo_collaborator_permission(args: // get_repo_collaborator_permission_input
{
// Repository Full Name
//
// Repository in `owner/name` form, such as `octocat/Hello-World`. This maps to GitHub REST `owner` and `repo` path parameters: https://docs.github.com/en/rest/repos/repos#get-a-repository
repository_full_name: string,
// Username
//
// GitHub username to check against the repository.
username: string,
}): Promise<// get_repo_collaborator_permission_output
{
// RepoCollaboratorPermissionResponse
result: {
// Permission
//
// Repository permission level for the requested collaborator.
permission?: string | null, // default: null
},
}>;
```

#### `list_repositories` — Read

List repositories accessible to the authenticated user.

```ts
list_repositories(args: // list_repositories_input
{
// Page Size
//
// Maximum number of results to return.
page_size?: integer, // default: 20
// Page Offset
//
// Zero-based offset into the result set.
page_offset?: integer, // default: 0
// Owner
//
// Optional owner login to filter returned repositories.
owner?: string | null, // default: null
// Include Search Index Status
//
// Include code search index availability metadata for each repo.
include_search_index_status?: boolean, // default: false
}): Promise<// list_repositories_output
{
// ListRepositoriesResponse
result: {
// Repositories
//
// Repositories visible to the linked GitHub account.
repositories: { [key: string]: any }[],
},
}>;
```

#### `list_repositories_by_affiliation` — Read

List repositories accessible to the authenticated user filtered by affiliation.

```ts
list_repositories_by_affiliation(args: // list_repositories_by_affiliation_input
{
// Affiliation
//
// GitHub affiliation filter such as `owner`, `collaborator`, or `organization_member`.
affiliation: string,
// Page Size
//
// Maximum number of results to return.
page_size?: integer, // default: 100
// Page Offset
//
// Zero-based offset into the result set.
page_offset?: integer, // default: 0
}): Promise<// list_repositories_by_affiliation_output
{
// ListRepositoriesResponse
result: {
// Repositories
//
// Repositories visible to the linked GitHub account.
repositories: { [key: string]: any }[],
},
}>;
```

#### `list_repositories_by_installation` — Read

List repositories accessible to the authenticated user.

```ts
list_repositories_by_installation(args: // list_repositories_by_installation_input
{
// Installation Id
//
// GitHub App installation ID to filter by.
installation_id: integer,
// Page Size
//
// Maximum number of results to return.
page_size?: integer, // default: 20
// Page Offset
//
// Zero-based offset into the result set.
page_offset?: integer, // default: 0
}): Promise<// list_repositories_by_installation_output
{
// ListRepositoriesResponse
result: {
// Repositories
//
// Repositories visible to the linked GitHub account.
repositories: { [key: string]: any }[],
},
}>;
```

#### `search_installed_repositories_streaming` — Read

Search for a repository (not a file) by name or description. To search for a file, use `search`.

```ts
search_installed_repositories_streaming(args: // search_installed_repositories_streaming_input
{
// Query
//
// Search query string.
query: string,
// Limit
//
// Maximum number of results to return.
limit?: integer, // default: 10
// Next Token
//
// Opaque streaming cursor from a previous search.
next_token?: string | null, // default: null
// Option Enrich Code Search Index Availability
//
// Include search index availability metadata in the response.
option_enrich_code_search_index_availability?: boolean, // default: true
// Option Enrich Code Search Index Request Concurrency Limit
//
// Maximum concurrent requests when enriching search index availability.
option_enrich_code_search_index_request_concurrency_limit?: integer, // default: 10
}): Promise<// search_installed_repositories_streaming_output
{
// _StreamingRepositories
result: {
// Repositories
//
// Matching installed repositories.
repositories: Array<
// _DisplayedRepository
{
// Id
id: integer,
// Name
name: string,
// Repository Full Name
repository_full_name: string,
// Description
description?: string | null, // default: null
// Is Code Search Indexed
is_code_search_indexed?: boolean | null, // default: null
// GithubRepoOwner
owner: {
// Login
login: string,
// Id
id: integer,
// Type
type: string,
// Avatar Url
avatar_url: string,
// Url
url: string,
},
// Clone Url
clone_url: string,
// Default Branch
default_branch: string,
// Git Commits Url
git_commits_url: string,
// Git Refs Url
git_refs_url: string,
// Git Url
git_url: string,
// Visibility
visibility: string,
// Archived
archived?: boolean | null, // default: null
// Master Branch
master_branch: string | null,
// Allow Auto Merge
allow_auto_merge: boolean | null,
// Allow Merge Commit
allow_merge_commit: boolean | null,
// Allow Rebase Merge
allow_rebase_merge: boolean | null,
// Allow Squash Merge
allow_squash_merge: boolean | null,
// Allow Update Branch
allow_update_branch: boolean | null,
// Display Url
//
// Browser URL for the repository.
display_url: string,
// Display Title
//
// Repository name for display.
display_title: string,
}
>,
// Next Token
//
// Cursor for the next page, or null when complete.
next_token: string | null,
},
}>;
```

#### `search_installed_repositories_v2` — Read

Search repositories within the user's installations using GitHub search.

```ts
search_installed_repositories_v2(args: // search_installed_repositories_v2_input
{
// Query
//
// Search query string.
query: string,
// Limit
//
// Maximum number of results to return.
limit?: integer, // default: 10
// Installation Ids
//
// Optional GitHub App installation IDs to filter by.
installation_ids?: string[] | null, // default: null
// Page
//
// 1-based page number for pagination.
page?: integer, // default: 1
// Include Search Index Status
//
// Include code search index availability metadata for each repo.
include_search_index_status?: boolean, // default: false
// Include Archived
//
// Include archived repositories in paginated results.
include_archived?: boolean, // default: true
// Owner Prefix
//
// Also include repositories of installed owners starting with this prefix.
owner_prefix?: string, // default: ""
}): Promise<// search_installed_repositories_v2_output
{
// SearchRepositoriesResponse
result: {
// Archive Filter Applied
//
// Whether archived repositories were excluded before pagination.
archive_filter_applied?: boolean | null, // default: null
// Owner Prefix Applied
//
// Whether installed owner prefixes were considered before pagination.
owner_prefix_applied?: boolean | null, // default: null
// Repositories
//
// Repositories matching the GitHub search query.
repositories: { [key: string]: any }[],
},
}>;
```

#### `search_repositories` — Read

Search for a repository (not a file) by name or description. To search for a file, use `search`.

```ts
search_repositories(args: // search_repositories_input
{
// Query
//
// Search query string.
query: string,
// Per Page
//
// Maximum number of results to return.
per_page?: integer | null, // default: null
// Page
//
// 1-based page number for pagination.
page?: integer, // default: 1
// Org
//
// Optional GitHub organization to scope the search.
org?: string | null, // default: null
// Topn
//
// Alias for `per_page` used by some callers.
topn?: integer | null, // default: null
}): Promise<// search_repositories_output
{
// SearchRepositoriesResponse
result: {
// Archive Filter Applied
//
// Whether archived repositories were excluded before pagination.
archive_filter_applied?: boolean | null, // default: null
// Owner Prefix Applied
//
// Whether installed owner prefixes were considered before pagination.
owner_prefix_applied?: boolean | null, // default: null
// Repositories
//
// Repositories matching the GitHub search query.
repositories: { [key: string]: any }[],
},
}>;
```

## Runtime evidence and limitations

The current project has successfully used file creation and update, file retrieval, commit retrieval, and branch creation. File updates return commit and content SHAs; commit retrieval returns normalized metadata and diff rather than raw Git tree metadata. Branch search returned master before initialization. Other tool behavior remains schema-derived unless separately verified. No destructive tests were performed. The connector version is confirmed by the user-provided app details screenshot; the tool metadata itself does not expose a release version.

### Representative read-only checks (2026-12-17)

- All 89 unique inventory names matched the exposed tools; all are assigned exactly once in the matrix.
- `compare_commits`: develop versus RM-001 returned ahead 5, behind 0 and six changed paths at check time.
- `search_branches`: rm-001 returned the expected feature branch and opaque cursor MQ; continuation not tested.
- `list_pr_changed_filenames`: closed PR #1 returned three recorded paths, not the current branch diff.
- `search_prs`: repository-scoped closed search returned three results.
- `fetch`: contents/Docs at develop returned five entries; raw Git commit/ref reads supplied tree/head SHAs during synchronization.
- `fetch_file`: explicit branch reads retrieved roadmap, governance and research documents. Prior `get_pr_info` verified closed/unmerged PR state.
- Prior authorized repository work demonstrated atomic tree creation, commit creation and expected-head ref update. Stale-head rejection was not tested.

No new live mutations were performed for capability testing. Write contracts, permission failures, binary limits, search completeness, pagination continuation and concurrency rejection are not exhaustively tested. Carry these limits into RM-002 and later validation.
