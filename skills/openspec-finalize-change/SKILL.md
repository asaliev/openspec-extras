---
name: openspec-finalize-change
description: Finalize an implemented OpenSpec change - commit the remaining work, sync and archive the change and commit the specs (in the spec store or in this repo), then deliver the branch - push and open a pull request when the repo has a GitHub remote, or merge into the default branch when it has no remote. Use when the user says finalize, wrap up, ship, close out, "open the PR" or "merge it" for a change, or asks to commit, archive and deliver together, even when they name only one of those steps for a change that is ready.
argument-hint: "[change-name]"
---

# OpenSpec Finalize Change

Run four steps in order: prepare, commit the work, sync and archive the specs, deliver. Each step changes shared state
(commits, a pushed branch, a pull request, a merge into the default branch), so stop at the first failure and report
it. Never continue past a failed step.

Invoking this skill is the user's request to commit, and to push and open the PR or merge into the default branch, for
this one change. It authorizes nothing else: no force push, no amend of a pushed commit, no `reset`, no rebase, no
stash, no branch deletion, no unrelated files.

The repo's own agent instruction files (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` or the equivalent) add to these
steps and win where they are stricter. Read them before step 1.

## 0. Prepare

1. **Select the change.**
   - Use the argument if the user gave one.
   - Otherwise run `openspec list --json` and read `changes`. If exactly one change is active, use it.
   - If more than one is active, propose one and ask with **AskUserQuestion**, the proposal first and marked
     "(Recommended)". Propose the change whose name appears in the current branch name (`change/<name>`,
     `feature/<name>`, `claude/<name>-<suffix>`, ...); if none matches, the most recent `lastModified`.
   - If none is active, stop and say so.
   - Announce: "Using change: `<name>`".
2. **Find where specs live.** In the same `openspec list --json` output, read `root`:
   - `root.store_id` set → a store is used. Pass `--store <id>` to every OpenSpec command. The spec repo is
     `git -C "<root.path>" rev-parse --show-toplevel`.
   - No store → specs live under this repo's `openspec/`.
3. **Resolve the repo layout.**
   - Default branch: the target of `git symbolic-ref --short refs/remotes/origin/HEAD` without `origin/`; else `main`
     or `master`, whichever exists; else ask.
   - Delivery mode, from `git remote -v`:
     - `origin` on GitHub (and `gh auth status` succeeds) → **pull request**.
     - No remote at all → **local merge**.
     - Anything else (a non-GitHub `origin`, `gh` not authenticated, remotes but no `origin`) → **push only**: push the
       branch and report; open no PR.
   - Worktrees: `git worktree list --porcelain`. Note whether this checkout is a linked worktree and which worktree, if
     any, has the default branch checked out.
4. **Read the conventions.** Commit style comes from the repo, never from this skill:
   - Commit rules in the agent instruction files, if any.
   - `git log --format='%s%n%b' -20 <default-branch>` for examples, including earlier archive and merge commits.
   - With a store, `git -C <spec repo> log --format='%s' -10` for the spec repo's own style.

   Copy what the history shows: prefix, type, scope, emoji, case, ticket ids, body or no body. Add none of these when
   the history does not use them. If the history has no consistent pattern, write a plain lower-case summary with no
   prefix.
5. **Check the trees.** Read `git status --short` on this repo and, with a store, on the spec repo. Note changes that
   are not part of this change; never stage them. If you cannot tell whether a file belongs to the change, ask.
6. **Check the branch.**
   - On a branch other than the default → use it.
   - On the default branch with the change's work still uncommitted → create a branch first. Name it after the
     repo's branch names (`git branch -a`), for example `feature/<change>`; when no pattern is clear, use
     `change/<change>`, the name `openspec-orchestrate-change` uses.
   - On the default branch with the change's work already committed there → in **local merge** mode there is nothing
     to merge: commit the specs (step 2) on the default branch and skip step 3. In the other modes stop and ask; this
     skill never pushes the default branch.

## 1. Commit the work

1. **Verify** the tree, unless verification already passed on the current `HEAD` and tree in this session, or the
   `openspec-orchestrate-change` ledger (`.openspec-extras/orchestrate/<change>/progress.md` and its final reports)
   shows a passing build and test run at the current `HEAD`. Run the build and test sequence from the agent instruction
   files, in their order. If they name none, use the project's standard build and test commands and say which you
   chose. Stop on a failure.
2. If the repo keeps a graphify graph (`graphify-out/graph.json` exists) and code changed since its last update, run
   `graphify update .`. Stage tracked `graphify-out/` files with the commit; leave ignored ones alone.
3. Stage named paths only: `git add -- <path> ...`. Never `git add -A` or `git add .` without a pathspec. Never stage
   `.env` files, credentials, tokens, keys or anything the repo keeps out of git.
4. Commit in the repo's style from step 0.4. Take the title from the change's purpose in `proposal.md`. If the history
   uses commit bodies, add 2-4 lines on what changed and why.
5. If nothing is left to commit (the work is already committed, as after `openspec-orchestrate-change`), say so and
   continue.

## 2. Sync, archive and commit the specs

1. Run the `openspec-archive-change` skill for the selected change, with `--store <id>` when a store is used. Choose
   "Sync now" when it asks; sync before archive. If it stops on a blocking condition, stop here.
2. Commit the result. Check `git status --short` first and stage only what the sync and archive wrote: the main spec
   files they created, changed or deleted, the removal of the active change directory, and the archive target if git
   tracks it. Some repos ignore `openspec/changes/archive/`; then the commit holds only the specs and the removal.
   Other active changes are other work: never stage them.
   - **Store used** → commit in the spec repo (`git -C <spec repo> ...`) in the spec repo's style. Do not push the spec
     repo.
   - **No store** → a second, separate commit on this branch with only those `openspec/` paths, in this repo's style
     for archive commits (for example `<change>: archive; specs synced (<capabilities>)` or
     `docs(openspec): sync and archive <change>`, whichever the history shows).

## 3. Deliver

Write a summary once, from the archived change's `proposal.md`, `design.md` and `tasks.md`. Facts only:

```markdown
## Why
<the problem, from proposal.md; include the observed incident if there is one>

## What
- <behaviour change, one bullet each; name events, options, settings and endpoints exactly>
- Docs: <READMEs, runbooks, example configs touched>

OpenSpec change: `<change>`.

## Verification
- <each command run and its result, from this session or the orchestrate ledger only>
- Tests: <the behaviours the new tests pin>

## Configuration
<keys added, changed or removed, with env var names; or "No key added or changed.">
```

Report only verification that ran. If a command did not run, say so. Do not invent facts. Drop a section the change
does not touch, except Verification.

### Pull request mode

1. Push: `git push -u origin <branch>`. Never force push. If the push is rejected, stop and report.
2. If a PR already exists for the branch (`gh pr view --json url`), report its URL and stop; the push updated it.
3. Otherwise write the summary to a file in the scratchpad and run
   `gh pr create --base <default-branch> --title "<the step 1 commit title>" --body-file <file>`. Use a different base
   only when the user named one.

### Push only mode

Push as in pull request mode, step 1. Report the branch and remote, and that no PR was opened and why.

### Local merge mode

1. Choose where to merge:
   - The default branch is checked out in a worktree (often the main checkout while you work in a linked worktree) →
     merge there with `git -C <that worktree> ...`.
   - It is checked out nowhere → `git switch <default-branch>` in this checkout.
2. The target worktree must have no staged or modified tracked files. If it has any, stop and report them; do not
   stash, commit or discard them.
3. Merge: `git merge --no-ff <branch>` with a message in the repo's style for merge commits (for example
   `<change>: merge <branch> (<one-line summary of the behaviour change>)`). Put the summary in the message body only
   if the repo's merge commits carry bodies.
4. On a conflict, run `git merge --abort`, report the conflicting files, and stop. Do not resolve conflicts here.
5. If the default branch had commits the change branch did not, say that the merged result was not built or tested.
6. Keep the change branch. Do not push anything.

## Report

One short block:

- the work commit (hash and title), or "already committed"
- the spec commit (hash and repo), and the archive path
- delivery: the PR URL, the pushed branch, or the merge commit (hash and target branch)
- verification: what ran and its result, or why it did not run
- any file left unstaged, with the reason
