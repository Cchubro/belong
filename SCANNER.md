# belong — Day 1–2: repo scanner (run instructions + proof)

Public README: `README.md`. Rule: **evidence, not opinions** — every emitted convention,
utility, and idiom carries `file:line` citations. A claim with no citation
is not emitted; a weak pattern is reported as "no dominant convention".

## Run

```bash
./belong scan <repo-path> --out knowledge.json --md knowledge.md [--packet packet.json]
./belong exists knowledge.json carrier_rows parse_all_logs
./belong verify knowledge.json <repo-path> --sample 80
./belong verify packet.json <repo-path>   # packet: digest + all citations + re-run
python3 -m unittest test_scanner test_checker test_boundary test_packet -v
```

Stdlib only (Python 3.12). `belong` is the CLI entry point; `scanner.py` is the implementation (same subcommands).

## Protocol: the proof bundle

Code ships with its own proof; the reviewer verifies the proof, not the
code. Output schema `belong/proof-bundle/v1`: every emitted item is
**claim → evidence → verdict** (file:line citations + ledger entries +
verdict basis). Sealed with its inputs as a proof packet
(`--packet`, see `CHECKER.md`), it is re-runnable by the reviewer:
`belong verify` recomputes the digest, opens every citation, and
re-executes from the embedded inputs. JSON is the bundle; markdown
renders the same bundle. **Silence is scarcity:** candidates below the
evidence bar are not emitted at all — no low-confidence section — only
their count is reported, by gate. **History is the ledger:** each claim
cites decision commits touching its evidence where they exist, else
first appearance in history, labelled snapshot when the subject is one.

## What it extracts

- Naming conventions (functions/classes/module assignments/module files)
  with support/total/share, evidence, counterexamples; convention only at
  ≥3 supporting examples and ≥60% share.
- Shared utilities/wrappers: module-level symbols with *import-resolved*
  cross-file call sites. Name-only matching is deliberately not used — it
  made every `.strip()`/`.get()`/`.main()` a "utility". Wrappers of
  subprocess/os/shutil/network are tagged.
- Layering: internal import graph, cross-directory edges, mutual cycles;
  import kinds (stdlib/internal/third-party).
- Idioms: specific vs `Exception` vs bare except; print vs stderr vs
  logging; `sys.exit` vs `raise SystemExit`; argparse; `__main__`;
  `sys.path.insert`; subprocess.
- Test layout; git history (snapshot share, decision-keyword subjects —
  keyword-matched, not verified decisions).
- Symbol index with scope + citation; `exists` queries it. Absence is the
  Day 3–4 invented-function signal.

Exclusions (precision over coverage): nested git repos excluded and
reported (other people's code); fixture files never define conventions or
symbols; non-Python inventoried, not convention-mined, in v0.

## Proof run: a local tools tree (2026-12-11)

Artifacts: the local ledger files (JSON + Markdown).

- 740 files after exclusions (9 nested repos excluded, incl. 8.2G of
  `readings/` clones); Python 42 source / 20 test / 24 fixture; 2,225
  symbols; 0 parse errors.
- Conventions: functions snake_case 668/668, classes PascalCase 16/16,
  module assignments UPPER_SNAKE 393/397, module files snake_case 40/42.
- Shared engine named with evidence: `ops-readers/readers.py`
  (`resolve_log_files`, `read_log_section`, `carrier_rows`,
  `parse_replied`, `floors`, …) called from closeout-check,
  meta-sweep-hunt, smell-check. 37 utilities have non-test callers.
- Layering: 37 internal edges, 11 cross-directory, 1 mutual cycle
  (`body-gen/run_checks.py` ↔ `body-gen/sync_params.py`). Imports:
  369 stdlib / 37 internal / 2 third-party (pytest).
- Idioms: specific except 181 vs `except Exception` 17 vs bare 0; print
  238, stderr 90, logging 4; argparse 29; `sys.path.insert` 21.
- Tests: 20 files, all sibling-of-source; unittest 15, pytest 2.
- Claims: **52 proven, 116 suppressed** below the evidence bar
  (114 utilities with no non-test caller, 1 idiom with no dominant form,
  1 ledger-decision claim). Suppressed candidates are counted, never listed.
- Git ledger: 19 commits, 17 snapshot-style, 0 decision-keyword subjects —
  history establishes no convention by recorded decision, so claims cite
  first appearance in the ledger, labelled snapshot; 2 claims' evidence
  files are not in history yet and say so. The ledger-decision claim is
  suppressed, not dressed up.
- Duplicate names exist (`resolve_log_files` in ops-readers and
  source-miner, different signatures) — Day 3–4 detection must be
  module-qualified, not name-only.

## Self-check

- `verify` on tools/: **sample 80, hits 80, misses 0, hit rate 100%**;
  **verification cost 0.009–0.065s** for the sample check itself,
  ~0.3s wall including interpreter start. Re-verifying the proof is
  nearly free; that is the point.
- Negative: `exists parse_all_logs` → NOT FOUND in 2,225 symbols;
  `carrier_rows`/`resolve_log_files` resolve with citations.
- Unit tests 7/7, incl. name-collision regression.

## Cannot do yet

Diff checking landed Day 3–4 (`CHECKER.md`), boundary tests + risk score Day 5–7 (`BOUNDARY.md`);
Python-only deep analysis; dynamic imports/re-exports unresolved (false
negatives, never false claims); git decision commits are keyword matches;
naming is statistical, not semantic.
