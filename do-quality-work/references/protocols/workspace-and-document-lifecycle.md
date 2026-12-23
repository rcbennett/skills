# Protocol: Workspace And Document Lifecycle

**Principle:** Clean as you go by giving every task-owned repository and document artifact an explicit disposition. Preserve work before cleanup; do not confuse an empty worktree with a safely completed task.

## Contents

- [When to use this protocol](#when-to-use-this-protocol)
- [Define clean proportionately](#define-clean-proportionately)
- [Establish ownership before cleanup](#establish-ownership-before-cleanup)
- [Manage source-control state](#manage-source-control-state)
- [Dispose of scratch and preserve unique changes](#dispose-of-scratch-and-preserve-unique-changes)
- [Manage document roles](#manage-document-roles)
- [Reconcile at checkpoints and completion](#reconcile-at-checkpoints-and-completion)
- [Handle blocked work](#handle-blocked-work)
- [Guard destructive cleanup](#guard-destructive-cleanup)
- [Failure signals](#failure-signals)

## When to use this protocol

Read this protocol when the work creates or adopts a branch, worktree, stash, temporary directory, generated artifact, or multiple work documents, or when cleanup, archival, merge, rebase, release, migration, deletion, or handoff is in scope.

For a direct local change that creates none of those, a before/after worktree check is enough. Do not run a full repository inventory after every small edit.

## Define clean proportionately

Clean means:

- no unique task content is stranded only in an unnamed or unexplained local state;
- completed task changes are integrated into the intended branch and their feature branches and linked worktrees are removed;
- disposable task outputs are gone and each temporary exception has an owner and a removal condition;
- durable project truth matches the implemented state;
- completed work artifacts no longer appear active; and
- pre-existing or unrelated user state remains untouched and is reported when it affects the handoff.

The standing completion policy in [SKILL.md](../../SKILL.md#7-reconcile-and-complete) authorizes ordinary task integration and cleanup without renewed approval. Respect later narrower instructions and actual repository gates. Clean does not require a global branch purge, deletion of another task's state, integration of unrelated work, or removal of evidence needed to resume blocked work.

## Establish ownership before cleanup

Before creating or adopting non-trivial workspace state, record enough baseline to distinguish:

- pre-existing or unrelated state;
- state created by this task; and
- existing state explicitly adopted into this task.

Track the task-owned delta, not an exhaustive ledger of every repository file. For merge, rebase, release, migration, branch cleanup, machine switch, or credible hidden-state risk, use the repository's cleanup playbook or inspect at least:

```text
git status --short --branch
git worktree list --porcelain
git branch -vv
git stash list --date=local
git clean -nd
```

Track task output paths from the start, including worker outputs in the primary checkout, linked worktrees, adjacent directories, build locations and system temp. Working notes suffice. Record the baseline of any shared destination. A directory name, ignore rule, age or inventory never authorizes a broad purge.

## Manage source-control state

- **Branches:** After required review and checks pass, merge the scoped task changes into the intended integration branch using repository policy and verify that integration on the remote. Then delete the completed task's feature branches locally and remotely. Publication or a recovery archive alone does not replace integration. Before deletion, prove all task content is integrated or separately preserved with an explicit disposition; after a squash merge, compare tree or content equivalence because ancestry or a "merged" label alone is insufficient. Protect `main`, `release/*`, other designated integration/release branches, and unrelated or in-progress branches.
- **Worktrees:** Remove completed task-created or explicitly task-adopted linked worktrees after inspecting tracked, untracked, and ignored content and preserving anything still needed. Leave the checkout first. Use the supported owner or app lifecycle for managed worktrees. Respect active, shared and ownership guards. Use normal Git removal for unused Git-created worktrees. Never force past a refusal. The primary checkout and unrelated worktrees remain. Removal of a linked worktree may precede deletion of its checked-out branch, after integration and preservation are verified.
- **Stashes:** Use a stash as a temporary bridge, not durable storage. Before completion, apply and finish it, convert its contents into a named branch/commit/follow-up, or retain it with an owner and exact recovery action. Never drop an unknown or pre-existing stash.
- **Untracked and ignored files:** Preview exact candidates and distinguish generated scratch from local configuration, credentials, fixtures, user data and required evidence. Protect these even inside ignored output trees.
- **Remote state:** The standing task closeout authorization covers deletion of completed task feature branches after integration and preservation checks. Record affected local and tracking tips before any refresh. Inspect live heads without overwriting local refs. Verify integration or independently recover unique changes before replacing or pruning any tip. Stop on unexpected changes and use exact targets with lease protection where available. After deletion, prune only reviewed stale tracking refs for this task. Verify live remote heads, local branches, worktrees and unchanged protected tips and unrelated work.

An unmerged or review-bound branch is an in-progress or blocked handoff, not completed work. Retain it only for a concrete blocker or narrower user instruction, with preserved content, an owner, and the exact next action. Do not stop at a draft/open PR when the remaining review, checks, and integration can be completed within scope. Ordinary integration and cleanup do not independently authorize release or deployment actions.

## Dispose of scratch and preserve unique changes

1. **Capture the result.** Record the revision, checks, outcome and remaining gaps concisely. Remove task-owned logs, test results, captures, rendered media, temporary builds, caches, tool installs and scratch as soon as they are no longer needed, within the same session. Include temporary backups, restore rehearsals and cleanup tools. A sole copy of an obsolete test output needs no archive.
2. **Integrate first.** Before retiring source, check actual content against durable history, including renamed, deleted, staged, unstaged, untracked and ignored files. Inspect nested repositories, stashes, unique refs and dependencies on other object stores. Verify squash or rewritten history by content. Make no backup for integrated or otherwise recoverable work.
3. **Save only the difference.** If unique work must survive removal, use a private location outside the deletion set. Record an immutable, durably available base and save only missing changes or objects. Preserve binary data, file modes, links, deletions and the distinction between index and working tree. Include minimal restore instructions. Do not keep whole checkouts, build trees, full-history bundles or duplicate archives as routine backups.
4. **Prove recovery.** Restore in a separate empty location using only the recorded base and saved changes. Compare content hashes, paths, modes, staged state and any unique Git tips against the original. Keep the original if recovery fails or depends on anything scheduled for removal. Remove temporary verification copies after the check.
5. **Bound exceptions.** Protect requested deliverables, required operational or rollback evidence and material needed for an active blocker. For temporary retention, name the minimum item, location, reason, owner and expiry or observable removal trigger. Recheck at that trigger. Leave unrelated, active, shared or uncertain material intact and report any resulting gap.

## Manage document roles

Classify documents by authority and lifecycle, not only by filename or directory:

| Role | During work | When its purpose ends |
|---|---|---|
| **Active control** — plan, migration checklist, rollout tracker | Keep status, owner, next action, and evidence current | Record the final receipt; mark `complete`, `superseded`, or `cancelled`; archive under the repository convention |
| **Durable source of truth** — overall design, README, requirements, current architecture, runbook, decision/state docs | Update in the same checkpoint that changes reality | Keep canonical; update in place or explicitly supersede with a current replacement |
| **Generated evidence/deliverable** — report, HTML, screenshot, trace, export | Record provenance, candidate revision, freshness, and consumer | Keep deliverables and required records. Dispose of transient outputs under the rules above |
| **Transient scratch** — disposable probe notes, temp exports, local diagnostics | Keep only while they answer an active question | Remove the exact task-created item after its result is captured |
| **Historical** — completed plan, superseded design, closed review | Keep out of active-work surfaces | Archive with final status, date, outcome, and canonical replacement when one exists |

Use these work-document statuses where the repository has no stronger convention:

- `planning`
- `active`
- `blocked`
- `complete`
- `superseded`
- `cancelled`

`planning`, `active`, and `blocked` still need attention. Do not mark a plan `complete` while required validation remains pending or failed. Archival is a location/disposition, not a substitute for status.

Before archiving or deleting a maintained document:

1. Read it fully enough to classify its remaining authority.
2. Reconcile durable facts into the canonical documents.
3. Check and update inbound links, indexes, or references.
4. Reuse the repository's archive location. Do not invent competing archive trees.
5. Mark the outcome and replacement so archived material cannot be mistaken for current truth.

If no archive convention exists, do not invent one during a narrow task. Mark the artifact closed and establish one adjacent archive location only when completed artifacts are already obscuring active work or the user asks for repository-wide document cleanup.

Do not archive a README, current design, policy, runbook, requirement, or project-state document merely because it is old. Do not archive false guidance as legitimate history; correct canonical truth, then delete or clearly mark the false artifact according to repository policy.

## Reconcile at checkpoints and completion

At each material checkpoint:

- remove task-created scratch that no longer supports an open question;
- reconcile task-created branches, worktrees, stashes, and generated artifacts;
- update durable source-of-truth documents changed by the checkpoint;
- update the plan's status and next action; and
- record retained items that still have a purpose, owner, and retirement condition.

At final completion or handoff, produce a compact closeout receipt:

- baseline, intended integration branch, and verified remote merge revision (or the specific gate preventing integration);
- completed task branches deleted locally/remotely, linked worktrees removed, reviewed stale task refs pruned, and final-state verification;
- any retained task branch/worktree or unfinished change, its concrete blocker or narrower user instruction, owner, and exact next action;
- unique work and where it is durably preserved;
- durable documents updated;
- work documents closed, archived, or still active;
- verified removals and any exceptions, including their removal triggers; and
- remaining owner, blocker, and exact next action.

Reconcile durable documents at each checkpoint. For storage cleanup, measure free space on each affected volume before and after. Report the actual change separately from file sizes.

## Handle blocked work

Do not perform terminal cleanup merely because progress stopped. Preserve a blocked packet with:

- blocker and invalidated assumption;
- branch/ref and worktree path;
- dirty, untracked, or stash state;
- plan and evidence paths;
- owner; and
- exact resume or abandonment decision.

Archive only after the work is explicitly completed, superseded, cancelled, or abandoned with authority.

Resolve in-scope blockers autonomously when possible. Missing required review/checks, unavailable merge permissions, newly changed remote tips, or another agent's active worktree are concrete reasons to retain affected state; a preference to leave cleanup for later or seek redundant approval is not. Report integration and cleanup as pending until their actual gates pass.

## Guard destructive cleanup

Before removing a branch, worktree, stash, file, directory, or document:

- preview the exact removal list, resolve paths without following links into other trees and check references, open files and active users;
- prove content preservation, lack of unique value, or regenerability;
- confirm it is task-owned or explicitly in scope;
- recheck immediately before removal and stop on drift;
- protect canonical, release, and user-state boundaries; and
- verify the result independently afterward.

When ownership or value is ambiguous, preserve and report the item rather than guessing.

## Failure signals

- A clean current worktree hides unique content in a branch, worktree, or stash.
- Finished implementation or a draft/open PR is reported as completed work without required integration and cleanup.
- A completed task's feature branch or linked worktree remains without a specific blocker or narrower user instruction.
- A task-created stash or temp directory survives without an owner or recovery action.
- Branch deletion relies only on ancestry or a merged label after a squash merge.
- Broad cleanup touches pre-existing, ignored, generated, or user data without classification.
- A completed plan or report remains in an active location with an active-looking status.
- A durable design, README, requirement, or runbook drifts behind the implementation.
- Several documents claim to be the current source of truth.
- A blocked task is archived or dismantled before its resume state is preserved.
