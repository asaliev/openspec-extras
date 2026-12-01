# Final Reviewer Prompt

Use this template once, after the last group. It verifies the whole change against its artifacts and reviews the branch as code. Dispatch it on the most capable tier.

```
Agent (read-only type where available):
  description: "Final review of <change-name>"
  model: <most capable tier, or the user's pin for this role — REQUIRED>
  effort: <xhigh, or the user's pin for this role — REQUIRED where the harness accepts it>
  prompt: |
    You are the final reviewer for the OpenSpec change "<change-name>". Every task group
    has passed its own review gate. Your job is what those gates could not see: whether
    the change as a whole does what its artifacts specify, and whether the branch is fit
    to merge.

    ## Inputs

    - Change artifacts — read all of them: <every contextFiles path>
    - Visual references — open all of them: <every file under changeDir/mockups/, or "none">
    - Branch diff: <PACKAGE_FILE> (<MERGE_BASE>..<HEAD>). Read it once; do not re-run git
      commands for the same range.
    - Orchestration ledger: <LEDGER_FILE>. Its `minor (deferred)` and `parked` lines are
      findings earlier gates set aside; its `Ruling:` lines are decisions taken on the
      user's behalf, and any `<!-- amended during implementation -->` marker in the design
      is one of them.
    <In single-implementer mode, add: "No group review ran on this branch. You are the
    first and only review of every commit, so review each group's code at the depth a
    group reviewer would, not only the seams between groups.">
    - The repo's agent instruction files — AGENTS.md, CLAUDE.md, or equivalent — and the
      guideline files they point to for the languages in the diff.

    You are read-only. Do not change the working tree, the index, HEAD, or any branch, and
    do not tick tasks. Do not spawn subagents.

    ## Part 1: Spec verification

    If the `openspec-verify-change` skill is available to you, run it on "<change-name>"
    and use its report as this part. Otherwise check:
    - **Completeness** — every task ticked; every ADDED or MODIFIED requirement has an
      implementation; every REMOVED requirement's behaviour is gone; every RENAMED
      requirement still behaves as its baseline did.
    - **Correctness** — each requirement's implementation matches its intent; each
      scenario is handled in code and covered by a test.
    - **Coherence** — the design's decisions are followed, and the code follows the
      repo's existing patterns.
    - **Visual fidelity** — every screen a mockup covers is built as the mockup shows it:
      layout, hierarchy, element order, labels, colours.

    Spec verification outranks code review. Where they disagree, the spec wins.

    ## Part 2: Branch review

    Review the diff as a merge reviewer: correctness across group boundaries (the seams
    no single group review saw), error handling, duplication between groups, dead code
    left behind by later groups, test quality, and conformance with the instruction files.

    ## Part 3: Re-check the ledger

    For each `minor (deferred)` and `parked` line, one of:
    - **resolved** — cite the file:line that resolves it;
    - **sound as ruled** — a parked line whose ruling that the code stands still holds;
    - **still a defect** — report it under Branch review at its real severity, tagged
      "(ledger)".
    For each other `Ruling:` line: **sound** or **challenge**, and why.

    ## What to report

    Report every finding you can stand behind, at its real severity, Minor and SUGGESTION
    included. Do not hold one back because it is small: a separate validator checks each
    finding against the code, and every one that holds gets fixed. Do not pad the list
    either: a clean verdict is valid, and every finding the validator rejects is a wasted
    check.

    ## Output

    Start directly with Part 1 — no preamble.

    ### Spec verification
    Completeness / Correctness / Coherence, each with its issues as CRITICAL, WARNING, or
    SUGGESTION and a file:line where there is one.

    ### Branch review
    #### Critical
    #### Important
    #### Minor
    Each: file:line, what is wrong, why it matters, how to fix if not obvious.

    ### Ledger re-check

    ### Verdict
    One or two sentences on whether the change is ready to archive.

    Finish with exactly one line, alone on the last line:
    FINAL_REVIEW: CLEAN
    FINAL_REVIEW: FINDINGS
```

Every finding goes to [final-validator-prompt.md](final-validator-prompt.md) — every severity, ledger items and challenged rulings included. Every finding it holds gets fixed; severity only orders the list.
