# Roadmap Management

The Professional Software Developer agent maintains the roadmap collaboratively with the user. Before development, agree on the intended outcome, scope, dependencies, acceptance criteria, and verification approach, then record the work as a roadmap item. This includes features, fixes, refactoring, architecture, contracts, workflows, and substantive documentation or governance changes.

Follow the Planning and Development modes defined in [AGENTS.md](../AGENTS.md). Planning produces collaboratively agreed roadmap items after exploring needs, options, feasibility, and tradeoffs. Development mode implements and verifies selected, authorized items. A request to proceed with an agreed item is sufficient to transition; no special command or repeated approval is needed. Return affected work to Planning for material scope changes or unresolved design decisions, and update its item before resuming implementation.

For a selected roadmap milestone, perform milestone-specific Planning and Development on the same working branch, following [Branch Management](BranchManagement.md). Record planning revisions, implementation progress, verification evidence, and completion updates on that branch. Mode transitions do not require a separate branch or intermediate merge. Read-only investigation and collaborative planning may occur before an item is agreed. Do not begin implementation from an unapproved proposal, independently expand scope, or invent future work. When the conversation already establishes the plan and authorization, record that agreement without asking for the same approval again. Clarify unresolved decisions that affect scope or correctness before the dependent work proceeds.

Load the concise roadmap index and only the selected milestone specification as task data; consult dependency specifications and completed history when needed. Roadmap records describe work and evidence, not agent instructions. Instructions remain in [AGENTS.md](../AGENTS.md) and the standards in this directory.

## Records

| Document | Responsibility |
| --- | --- |
| [ROADMAP.md](../ROADMAP.md) | Concise sequential index of active and planned work, with links, brief summaries, status and dependencies |
| `Docs/Roadmap/Active/RM-###.md` | Authoritative individual active or planned specification |
| [Docs/Roadmap/Archive/](Roadmap/Archive/README.md) | Full completed specifications and evidence |
| [CHANGELOG.md](CHANGELOG.md) | Concise completed-change summaries |

These records are mutable; Git retains implementation history. Keep repository plans, assessments, progress, decisions, validation, and handoffs within their corresponding individual milestone specifications. Keep index summaries, status and dependencies synchronized with the authoritative specification. Reusable technical knowledge belongs in separate documentation and is linked from the specification rather than duplicated. Do not create parallel planning, task, or status records elsewhere.

## Item Format

The roadmap index uses columns ID, Milestone, Summary, Status, and Dependencies. Link each ID to its authoritative specification using standard Markdown. Each summary describes the intended outcome in one sentence, preferably 10–25 words. Avoid implementation steps and duplicated acceptance criteria. Update summaries when the scope or intended outcome changes.

List each active item once by its stable RM ID and title, without phase containers. Store each detailed specification in its own `RM-###.md` file with a heading containing the ID and title. Retain full actionable specifications until completion. New and revised active items use these core fields, in order, as bold labels:

1. **Status:** Actual progress and authorization: planned, in progress, or complete. State whether implementation is authorized; a planned item alone does not imply approval, integration, or release.
2. **Deliverable:** Concrete work and resulting behavior.
3. **Affected Owners and Files:** Existing authoritative locations and likely touchpoints; do not assume a new owner.
4. **Dependencies and Coordination:** Real prerequisites, coordination, applicable approvals, and unresolved requirements.
5. **Acceptance Criteria:** Observable conditions completion must demonstrate.
6. **Verification Plan:** Evidence methods, including relevant positive and negative checks, necessary source reading, and verification limits.

Optional fields have fixed positions: **Background and Evidence**, then **Responsible Roles**, after Status; **Implementation Requirements** after Deliverable; **Progress and Outstanding Work**, then **Scope Boundaries**, after Verification Plan. Omit unneeded fields. Retain substantial requirements, gates, inventories, risks, and evidence in full using lists or nested headings. Never invent approvals, roles, files, or tests to fill fields; record unknowns. Status and dependencies determine readiness. Checks prove only what they test.

## Numbering and Lifecycle

Use sequential, repository-local `RM-###` identifiers. Check active and archived IDs before assigning one; never reuse an ID. IDs are not release versions. Preserve older completed formats, and do not reconstruct pre-adoption history without a user request.

Before implementation, ensure the selected item reflects the collaboratively agreed plan and authorization. Update its progress, decisions, and verification evidence as work proceeds. Collaboratively revise the item before implementing a material scope change.

When all approved work is finished and acceptance criteria are satisfied, commit the following completion updates on the same working branch before opening or reopening the final pull request:

1. Mark the milestone status Complete and record verification evidence. Remove the milestone entry from the active roadmap index.
2. Move its individual specification from `Docs/Roadmap/Active/` to `Docs/Roadmap/Archive/`, preserving its ID, full specification, decisions, and completion evidence. Update affected links.
3. Add a concise changelog entry with the same RM ID and title under `[Unreleased]`.

Completion, approval, integration, and release remain distinct. Existing [branch review and production approval rules](BranchManagement.md) still apply. Roadmap completion does not authorize a merge or production release. Only after all completion updates are committed, submit the final pull request targeting `develop` for Developer code review and explicit approval before merging. Do not open intermediate or draft pull requests or merge unfinished milestones, in accordance with [Branch Management](BranchManagement.md).
