# belong

**Does this code belong in this project?**

AI writes a week of code in a day now. The bottleneck moved: PRs got bigger,
review queues got longer, and delivery speed barely moved. That's the
verification tax. AI review tools were supposed to pay it down, but their
comments are noisy — often fewer than half are useful — because they give
opinions. Opinions don't create trust. Evidence does.

`belong` is a verification tool specialized for AI-generated code. It doesn't
review like another model with taste. Every flag it raises carries mechanical
proof, or it doesn't exist.

## What it checks

Point it at a repo and a diff. You get exactly three things:

1. **Convention violations, with historical evidence.** Code that doesn't look
   like this project wrote it: invented utility functions that don't exist in
   the repo, internal wrappers bypassed, naming and layering that break the
   patterns the codebase actually uses. Each violation cites the convention's
   source — the existing implementation at `file:line`, the commit that
   established it.
2. **Generated boundary tests, run.** For the changed hunks, tests for the
   boundary conditions the code claims to handle — generated, executed, and
   reported as proven or unproven claims. Unproven claims are the points a
   human must confirm.
3. **A risk score and at most five must-confirm points.** No suggestion pile.
   The score derives from the evidence above, never from a model's gut feeling.

Silence is a valid output. "Nothing proven wrong, N claims proven" is a
complete review.

## The precision contract

A flag without evidence does not ship. If fewer than 80% of flags turn out
to be worth acting on, the tool is noise like the rest and doesn't deserve
your review queue. That number gets measured in public, starting with my
own codebase — I run it on my own tools first, and every catch (and miss)
is on the record.

## Status

Building in public, starting 2026-12-11. CLI first.

- [ ] Repo scanner: extract conventions from code + git history into a
      queryable knowledge layer, every convention cited `file:line`
- [ ] Diff checker: convention violations + invented-function detection
- [ ] Boundary-test generation + runner, risk score, must-confirm output

## Why

The core unsolved problems of AI-written code are trust, verification,
project fit, and long-term quality. The coping strategy everywhere is the
same: treat AI as a fast assistant, keep humans on the critical path, review
harder. `belong` exists to make that review cheaper — AI-written code should
cost about as much to review as human-written code, with fewer silent
incidents slipping through.
