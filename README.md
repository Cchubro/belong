# belong

> **Merged into [packet-test](https://github.com/Cchubro/packet-test)** — claim + sandbox + result sealed in one proof packet (`packet-test prove`). This repo stays as the record of the standalone claim leg; new work lands there.

**Does this code belong in this project?**

AI writes a week of code in a day now. The bottleneck moved: PRs got bigger,
review queues got longer, and delivery speed barely moved. That's the
verification tax. AI review tools were supposed to pay it down, but their
comments are noisy — often fewer than half are useful — because they give
opinions. Opinions don't create trust. Evidence does.

`belong` is a verification tool specialized for AI-generated code. It doesn't
review like another model with taste. Every flag it raises carries mechanical
proof, or it doesn't exist.

## The mechanism

Code should ship with its own proof. The reviewer doesn't read the code;
the reviewer verifies the proof attached to it — the way a node verifies a
block's proof-of-work instead of trusting the miner.

- **The proof packet is the protocol.** Every check can seal its
  claim → evidence → verdict bundle together with the exact inputs
  that produced it — the diff itself and the ledger it was checked
  against — under a sha256 digest. The reviewer runs one command and
  the packet re-derives itself: digest recomputed, every evidence
  citation opened firsthand, counts and risk recomputed from the
  claims, and the whole check re-executed from the embedded inputs
  to confirm the verdicts reproduce. Edit a verdict and the digest
  breaks; re-seal it and the re-run disagrees. Generation is already
  free; verification has to approach free too, or the tax grows
  forever.
- **Project history is the ledger.** How this project writes code is recorded
  in its history. New code inconsistent with the ledger is mechanically
  detectable, like a double-spend against the chain. "Belongs or not" is
  ledger consistency, not taste.
- **Silence is scarcity.** The tool speaks only when it can prove; otherwise
  it is silent. Three evidence-backed flags beat fifty comments, and
  reviewers learn to trust the three. That is how the tax falls.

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

## The packet test

`belong` and [lie-detector](https://github.com/Cchubro/lie-detector) are
one line of work, the packet test: belong checks the code belongs in
this project, lie-detector checks the green check itself. Both seal
their verdict in a packet a reviewer re-runs instead of trusting.

## Install

One path, no clone:

```bash
uvx --from git+https://github.com/Cchubro/belong belong --help
```

## Use

Stdlib-only Python 3.12, read-only on your repo. From a checkout of
this repo (or swap `./belong` for the `uvx` line above):

```bash
# Scan a repo into its ledger (conventions + symbol index, all cited)
./belong scan <repo-path> --out knowledge.json --md knowledge.md

# Check a diff against the ledger, sealed as a proof packet
./belong check <repo-path> <diff-or-ref-range> --packet packet.json

# Verify the packet: digest + every citation + consistency + re-run
# from the embedded inputs. Exit 0 = the packet holds.
./belong verify packet.json <repo-path>

# Query the ledger directly
./belong exists knowledge.json <symbol> [symbol...]

# Tests
python3 -m unittest test_scanner test_checker test_boundary test_packet -v
```

`diff-or-ref-range`: a `.diff`/`.patch` file, `-` (stdin), a git ref
(that commit vs its parent), `A..B` / `A...B`, `WORKTREE`, or
`STAGED`. `belong check` exits 0 on silence, 1 on proven flags.
Without `--packet` it writes the bare bundle (`--out`/`--md`);
`belong verify` accepts that too, and says plainly what a bare
bundle cannot establish — no digest, no embedded inputs, so no
tamper evidence and no re-run. Details: `SCANNER.md`, `CHECKER.md`,
`BOUNDARY.md`.

## Status

Building in public, starting 2026-12-11. CLI first.

- [x] Repo scanner: extract conventions from code + git history into a
      queryable knowledge layer, every convention cited `file:line`
- [x] Diff checker: convention violations + invented-function detection
- [x] Boundary-test generation + runner, risk score, must-confirm output
- [x] Proof packet: bundle + embedded diff/ledger, digest-sealed,
      verified by re-running (`belong verify`)

## Why

The core unsolved problems of AI-written code are trust, verification,
project fit, and long-term quality. The coping strategy everywhere is the
same: treat AI as a fast assistant, keep humans on the critical path, review
harder. `belong` exists to make that review cheaper — AI-written code should
cost about as much to review as human-written code, with fewer silent
incidents slipping through.
