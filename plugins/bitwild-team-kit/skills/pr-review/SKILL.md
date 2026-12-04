---
name: pr-review
description: Use when asked to review a pull request, branch, or diff for merge readiness, or to check fixes from an earlier such review. Grades correctness, security, solution fit, slop and leftovers, simplification, and tests A-F on the first review and gives a merge verdict. Not for auditing a whole project or folder, triaging comments alone (use pr-comments), or writing fixes.
---

# PR review

Answer one question: **is this change safe to merge?** Report only; change nothing.
Record two goals, each with the file or issue where it is written: the project's goal and this work's goal. Raise a missing goal as the first finding.

## Scope

The work goal sets the **scope**: the behavior that the plan or issue asks this change to deliver. Take it from the linked plan or issue, or from the first commit message when the PR body was rewritten. A review request can widen the scope only when it quotes the owner's decision to widen it. Checks that a request adds beyond that scope produce follow-ups.

Label every kept item with one tier:

- **In-scope defect.** The changed behavior gives a wrong result for a case the scope covers, or the change breaks behavior that worked before, a safety rule, or a locked decision. Only in-scope defects grade D or F and block merge.
- **Follow-up.** Everything outside the scope: hardening the plan did not ask for, such as more entry points, inputs, races, or failure modes; problems the change inherits in code it does not touch; and risks with no reproduction. Follow-ups go on the follow-up list and never move a letter.
- **Nit.** Minor in-scope residue. A nit grades B at most.

When the scope itself looks too narrow, for example the same bug through an entry point the plan does not name, raise it once under Solution fit as a question for the owner. It stays a follow-up until the owner widens the scope.

## Review count and fix checks

- **One review.** Use for a one-area change without schema, security, data-loss, or visible behavior changes, for tests or docs only, or for pure code deletion that preserves behavior. Verify fixes directly from their delta without a second review.
- **Up to two reviews.** For all other changes, use the full first review and one check-only second round if there are fixes. Sensitive changes, including credentials, sign-in, data deletion or writes, and safety rules, use this count even when small. Name the safety invariants in round one and check those affected by the fixes.

Round one covers the entire diff and records its findings. Keep any builder fix brief to those findings. When checking fixes, skip the first-review steps below. Pin both heads and read only the earlier findings and the delta since the reviewed snapshot. If either input is missing, ask for it and mark the verdict incomplete. Mark each finding **fixed**, **partly fixed**, or **not fixed** with evidence. Admit a new finding only when the delta caused an in-scope defect, broke a safety rule, or broke a locked rule. Those findings are blockers. Record other new observations as follow-ups.

Report the updated verdict with both heads, the earlier findings' statuses, new blockers, and one follow-up list. Carry forward the earlier coverage and note gaps. There is no third round, whoever asks for one. Only blockers and pure deletions are eligible for pre-merge fixes after the fix check. After the last review, put deferred non-blockers, including remaining reuse and simplification findings, on the follow-up list. Recompute the grades and verdict without those findings so they no longer block merge. The owner settles disagreements. Verify final fixes directly.

## 1. Pin

Name the PR at its head SHA (or `base...HEAD` at immutable SHAs) and record both sourced goals. For a merged PR, label the verdict **retrospective** and note it if the merge tree differs from the head. The file diff sets the snapshot, not the commit list. Note whether the change claims a fix or a speedup (a docs correction saying a step was wrong counts); that claim triggers the proof step in Tests & proof.

Done when the snapshot, both goals, and the scope are written down.

## 2. Gather

Collect the three-dot diff, changed-file list, PR description, check-runs on the pinned SHA, and review threads and top-level comments. Comments and threads are leads to confirm or reject, never findings on their own.

Done when every reviewer's evidence is in hand.

## 3. Review in parallel

Spawn one reviewer per check in a single wave, each with the snapshot, both goals, the scope, its brief from [checks.md](references/checks.md), and the grading rules below. Reviewers change nothing in the target; a scratch clone and build are fine. With one reviewer, run each check as its own pass and say so. Across the five checks, cover reuse, simplicity, and correctness for each added or changed unit, including tests and docs. Trace applicable failure paths and their proof. Cite `path:line` for findings and summarize coverage at the end.

The five checks:

1. **Correctness & security**
2. **Solution fit**
3. **Slop & leftovers**
4. **Simplification**
5. **Tests & proof**

Done when each check has returned a letter with items, or a named gap.

## 4. Judge

Try to disprove each item, your own included, before keeping it; agreement between reviewers proves nothing. Give each finding **one owner**: the check named for the artifact it touches (a stale doc goes under Slop & leftovers). An open thread that still applies to the pinned SHA becomes an item under its owner. Give each kept item its scope tier. Re-letter a check after disproof or a move to follow-up, and say why.

Done when every check has a final letter, N/A, or Incomplete, and every kept item has a tier, `file:line`, evidence, and the smallest fix.

## Grading

- **A** clean · **B** minor residue · **C** worth planning, no demonstrated break
- **D** a demonstrated in-scope defect (a reader following the code or doc literally, as written, gets a wrong result; it is C when a reasonable reading avoids it or it rests on an unstated assumption), wrong-shape fix, unjustified test weakening, leftover that must not ship, or a demonstrated in-scope reuse or simplification finding to fix in this change
- **F** severe or clustered breaks: exploitable hole, data loss, a claimed fix that fails proof, the named issue left unsolved

A check's letter is its worst in-scope defect or nit. Narrowing or worsening an existing gap counts as introduced. Follow-ups never move a letter. On a docs-only change, checks still get letters. **N/A** means the check truly has nothing to look at; **Incomplete** means it could not finish. Neither is a letter.

**Verdict:** **SAFE TO MERGE** when every graded check is A-C (N/A doesn't block); **NOT SAFE** on any D or F; **INCOMPLETE** when any check is incomplete and none is D or F.

## Report

```
PR <n> @ <sha> — <work goal and source>
Project goal: <goal and source>
Verdict: SAFE TO MERGE | NOT SAFE | INCOMPLETE  [retrospective]

| Check | Grade | Why |
|---|---|---|
| Correctness & security | B | ... |
| ... |

Findings
- [Check · D · in-scope defect] path:line — what breaks, for whom. Evidence: ... Fix: ...
- [Check · B · nit] path:line — ...

Follow-ups (outside the scope; never block)
- path:line — what it is and why it is outside the scope, or none

Coverage: snapshot, checks run sequentially or in parallel, paths not read.
```

Fixes, comments, pushes, and merges happen only when separately asked for.
