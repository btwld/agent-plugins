# PR review checks

Each reviewer owns one check, stays inside the pinned snapshot, and returns one letter, its items with their scope tiers, and what it could not read. Report what lies outside the scope as follow-ups.

## Correctness & security

Trace changed behavior through its callers and across module and package boundaries, not just the edited file. Cover the cases that the scope covers and that the changed code owns: empty, invalid, failure, retry, ordering, concurrency, cleanup, authorization. Other entry points and stronger guarantees than the plan asks for are follow-ups. Hunt swallowed errors, success-shaped fallbacks, and updates that can leave state half-done. For each suspected defect, give the smallest input or sequence that breaks it; when it depends on code across a boundary you can read, read that code first. An unproven race or hole is a question, not a defect.

Security: secrets, injection, path traversal, unsafe deserialization, insecure defaults, gates the change slips past. Also count breaks to other people's local setup: renamed env vars, new manual install steps, changed ports.

## Solution fit

Grade the change against both goals from Pin. Does it solve the person's problem at its **root cause**, in the layer that should own it? Check which existing feature, component, or pattern already covers the need and cite its location. Check the design against recorded decisions and required behavior even when its tests pass. A wrong approach lands here even when the code is tidy.

## Slop & leftovers

What a careful engineer would not ship: dead or speculative code, commented-out blocks, comment walls that restate the code, defensive guards against states the types or callers rule out, single-use abstractions, symbols or flags that don't exist (also a correctness defect if executed), legacy aliases or shims with no compatibility promise. Leftovers: plan files, walkthroughs, debug dumps, scratch scripts, backups, absolute local paths, docs or specs the change made stale. Check build globs, tests, and repo conventions before calling a file unused. "An AI wrote this" is not a finding; cite the snippet and its cost.

## Simplification

Read the diff through the `code-simplifier` lens without editing: the smallest change that removes a layer, flag, branch, or indirection while keeping outputs, errors, and ordering. Include loose types and leaky module boundaries, and independent work done one step at a time for no reason. Behavior-preserving improvements only; a reachable invalid state belongs to Correctness.

## Tests & proof

Read changed and nearby tests through the `test-audit` lens: if the code broke in the obvious way, would a test fail? Classify each changed expectation as an intended contract update or an unjustified weakening. Read check-runs on the pinned SHA, ignoring the legacy combined status when check-runs exist; a failing required check is an item, and a check that predates the change is an inherited note.

**Proof**, only when the change claims a fix or a speedup: restate the claim as condition, metric, threshold; run the same command on the base and on the head, as the `verify` skill does, and compare the raw output. When no code changed, one run on the head is enough. A claim with no command can be proved with a minimal scratch test. Holds → no item. Fails → D or F. Can't run → Incomplete. A passing unit suite does not prove a user-visible or measured claim.
