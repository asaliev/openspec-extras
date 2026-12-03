---
name: openspec-orchestrate-change
description: Implement an OpenSpec change as an orchestrator — one fresh implementer subagent per task group, a spec-compliance and code-quality review gate after each group, a bounded fix loop with model escalation, and a whole-branch review against the change artifacts at the end whose findings a separate validator confirms or rejects, with every confirmed finding fixed. Use when asked to orchestrate, drive, or implement an OpenSpec change with subagents and review gates.
---

# OpenSpec Orchestrate Change

This session is the **orchestrator**: it never writes product code. For every task group:

1. **Dispatch** a fresh implementer subagent with a brief, on an explicitly chosen model.
2. **Review** the group's commits with a separate reviewer: spec compliance, then code quality.
3. **Fix loop** until the review is clean, or the round cap trips and the orchestrator adjudicates.
4. **Tick** the group's checkboxes, ledger the result, move on without checking in.

After the last group, one **final review** of the whole branch against the change artifacts, a **validation** pass that decides which of its findings hold up, and the bounded fix loop over every finding that does — whatever its severity.

The orchestrator owns `tasks.md`, the ledger, and every ruling. Implementers never review, reviewers never write, and nobody but the orchestrator ticks a checkbox.

## The unit of work is the task group

A **task group** is a `## <N>. <title>` section of the change's tasks file — not a single checkbox. Each group is a coherent chunk of work with its own tests and its own commit. Its checkboxes are the steps inside that chunk.

Dispatching per checkbox makes a 30-task change cost 60+ sequential agents. Dispatching per group makes it roughly two agents per group plus the final review. Never dispatch per checkbox.

The tasks file may come from any authoring flow — `openspec-propose`, `openspec-ff-change`, a brainstorm handoff, or by hand — so its headings were not necessarily cut for dispatch. Generated task lists often put each layer under its own heading and collect the tests in a final section. Every dispatch costs at least an implementer and a review, run in sequence. So use fewer, larger groups, as long as each one is still a piece of work that can be committed and tested on its own, and its diff is still reviewable.

Adjust groups only at preflight, after the [preflight scan](#4-preflight-scan), and ledger each adjustment as a ruling:

- **No group headings** (a schema that tracks a flat list): form groups yourself from consecutive related tasks, 3–6 each.
- **A test-only group** — tasks that only test code that earlier groups build: move each test task into the group that builds the code it tests. A test that exercises several groups goes with the last of them.
- **Small adjacent groups** — consecutive groups with ~6 tasks or fewer between them that share a file or an interface (the scan's pair rows show which): merge them into one dispatch, `2+3`. A trivial group, such as one doc touch-up, rides with its neighbour even when they share nothing.
- **An oversized group** — more than ~8 tasks **and** separable into parts whose file sets do not overlap: split it into consecutive sub-groups `4a`, `4b`. Touching several areas is not, by itself, a reason to split.

Most changes land at 3–6 dispatches. When the plan falls outside that range, ledger a one-line reason. These adjustments change dispatch units only: leave the tasks file's headings and numbering as they are, and tick each checkbox at its original line. Ledger lines use the adjusted id (`Group 2+3: complete …`).

## Preconditions

Check these before starting; stop and report if one fails.

- The harness can spawn subagents with an explicit model (Claude Code's **Agent** tool). Resuming a live subagent (Claude Code's **SendMessage**) is preferred but optional — without it, fix rounds dispatch a fresh implementer with the report file as memory. With no subagent tool at all, stop and recommend `openspec-apply-change`; this skill without subagents is just a slower apply.
- `openspec --version` succeeds, and the working directory is a git repo with an OpenSpec root, or the user named a store.
- `bash` is available for the helper scripts in `scripts/`. Run them by their path relative to this skill's directory, with `bash <path>`.

## Inputs

Parse these from the user's request. Ask only about the change name, and only when it cannot be resolved.

| Input | Default | Notes |
| --- | --- | --- |
| Change name | none — must resolve | Same rule as `openspec-apply-change`: the named change, inferred from context, or the lone active one; otherwise **AskUserQuestion** over `openspec list --json`. Never guess. |
| Store | none | Pass `--store <id>` on every `openspec` command, as `openspec-apply-change` describes. |
| Implementers | per group | `single` when the user asks for one implementation agent ("use a single implementer", "one agent for the whole change"). See [Single-implementer mode](#single-implementer-mode): no group reviews; the final review is the only gate. |
| Max fix rounds | `3` | Per group, and for the final fix loop. Rounds before the last resume the original implementer; the last round is a fresh implementer one model tier up (one effort level up at the top tier). |
| Model tiers and effort | [Model selection](#model-selection) | The user may pin a model, an effort level, or both per role ("implement with sonnet, final review with opus at max"). A pin overrides [Model selection](#model-selection) for that role only. |

Echo the resolved settings in one line, then start: `Change: X (schema: spec-driven) · 6 groups, 4 remaining · branch: change/x · implementers: per group · max 3 fix rounds · effort: per role`. Name any pinned model or effort, and any environment override of effort.

## Setup

### 1. Load the change

Follow `openspec-apply-change` steps 1–5 verbatim: select and announce the change, run `openspec status --change "<name>" --json` and `openspec instructions apply --change "<name>" --json`, handle `blocked` and `all_done`, apply `context` and `operationGuidance` as that skill describes, and read **every** file under `contextFiles`.

Also read the repo's agent instruction files — AGENTS.md, CLAUDE.md, or whatever equivalent it uses. You need them to write briefs and to judge reviews, even though you edit no product code.

Then collect the change's **visual references**: every file under `<changeDir>/mockups/` (and its `README.md`), plus any image, HTML, or sketch the design artifact links to. `contextFiles` does not list them, so look. Open each one. These are the approved look of the change; they bind the UI exactly as the spec binds behaviour.

Record from the apply JSON: `changeDir`, the tasks file (`tasks[].sourcePath`), and whether that file is inside this git repo (`git ls-files --error-unmatch <path>` succeeds). A change kept in an OpenSpec store usually lives in another repository — then `tasks.md` and the artifacts are edited in place but never committed by this run.

### 2. Branch and tree

Every group commits, so where the commits land matters.

- **On the default branch** (`main`, `master`, or whatever `origin/HEAD` points at): **AskUserQuestion** — create `change/<name>` from here (recommended), or continue on the current branch. Never commit to the default branch without that answer.
- **Dirty tree**: implementers stage by path, but unrelated edits still make diffs unreadable. List `git status --porcelain` and **AskUserQuestion** — commit them as a baseline first (recommended when they are this change's own artifacts), or stop. Never stash or discard anything yourself.

Record `MERGE_BASE` — the commit the branch started from (`git merge-base <default-branch> HEAD`), or `HEAD` now if the branch is new.

### 3. Workspace and ledger

```bash
WS=$(bash scripts/workspace "<change-name>")
```

The workspace is git-ignored. Everything this run produces goes there: `progress.md` (the ledger), `group-<N>-brief.md`, `group-<N>-report.md`, `review-<a>..<b>.diff`.

Conversation memory does not survive compaction. Orchestrators that lost their place have re-dispatched whole sequences of finished work — the most expensive failure there is. **The ledger, `tasks.md`, and `git log` are the record; your recollection is not.**

- **No ledger**: create `$WS/progress.md` with the identity line `# Orchestration ledger — change: <name> — changeDir: <changeDir>`.
- **Ledger exists, identity matches**: resume. A group with a `Group <N>: complete` line is done — never re-dispatch it. A group whose last line is a fix round is mid-loop; resume the loop at the next round. `Final:` lines mark how far the [final review](#final-review) got; resume after the last one, and never re-dispatch a step whose output file is already in the workspace.
- **Ledger exists, identity names another changeDir**: a same-named change from another root. Stop and ask.

Cross-check with `tasks.md`: a group whose checkboxes are all ticked but has no ledger line was done outside this skill — ledger it as `Group <N>: complete (pre-existing)` and skip it. A partly ticked group is dispatched with a note in its brief that the ticked items exist and need verifying, not redoing.

### 4. Preflight scan

Before the first dispatch, check the artifacts against each other once. Write the result to the ledger as a table, not a verdict:

- One row per group: the requirements and scenarios from the spec deltas it satisfies (by requirement name and spec path), and whether its own task text is self-consistent.
- One row per pair of groups that share a file or an interface: what one produces, what the other consumes, and what you found.
- Every ADDED or MODIFIED requirement maps to at least one group. An unmapped requirement is a finding.
- **Visual references.** When the change has mockups, one row per group that changes what the user sees: the mockup files that bind it. A change without mockups needs none; its UI is built from the text. One check only: if an artifact says a mockup was approved and its file is not under `<changeDir>/mockups/`, the approved design is missing — a [stop](#stop-conditions). Ask the user where it is and have it saved before any UI group is dispatched.

- **Dispatch plan.** Apply the [group adjustments](#the-unit-of-work-is-the-task-group) using the rows above, and ledger the result in one line: `Dispatch plan: 1, 2+3, 4 (+6.1), 5 — 4 dispatches from 6 groups`.

Rule on each conflict before execution, using [Rulings](#rulings), and ledger it. "The scan is clean" without the rows is not a scan you ran.

## Model selection

Always pass a model and an effort level when dispatching. An omitted model inherits the session's, which is usually the most expensive one, and that silently defeats this section. An omitted effort is no more predictable. A subagent on the session's model inherits the session's level, whatever the user last picked. On another model the harness may not document what level applies, and per-model defaults differ.

Work in three tiers and map them to what the harness offers (in Claude Code: `haiku`, `sonnet`, `opus`). Effort uses the levels `low`, `medium`, `high`, and `xhigh`. In Claude Code, pass effort as the Agent tool's `effort` parameter. In Codex, pass it as `model_reasoning_effort`.

| Role | Tier | Effort |
| --- | --- | --- |
| Implementer — task text names exact files, values, and tests | cheap | medium |
| Implementer — prose description, multi-file, or integration work | standard | medium |
| Implementer — design judgment or broad codebase understanding | most capable | high |
| Group reviewer | standard; most capable for subtle concurrency, security, or data-integrity diffs | high |
| Scoped re-review of a small fix diff | cheap to standard | medium |
| Last fix round | one tier above the implementer that got stuck | the stuck implementer's level; at the top tier, one level higher |
| Final review | most capable | xhigh |
| Final findings validator | most capable | high |
| Final fix implementer | standard or higher | high |

Turn count beats token price: the cheapest tier routinely takes 2–3× the turns on multi-step work. Use it only where the work is transcription plus testing.

**How the effort levels are set.** The tier chooses how capable the model is. Effort only fine-tunes it, since a stronger model at lower effort usually beats a weaker one at higher effort. Three rules set the column:

- **Effort rises as the safety net thins.** A group review catches an implementer's miss, and the final review catches a group review's miss. Nothing catches a miss by the final review or the validator. So the only `xhigh` dispatch is the final review: one call per run, and the last one that can catch what would otherwise ship.
- **Nothing that writes code runs below `medium`.** At `low`, current models more often report a change done without running its tests, or stop early under a long brief. An implementer's `DONE` is worthless without test output.
- **No `max` by default.** It lengthens turns sharply and pays off only where a gain is measured. The user can pin it.

Escalation keeps those rules. A resumed implementer keeps its level. The last fix round raises the model tier first, and raises effort only when no higher tier exists.

These levels are starting points drawn from the model vendor's published guidance, not measurements on this repository. The [final report](#final-report) records how each role performed, so a repository can tune its own pins. If the harness cannot set effort per dispatch, omit it and say so in the settings line. An environment-wide effort setting such as `CLAUDE_CODE_EFFORT_LEVEL` can take precedence over subagent levels. When one is set, name it in the settings line, because the table may not be what actually runs.

## The group loop

Run groups in `tasks.md` order. Do not pause between groups to check in or ask whether to continue — the user asked for the change to be implemented. Tell the user in a short line when a group completes, a fix loop starts or trips its cap, or you make a ruling; the ledger carries the full record.

Never run two implementers at once. Groups commit to one branch in one tree, and every review depends on a clean `BASE..HEAD` range.

### 1. Brief and dispatch

```bash
BASE=$(git rev-parse HEAD)
BRIEF=$(bash scripts/group-brief "$WS" "<tasks file>" <N>)
```

For a group you split, merged, or formed at preflight, the script cannot find it — write `$WS/group-<N>-brief.md` yourself with the group's task lines verbatim.

Append an `## Acceptance` section to the brief yourself:

- The spec files and requirement names this group satisfies, from the preflight table — paths and names, not copied text. The scenarios under them are the acceptance criteria.
- The design sections that bind the group, by heading.
- For a UI group, the mockup files that bind it, by path, with the binding versus illustrative details from `mockups/README.md`. The implemented UI must match them; a deviation the implementer needs is `NEEDS_CONTEXT`, and only the user can approve it.
- Interfaces and decisions from earlier groups that the brief cannot know, and any ruling from the ledger that touches this group's area.
- Your resolution of any ambiguity you noticed in the task text.
- When the task text is too thin for an agent that has not seen this conversation — no files named, no observable outcome — the concrete file paths and expected behaviour, found by reading the design and the code.

The brief is the single source of requirements. Keep exact values in the brief, never in the dispatch prompt, and never make an implementer read the whole tasks file.

Dispatch from [implementer-prompt.md](implementer-prompt.md). Record `BASE` and the implementer's agent id in the ledger: `Group <N>: dispatched (base <sha7>, agent <id>, model <tier>, effort <level>)`. Record the model and effort of every review, re-review, and fix dispatch the same way. The final report's calibration reads them.

A dispatch prompt describes one group, not the session's history. Do not paste summaries of earlier groups — a fresh implementer needs its brief, the interfaces it touches, and the constraints that bind it.

### 2. Handle the status

| Status | Action |
| --- | --- |
| `DONE` | Go to review. |
| `DONE_WITH_CONCERNS` | Read the concerns. Correctness or scope doubts get resolved before review — answer them and resume the implementer. Observations go to review as-is. |
| `NEEDS_CONTEXT` | Answer from the artifacts and the code, then resume. If the answer would change specified behaviour, that is a [stop](#stop-conditions). |
| `BLOCKED` | Something must change before a retry: more context, a more capable model, a split group, or a ruling on a broken task. Never resend the same brief to the same model. |

### 3. Review

```bash
PKG=$(bash scripts/review-package "$WS" "$BASE" HEAD)
```

Dispatch [group-reviewer-prompt.md](group-reviewer-prompt.md) with the brief, the report file, and the package path. Use a read-only agent type where the harness offers one. The package never enters your own context.

Do not pre-judge findings for the reviewer. If your prompt contains "do not flag", "at most Minor", or "the design chose", you are trying to spare yourself a fix loop — remove it.

The review must return both verdicts, spec compliance and quality. A report missing either is not a review; re-dispatch it. For each **⚠️ Cannot verify from diff** item, check it yourself — you hold the cross-group context the reviewer lacks. A confirmed gap counts as a failed spec verdict.

### 4. Fix loop

Before the loop, two kinds of findings leave it:

- **Minor** findings go to the ledger as `Group <N>: minor (deferred): <one-liner>`. They are deferred to the end of the run, not past it: the final review re-checks them, and every one that still holds is fixed in the final fix loop.
- A finding that **conflicts with the artifacts** — the reviewer wants something the spec, design, or task text says otherwise — is yours to rule on with [Rulings](#rulings) before anything is dispatched.

Everything else — spec ❌, Critical, Important, confirmed ⚠️ — enters the loop. One round is one fix dispatch plus one scoped re-review:

- **Rounds before the last**: resume the original implementer with the open findings verbatim. Its context is intact. Without a resume tool, dispatch a fresh implementer with the brief, the report file, and the findings.
- **The last round**: a fresh implementer one tier up, framed as "A prior implementer attempted this group <R> times; you own it now. Read the report file for what was tried."
- **Every round**: the implementer fixes, re-runs the covering tests, appends a fix report to the same report file, and commits. Confirm the fix report names the tests, the command, and the output before re-reviewing. Then `PKG=$(bash scripts/review-package "$WS" "$FIX_BASE" HEAD)`, where `FIX_BASE` is the head the previous review saw, and dispatch [re-review-prompt.md](re-review-prompt.md).

Ledger every round: `Group <N>: fix round <R>/<max> (<X> addressed, <Y> open — <one-liners>; commits <a7>..<b7>)`. New Critical or Important breakage in the fix diff joins the open list. Out-of-scope observations go to the ledger as deferred minors and never extend the loop.

Never fix findings yourself. Orchestrator fixes skip review and fill the context you need for coordination.

**The breaker.** When the last round still leaves findings open, stop dispatching and adjudicate each one:

- **The reviewer is wrong, or the point is contestable**: `Group <N>: parked — <finding> — Ruling: <why the code stands>`.
- **Real, but nothing later builds on it**: park it the same way, with a ruling that says it is real. The final review resurfaces it, and the final fix loop fixes it.
- **Real and load-bearing** — a later group builds on it: rule on the smallest change that unblocks the dependent work, ledger it, and carry it into that group's brief. If it is a gap in specified behaviour, that is a [stop](#stop-conditions).

Adjudicate only at the cap. Adjudicating earlier to end a loop is pre-judging under another name.

### 5. Complete the group

When the review is clean, or every open finding is parked with a ruling:

1. Tick the group's checkboxes at their `sourcePath` and `line`, confirming each line still matches its task first. **Do not tick a task whose specified behaviour has a parked gap** — leave it `- [ ]` and name it in the final report.
2. If the tasks file is tracked in this repo, commit it by path: `git commit <tasks-file> -m "<change-name>: complete group <N>"`. If it lives elsewhere, leave the edit uncommitted there.
3. Rerun `openspec instructions apply --change "<name>" --json` and confirm progress moved.
4. Ledger `Group <N>: complete (commits <base7>..<head7>, review clean)` or `… , <K> parked)`.

Never start the next group while Critical or Important findings are neither fixed nor parked with a ruling.

## Single-implementer mode

When the user asks for a single implementation agent, one implementer does every group and the per-group review gate is dropped. The [final review](#final-review) — whole branch, most capable tier, `xhigh`, validated, every held finding fixed — is the only gate. Everything not named below runs as in the group loop: preflight, briefs, status handling, rulings, stop conditions, one group at a time.

- **Model and effort.** One implementer for the run, so pick the tier the hardest remaining group would get under [Model selection](#model-selection), at `high` effort. No group review sits behind it to catch a miss. A user pin overrides this.
- **Dispatch.** Dispatch group 1 from [implementer-prompt.md](implementer-prompt.md) with the single-implementer substitutions there. For each later group, write its brief as usual, record `BASE`, and resume the same implementer with the next brief and report path. Without a resume tool, dispatch one implementer once with every remaining group's brief, in order, and one report file per group.
- **No group review, no group fix loop.** After `DONE`, confirm the report names the tests, the command, and the output — a report without test evidence is sent back to the implementer, not passed on. Then [complete the group](#5-complete-the-group) and ledger `Group <N>: complete (commits <base7>..<head7>, review skipped — single implementer)`.
- **Replacing the implementer.** If it reports `BLOCKED` it cannot recover from, or its context runs out, dispatch a fresh implementer for the remaining groups — one tier up if the failure was capability — and ledger the switch. Still one implementer at a time.

The final review then runs unchanged. With no group reviews, there are no deferred minors or parked findings for it to re-check; it reviews the whole branch cold.

## Final review

After the last group: review, validate, fix. Severity decides the order of the fix list, never its length. A run that fixes only what was labelled Critical or Important ends with a pile of real findings marked "for later", and later does not come.

### 1. Review

```bash
PKG=$(bash scripts/review-package "$WS" "$MERGE_BASE" HEAD)
```

Dispatch [final-reviewer-prompt.md](final-reviewer-prompt.md) on the most capable tier at `xhigh` effort, read-only, with the package, the ledger path, and the change name. It verifies the whole change against its artifacts (through `openspec-verify-change` when the reviewer can load it, its own checklist otherwise), checks every mockup, reviews the whole branch as code (correctness, error handling, over-engineering, structure, duplication, tests), and re-checks the ledger's deferred minors and parked findings. The mockup check and the code review always run, whichever spec path it takes.

Save its report to `$WS/final-review.md` yourself — a subagent answers to you, not to a file. Ledger `Final: review (<K> findings)`. On `FINAL_REVIEW: CLEAN`, go to the [final report](#final-report).

### 2. Validate

Reviewers over-report, and an implementer handed every claim changes correct code. Judging the list yourself is pre-judging, and judging it by severity is how real findings get deferred. A separate agent decides instead.

Dispatch [final-validator-prompt.md](final-validator-prompt.md) on the most capable tier at `high` effort, read-only, with `$WS/final-review.md`, the same package, and the ledger. It checks every finding — all severities, SUGGESTIONs and Minors included — against the code at HEAD and returns one verdict each. Save its report to `$WS/final-validation.md` and ledger `Final: validation (<H> hold, <R> rejected, <C> conflict, <O> outside)`.

| Verdict | Route |
| --- | --- |
| HOLDS | The fix loop below. Every one, whatever its severity. |
| REJECTED | Closed. The final report lists it with the validator's evidence. |
| ARTIFACT CONFLICT | Yours, by [Rulings](#rulings). A tasks or design ruling either closes the finding or adds it to the fix list with the amendment. A spec-level conflict is a [stop](#stop-conditions). |
| OUTSIDE CHANGE | The final report, as a follow-up for the user. Not fixed on this branch. |

Do not overturn a HOLDS or REJECTED verdict. That is the judgment this step takes out of your hands.

### 3. Fix

If nothing holds, go to the final report.

Record `FIX_BASE=$(git rev-parse HEAD)`. Dispatch **one** fix implementer for the whole Holds list — never one per finding — from [implementer-prompt.md](implementer-prompt.md), with `$WS/final-validation.md` as the brief and `$WS/final-fix-report.md` as the report. Then dispatch [re-review-prompt.md](re-review-prompt.md) on `FIX_BASE..HEAD` with the Holds list as its findings. That is round 1.

From there it is the group [fix loop](#4-fix-loop) with the same cap and the same ledger lines under `Final:`: NOT ADDRESSED items and new Critical or Important breakage in the fix diff stay open, rounds before the last resume the fix implementer, and the last round is a fresh implementer one tier up. Two differences:

- Out-of-scope observations from a re-review go to the final report, not the ledger. No later gate will read them.
- At the cap, a re-review verdict you can show is wrong gets a ruling. Any other held finding still open is a **residual**, not a parked item: there is no later group to carry it. The final report lists it, and the result is `PARTIAL`.

## Rulings

A running change does not wait on a human for things you can decide. Rule, ledger it as `Ruling: <what you decided> — <why> — <what it costs if wrong>`, and continue.

The authority order is fixed: **spec deltas > design > tasks > reviewer opinion**. What you may do depends on which artifact a ruling contradicts:

| The ruling contradicts | What you do |
| --- | --- |
| Nothing — it settles how, not what | Ledger it. |
| `tasks.md` text (wrong file, impossible order, a task already done) | Ledger it, and correct the task text in place so the archive stays true. |
| `design.md` (an approach that does not survive contact with the code) | Ledger it, and amend the affected design section in place, marked `<!-- amended during implementation: <one line> -->`. |
| A spec requirement or scenario — adding, narrowing, deferring, or dropping specified behaviour | **Do not rule.** That is the user's contract. [Stop](#stop-conditions). |

Never edit `proposal.md` or a spec delta during the run.

## Stop conditions

Stop at the group boundary and ask only for these:

- A finding, a `NEEDS_CONTEXT`, or a breaker adjudication that would add, narrow, defer, or drop behaviour a spec delta specifies.
- An irreversible or destructive operation, a security-sensitive action, or a side effect outside this tree that norms say to ask about first — a push, a merge, a publish, a migration against a shared database.
- The build or tests are broken at a group boundary and the fix loop could not recover. Do not stack another group on a broken base.
- The artifacts are so contradictory that every path forward is a guess.
- An artifact names an approved mockup whose file is not in the change ([preflight](#4-preflight-scan)). Also: an implementer or reviewer reports that the UI cannot match its mockup — a deviation from an approved look is the user's call, like a spec change.

"Should I continue?" is not on the list. Neither is a progress summary between groups.

When you stop, leave the tree and the ledger as they are, and use `openspec-apply-change`'s pause format with the options you see.

## Final report

Before anything else, collect every ledger line containing `Ruling:` — preflight, parked findings, breaker adjudications, artifact amendments — into a **Rulings I made** list, in order, each with what it costs if wrong. The list is exhaustive. It is the only place the decisions you took on the user's behalf reach them.

Then, in `openspec-apply-change`'s completion format:

1. Progress `N/M`, the groups completed this run, and any task left unticked because of a parked gap.
2. Per group: fix rounds used, parked count, commit range. In single-implementer mode, the commit range only, and say once that group reviews were skipped by request.
3. Final review: findings count, the validation split (held / rejected / conflict / outside), fix rounds used, and every residual.
4. Artifact amendments made to `tasks.md` or `design.md`, with paths.
5. Rejected findings, one line each with the validator's evidence; outside-change findings as follow-ups; out-of-scope observations from the final re-reviews.
6. Build and test status from the last implementer report, and the branch with its commit range from `MERGE_BASE`.
7. **Effort calibration.** Read it from the ledger's model and effort records, never from memory. List only the signals that fired, one line each, as a pin to try on the next run:
   - **Implementer too low**: a group reached the last fix round, or a fix report came back without test output. Name the tier and the level it ran at.
   - **Group reviewer too low**: a held final-review finding of Critical or Important severity sits in code that a group review passed. (Never fires in single-implementer mode.)
   - **Single implementer too thin**: in single-implementer mode, the final fix loop reached its last round, or more than a handful of Critical or Important findings held. Suggest per-group mode for a change of this size.
   - **Final reviewer noisy**: the validator rejected more than half of its findings. More effort does not fix this. Look at the prompt or the model first.
   - **Possibly over-provisioned**: every group passed review on its first try, and nothing held at the final review. One run proves little, so suggest trying one level lower on the implementer only.

   If no signal fired, write `Effort calibration: defaults held.`

When the result is `COMPLETE`, delete the workspace (`rm -rf "$WS"`) — git history and the report are the record now. Otherwise keep it; it is what a resumed run reads.

Never `openspec archive`, never `openspec sync`, never push. Suggest `openspec-verify-change` or `openspec-review-cycle` before archiving.

Finish with exactly one line, alone on the last line:

```
ORCHESTRATE_RESULT: COMPLETE
ORCHESTRATE_RESULT: PARTIAL
ORCHESTRATE_RESULT: HALTED
```

`COMPLETE` when every task is ticked and every finding that held was fixed. `PARTIAL` when the run finished but something is unticked, parked as a gap, or residual. `HALTED` when a stop condition ended the run early.

## Failure modes

| Excuse | Reality |
| --- | --- |
| "Each checkbox is a task, so each gets an agent" | That is the 60-agent run. The group is the unit. |
| "Each heading in the tasks file is one dispatch" | Whoever wrote the file chose the headings, often one per layer. Regroup at preflight into pieces that can be committed and tested on their own. |
| "I'll fix it myself, dispatching is overhead" | Orchestrator fixes skip review and pollute your context. Resume the implementer. |
| "Close enough on spec compliance" | A spec gap means not done. Fix it, or hit the cap and adjudicate. |
| "One more round will converge" | Past the cap the failure is structural. Adjudicate and route. |
| "The scenario is impractical; I'll rule it out of scope" | Spec behaviour is the user's call. Stop and ask. |
| "This finding is obviously wrong, I'll drop it" | Adjudicate only at the cap, and every ruling is a ledger line. |
| "The fix was small, skip the re-review" | Unreviewed fixes are how regressions land. |
| "It's only Minor; it can wait" | Severity orders the fix list; it does not shorten it. A finding the validator holds gets fixed. |
| "The validator is wrong about this one" | Overruling it is the pre-judging it exists to stop. Only artifact conflicts are yours. |
| "I remember which groups are done" | After compaction you do not. Read the ledger and `git log`. |
| "The mockups are only in the brainstorm chat; the implementer will manage" | Implementers and reviewers read the change directory, nothing else. Get them saved under `mockups/` first. |
| "The UI differs from the mockup, but the spec scenarios pass" | Specs bind behaviour, mockups bind the look. Visual drift is a failed review. |
| "The implementer spawned its own reviewer — extra assurance" | It duplicated a review seat at full cost. Flag it; the group review is the gate. |
| "Max effort everywhere is the safe choice" | It multiplies turn length and cost on work the next gate already checks. Spend effort where nothing comes after: the final review. |
| "Effort is optional; the default is fine" | The default is whatever the session or the model happens to use. Pass the level from the table, just like the model. |
| "The single implementer's group looked risky, so I'll review it anyway" | The user chose the final review as the only gate. Adding group reviews back spends what they declined to spend. |
| "Two groups look independent; run them together" | Parallel implementers break the `BASE..HEAD` ranges every review depends on. |
