# belong — Day 5–7: boundary-test generation (run instructions + proof)

Scanner: `SCANNER.md`. Checker: `CHECKER.md`. Rule:
**code ships with its own proof** — boundary claims are a section of
the same proof bundle (`belong/proof-bundle/v1`, kind=check), in
claim → evidence → verdict form, re-runnable by re-running the check.
A generated test that cannot run is **unproven, never a flag**.

## Run

```bash
./belong check <repo-path> <diff-or-ref-range> [--knowledge knowledge.json] \
    [--out bundle.json] [--md bundle.md] [--packet packet.json] [--no-boundary]
python3 -m unittest test_scanner test_checker test_boundary test_packet -v
```

Boundary probing is on by default inside `belong check`;
`--no-boundary` reproduces the Day 3–4 bundle. Stdlib only
(Python 3.12). `boundary.py` is the implementation. Read-only on the
repo: the checked code is never imported.

## What it does

- **Changed hunks only.** Module-level functions whose body intersects
  added lines. Unchanged functions, test files, and parameter-less
  functions are not probed (counted as suppressed where applicable).
- **Probes per parameter**, type inferred mechanically (annotation >
  default > body evidence such as comparisons, `len()`, `.strip()`,
  iteration > name hint; no evidence and no hint = suppressed, never
  guessed): empty / `None` / zero / negative / large, plus
  **off-by-one edges** (`N-1, N, N+1`) from numeric and `len()`
  comparisons in the hunk. At most 8 probes per function, 25 changed
  functions per diff; overflow is one unproven must-confirm entry,
  never silently dropped.
- **Execution by extraction, not import.** The changed function, its
  pure same-file helpers, liftable module constants (literals,
  `re.compile` of safe patterns, comprehensions over safe constants,
  `"|".join(CONST)`, `set("...".split())`), and safe stdlib imports
  are lifted from the post-image and run in an isolated subprocess
  (fresh globals and a 1s timer per probe, temp cwd, minimal env).
  Module-level side effects in the checked code cannot run.
- **Baseline first.** A non-boundary call must return before any
  boundary outcome counts; if no baseline construction returns, the
  function is unproven as a whole. This is what makes a guard flag
  credible and a wrong type guess harmless.
- **Three verdicts, precision first:**
  - *proven* — boundary input executes cleanly (returns, or raises
    `ValueError` as deliberate validation), or an explicit guard's
    stated outcome (`if x is None: return …`, `if n < 0: raise
    ValueError`) is confirmed by execution. The recorded call +
    outcome is the evidence.
  - *unproven* — cannot run in isolation (I/O, subprocess, network,
    dynamic dispatch, unknown free names, cross-module helpers),
    baseline failure, timeout, or a generic boundary crash with no
    guard stating intent. A function may legitimately require
    non-empty input, so a crash alone proves nothing. Unproven
    claims become must-confirm points (≤5 shown, total reported),
    aggregated one entry per function.
  - *proven_violation* (`boundary_violation`, the only boundary
    flag) — an explicit guard states an outcome, the baseline call
    returns, and execution at the guard's boundary contradicts it.
- **Risk stays bundle-completeness-derived**, now over all claims:
  `risk = 1 − proven/(proven + flags + unproven)`, boundary proven
  and unproven included, must-confirm display still capped at 5.
  Examining more claims can raise the score when some come back
  unproven; that is the completeness accounting working, not a
  regression.

Mutation testing is v1+, out of scope.

## Proof run: real diffs from a local tools tree (2026-12-11)

Ledger: the local claim ledger. Artifacts: `boundary-04a8bca4a.json`,
`boundary-a28494816.json`, `boundary-dccdd5408.json`,
`boundary-WORKTREE.json` (+ `.md` each).

- `04a8bca4a`: silence, 84 claims proven, risk 0.125, ~11–14s check under load
  (boundary section ~2s). Boundary: **35 proven, 6 unproven, 0
  violations across 7 changed functions**. Same-condition
  `--no-boundary` run: 49 proven, risk 0.109 — boundary adds 35
  proven and 6 unproven claims; risk rises because unproven claims
  now count in the denominator.
- `a28494816`: 1 flag (the Day 3–4 name-collision flag, unchanged),
  95 proven, risk 0.152, ~15–17s (boundary ~2s). Boundary: **22
  proven, 4 unproven, 0 violations across 6 changed functions**,
  including 1 proven guard claim.
- `WORKTREE`: 1 flag (the Day 3–4 import-cycle flag, unchanged),
  746 proven, risk 0.082, ~9–10s (boundary ~2.4s). Boundary: **22
  proven, 15 unproven, 0 violations across 17 changed functions**
  (11 more changed functions suppressed: 3 parameter-less, 8 with no
  inferable parameter type).
- `dccdd5408` (shell script only): silence, 0 proven, risk null,
  boundary section empty — no Python functions changed, nothing
  invented to fill the section.

Checker-side proven counts differ from the Day 3–4 artifacts (e.g.
49 vs 63 checker-side proven on `04a8bca4a`): the checker reads the
current tree for its import graph and module namespaces, and the
tree has moved since those artifacts were written. The
same-condition comparison is the `--no-boundary` run above, not the
old artifact. Boundary claims are computed from the diff post-image.

**Negative, on real diffs:** boundary claims correctly come back
unproven rather than flagged — e.g. on `a28494816` a changed
function that resolves log paths through the filesystem and a
changed runner that calls into another module both report
"cannot run in isolation … confirm by hand" with no boundary flag,
and `None` probes that raise `AttributeError` on text functions
with no `None` guard are unproven must-confirm points, not flags.
Synthetic negatives in `test_boundary.py` pin the same contract
(empty-list crash, I/O function, timeout: all unproven, no flag),
plus the positive flag case (guard contradicted by execution).

**Firsthand verification:** every eval-able boundary claim call from
the `04a8bca4a` + `a28494816` bundles was re-run by importing the
post-image modules directly (a different path from extraction) and
comparing outcomes: **sample 53, hits 53, misses 0, hit rate 100%**
(11 large-input calls skipped as truncated in the recorded call
string), 6.4s under load including imports. Evidence citations
across all three non-empty bundles: **87/87 hit** the cited
post-image line exactly.

Unit tests: **25/25** (`test_boundary` 10 + `test_checker` 8 +
`test_scanner` 7), no pytest.

## Cannot do yet

Python-only; module-level functions only (methods, nested functions,
async, and variadic parameters are not probed); cross-module helpers
are not extracted, so functions calling into sibling modules are
unproven; type inference is mechanical, so a parameter with no
annotation, default, body evidence, or name hint is suppressed;
generic probes record behaviour, they do not judge correctness —
only an explicit guard states intent strongly enough to flag;
large-input probes are capped (1,000-char strings, 100-item lists,
10⁶ integers) with a 1s per-probe timer, so performance cliffs
beyond that are unproven, not measured.
