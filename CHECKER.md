# belong — Day 3–4: diff checker (run instructions + proof)

Spec: `SPEC.md`. Scanner: `SCANNER.md`. Rule: **code ships with its own
proof** — every flag is claim → evidence → verdict with evidence on both
sides (diff hunk file:line + ledger file:line/commit). No evidence, no
flag; candidates below the bar are suppressed and only counted. Silence
is a complete output: "nothing proven wrong, N claims proven".

## Run

```bash
./belong check <repo-path> <diff-or-ref-range> [--knowledge knowledge.json] [--out bundle.json] [--md bundle.md]
python3 -m unittest test_checker test_scanner -v
```

`diff-or-ref-range`: a `.diff`/`.patch` file, `-` (stdin), a git ref
(that commit vs its parent), `A..B` / `A...B`, `WORKTREE` (git diff
HEAD), or `STAGED`. Exit 0 = silence, 1 = proven flags, 2 = usage.
Stdlib only (Python 3.12). `checker.py` is the implementation; without
`--knowledge` it scans the repo first. Read-only on the repo.

## What it flags (mechanical only)

- **invented_function** — added call/import of a symbol absent from the
  ledger's symbol index, not defined/bound in the changed file, not a
  builtin; module-qualified form (`mod.func()`, `from mod import func`)
  resolved per-module, counting re-exported imports as present.
- **missing_import** — added bare call to a symbol that exists in the
  ledger in another module but is neither defined nor imported here.
- **bypassed_wrapper** — added definition duplicating/re-implementing a
  proven shared utility (signatures compared; differing signatures are
  reported as a name collision, not reimplementation), or a direct
  primitive call (`subprocess.`/`os.`/…) in a file that already imports
  a proven utility wrapping that exact primitive.
- **naming_break / layering_break / idiom_break** — added def/class/
  module assignment, import closing a mutual cycle, test file in
  `tests/`, or bare `except:` against a proven convention at ≥90%
  share. Weaker conventions suppress, never flag. Naming conventions
  were mined from source files, so they bind source files only (test
  files follow the framework's names — `setUp` is not a break).

Risk derives from bundle completeness only:
`risk = 1 − proven/(proven + flags + unproven)`, undefined (null) when
the diff has no mechanically checkable claims. Must-confirm points
(≤5 shown, total reported) are the unproven items: non-Python files,
unparseable post-images, dynamic dispatch. They are not flags.

## Proof run: real diffs from `~/workspace/tools/` (2026-12-11)

Ledger: `knowledge-tools.json` (52 proven claims, 2,225 symbols).
Artifacts: `check-04a8bca4a.json`, `check-a28494816.json`,
`check-dccdd5408.json`, `check-worktree.json` (+ `.md`).

- `04a8bca4a` (question-mark fix, 11 files): **silence** — nothing
  proven wrong, 63 claims proven, 55 suppressed, risk 0.087, 8.5s.
  This is the required clean-diff negative.
- `a28494816` (daily snapshot): 1 flag, 101 proven, 96 suppressed,
  risk 0.114 — `resolve_log_files` defined in source-miner duplicates
  the name of the proven ops-readers utility (17 call sites, 5 files);
  signatures differ (`path` vs `root, datestr, kind`), reported as a
  name collision. Verified firsthand: both definitions read.
- `WORKTREE` (92 files, +7,477/−1,751): 1 flag, 724 proven, 902
  suppressed, risk 0.067, 6.0s — function-local import of
  `sync_params` in `body-gen/run_checks.py:178` closes the mutual
  cycle with `sync_params.py` (which imports `run_checks` at its
  line 153). Verified firsthand: both import sites read.
- `dccdd5408` (shell script only): silence, 0 proven, risk null
  (nothing mechanically checkable), 1 must-confirm.

First WORKTREE run produced 5 flags; firsthand verification killed 4
(unittest `setUp`/`tearDown` naming ×2, re-exported `cc.date` ×2).
Both gates fixed and regression-tested; re-run gives the 1 true flag
above. Precision story, honestly: 1/5 before the fix, 2/2 flags
verified true after it (sample = all flags from the real diffs above;
flag evidence citations 4/4 hit, re-verified in 0.065s).

Unit tests: 15/15 (`test_checker` 8 + `test_scanner` 7), no pytest.

## Cannot do yet

Boundary-test generation landed Day 5–7 (`BOUNDARY.md`); Python-only deep analysis
(non-Python changes are must-confirm, never silently passed);
attribute calls on non-internal objects are suppressed, not resolved
(888 of the WORKTREE suppressions — the honest cost of silence);
ledger is the current tree, so checking an old diff against today's
symbols is conservative (fewer invented-function flags, never false
ones); dynamic dispatch (`getattr`/`eval`) is must-confirm.
