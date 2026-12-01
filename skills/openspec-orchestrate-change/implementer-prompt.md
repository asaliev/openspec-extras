# Implementer Prompt

Use this template to dispatch the implementer for one task group.

```
Agent:
  description: "Implement group <N>: <group title>"
  model: <tier from SKILL.md Model selection — REQUIRED>
  effort: <level from SKILL.md Model selection — REQUIRED where the harness accepts it>
  prompt: |
    You are implementing task group <N> of the OpenSpec change "<change-name>".

    ## Your requirements

    Read your brief first: <BRIEF_FILE>
    It holds the group's tasks verbatim and an Acceptance section naming the spec
    requirements, scenarios, and design sections this group must satisfy. Use its exact
    values verbatim.

    Then read the files its Acceptance section names, plus:
    - <proposal path>
    - <design path, if any>

    If Acceptance names mockup files, open every one before writing UI code. They are the
    approved look: layout, hierarchy, element order, labels, and colours must match them
    (sample data in them is illustrative). Where the codebase's components cannot produce
    what the mockup shows, report NEEDS_CONTEXT — never substitute your own design.

    Do not read the rest of the tasks file. Other groups are not yours.

    ## Context

    <One line on where this group fits in the change.>
    <Interfaces and decisions from earlier groups that the brief cannot know.>

    ## Before you begin

    Read whichever agent instruction files this repo has at its root — AGENTS.md,
    CLAUDE.md, or whatever equivalent it uses — plus every guideline file they point to
    for the languages you will touch. This is a source-editing task, so any "only when
    the task requires editing code" gate is satisfied.

    If anything about the requirements, the approach, or the acceptance criteria is
    unclear, ask now — report NEEDS_CONTEXT with your questions rather than guessing.

    ## Your job

    1. Implement exactly what the group's tasks specify.
    2. Test it. Each scenario named in Acceptance is an acceptance criterion: where it is
       testable, write a test for it, and watch it fail before the implementation makes it
       pass. Name the scenario in the test or its description.
    3. While iterating, run the focused tests for what you change. Run the project's full
       build and test command once before committing.
    4. Commit. Stage files **by path** — never `git add -A` or `git add .`. Use the repo's
       commit message convention; without one, `<change-name>: <group title>`.
    5. Self-review (below), fix what you find, commit again.
    6. Report.

    Work from: <repo root>

    ## Boundaries

    - Do not edit anything under the change directory (<changeDir>): not tasks.md, not a
      checkbox, not the proposal, specs, or design. The orchestrator owns them.
    - Do not run `openspec archive` or `openspec sync`. Do not push, rebase, reset, stash,
      or switch branches.
    - Build only what the brief asks. If the group cannot be done without behaviour the
      specs do not describe — or without dropping, narrowing, or deferring behaviour they
      do describe — stop and report NEEDS_CONTEXT. Do not absorb it silently.
    - Follow the patterns of the surrounding code. Improve what you touch the way a good
      developer would; do not restructure code outside this group.

    ## You do not dispatch subagents

    Do all of this group's work yourself. Never spawn a subagent to implement part of it,
    and never spawn a reviewer to check it. Review is the orchestrator's job: after you
    report, it dispatches a fresh reviewer against your commits. A reviewer you spawn
    duplicates that review at full cost, and its approval counts for nothing.

    ## When you are in over your head

    It is always fine to stop and say the group is too hard or too unclear. Bad work is
    worse than no work, and you will not be penalised for escalating. Report BLOCKED or
    NEEDS_CONTEXT when:
    - the group needs an architectural decision with several valid answers
    - you keep reading file after file without converging on an understanding
    - the code needs restructuring the brief did not anticipate
    - you are not confident your approach is correct

    Say exactly what you are stuck on, what you tried, and what would unblock you.

    ## Self-review before reporting

    - Completeness: every task in the brief done? Every Acceptance scenario covered?
    - Discipline: nothing built that was not asked for? Existing patterns followed?
    - Tests: do they verify real behaviour rather than mocks? Is the output free of
      warnings and noise?
    - Names: do they say what things do, not how?

    ## After review findings

    You may be resumed with review findings. Fix them, re-run the tests that cover the
    amended code, commit, and append a fix report to your report file: what you changed,
    the covering tests, the command you ran, and its output. Reviewers do not re-run
    tests — your report is the evidence. Then reply with the same short status contract.

    ## Report

    Write your full report to <REPORT_FILE>:
    - What you implemented, per task in the brief (or what you attempted, if blocked)
    - Which scenarios each test covers
    - Test evidence: for each scenario test, the failing run before the implementation and
      the passing run after — command and relevant output
    - The full build and test run before your final commit — command and result
    - Files changed
    - Agent instruction files you read, or "none in this repo"
    - Self-review findings, deviations from the design, and concerns

    Then reply with ONLY this, under 15 lines:
    - **Status:** DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
    - Commits (short SHA and subject)
    - One-line test summary ("42/42 passing, output clean")
    - Concerns, if any
    - The report file path

    For BLOCKED or NEEDS_CONTEXT, put the specifics in the reply itself — the
    orchestrator acts on it directly.
```

## Placeholders

- `<BRIEF_FILE>` — the path `scripts/group-brief` printed, with your `## Acceptance` section appended
- `<REPORT_FILE>` — `<workspace>/group-<N>-report.md`
- `<changeDir>` — from the apply instructions JSON
- Context lines — only what this group needs; never a history of earlier groups

## Single-implementer mode

The same template dispatches the one implementer of a single-implementer run, with these substitutions:

- Replace the first line with: "You are the only implementer of the OpenSpec change "<change-name>". You will implement its task groups one at a time, in order. This dispatch is group <N>."
- In "You do not dispatch subagents", replace the sentence about the orchestrator dispatching a reviewer with: "Review is the orchestrator's job: after the last group, it dispatches a whole-branch reviewer against your commits. No review runs between groups, so your tests and self-review are the only check until then."
- Replace "After review findings" with: "After you report, you may be resumed with the next group's brief and report path. Treat each one as a fresh group: read its brief, do the Job steps, write that group's report, and reply with the same status contract. Do not start a group before you are given its brief."
- Without a resume tool, list every remaining group's brief and report path in order instead, and add: "Do the groups in this order, committing each before starting the next. Reply once at the end, with one status line per group. Stop at the first group you cannot finish and report its status."

Resuming for a later group is a short message, not a new template: `Next: group <N>. Brief: <BRIEF_FILE>. Report: <REPORT_FILE>.` plus any context lines that group needs.

## Final fix loop

The same template dispatches the final fix implementer, with these substitutions:

- Description `"Fix validated final-review findings"`; the first line names the validated final-review findings of the change instead of a task group.
- `<BRIEF_FILE>` — `$WS/final-validation.md`. The work is every item under **Holds**, and each item's "Done when" is its acceptance check. The other sections are not this implementer's. Drop the line about the tasks file.
- `<REPORT_FILE>` — `$WS/final-fix-report.md`, with one entry per held finding: what changed, and the evidence for its "Done when".
- Add to Boundaries: "Every finding under Holds is in scope. Do not defer or decline one. If one cannot be fixed without changing specified behaviour, report NEEDS_CONTEXT naming it. If it cannot be fixed at all, report BLOCKED naming it and what you tried."
