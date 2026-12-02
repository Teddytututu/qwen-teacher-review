# P318 portable checks

The current repository runs these preserved checks through `python verify.py --out /tmp/review-checks --no-browser`. References below to `P318-run.py`, `demo/P318-legacy-queue-browser-check.py`, `docs/P318-annotation-contract.md` and `evidence/P318-real-seven-cli/` identify historical delivery artifacts. Current commands and recovery rules are in [developer notes](../docs/development.md).

Run this suite from the complete repository, with these files in `tests/`. It needs Node.js 18 or newer, Python 3.10 or newer, and their standard libraries. It does not install npm or Python packages, contact the real GitHub service, or require a token.

[Simplified Chinese](P318-tests-README.zh-CN.md)

## Layout and inputs

```text
repo/
  app.js
  sync.js
  P318-review-core.js
  data.json
  tests/
    P318-run-unit-checks.cjs
    P318-test-support.cjs
    P318-baseline-replay.cjs
    P318-core-review.cjs
    P318-sync-review.cjs
    P318-history-queue-conflict-check.cjs
    P318-legacy-corrupt-backup-check.cjs
    P318-test-data-separation.cjs
    P318-cli-recovery-check.cjs
    P318-batch-path-probe.cjs
    P318-inspect-snapshot.py
    P318-make-legacy500.py
    baseline/
      app.js
      sync.js
    fixtures/
      P318-qwen-annotation-batches.json
```

`tests/baseline/` holds the original source. The repository root holds the patched code and the actual 500-entry `data.json`. The batch fixture preserves the original `{path,data}` array. All five batches contain verification data, so their size does not count human reviews.

## Run the suite

From the repository root, use an output directory outside the project:

```bash
node tests/P318-run-unit-checks.cjs --output /tmp/P318-check-results
```

To run from another directory, give the repository path explicitly:

```bash
node /path/to/repo/tests/P318-run-unit-checks.cjs --root /path/to/repo --output /tmp/P318-check-results
```

`--root` defaults to the parent of the script's `tests/` directory, independent of the current working directory. `--python /path/to/python3` selects a Python interpreter. `--output` is required; every generated JSON file goes there. The runner compares the input file list, sizes and SHA-256 values before and after the checks and writes `P318-portable-suite.json`.

## Results and exit codes

| Script | Checks and expected result | Output |
| --- | --- | --- |
| `P318-baseline-replay.cjs` | 19 assertions about original behavior, covering both known defects and correct idempotent behavior | `P318-baseline-results.json` |
| `P318-core-review.cjs` | 18 core regression checks, recorded as all passing | `P318-core-review-results.json` |
| `P318-sync-review.cjs` | 9 sync checks; S09 covers batch ID conflicts within and across batches, plus confirmed event ID conflicts in a new batch. Each conflict must be rejected without changing the original queue | `P318-sync-review-results.json` |
| `P318-history-queue-conflict-check.cjs` | Exercises the real app import and core/sync paths: history old / queue new for the same event ID, modern queue entries without matching history, pending-only legacy flags, and legacy flags on both sides. All four branches must report a conflict | `P318-history-queue-conflict-result.json`, fixed input JSON |
| `P318-legacy-corrupt-backup-check.cjs` | Runs real initialization, export, import into empty Storage, then refresh and export in a new realm. Both malformed inputs must survive, original keys must stay unchanged, and repeated recovery must not duplicate evidence | `P318-legacy-corrupt-backup-result.json`, actual exported JSON |
| `P318-test-data-separation.cjs` | Test exports and same-origin test journals must not create current production choices | `P318-test-data-separation-results.json` |
| `P318-cli-recovery-check.cjs` | 5 cases and 33 named assertions: two original inputs, two legacy-flag counterexamples, and a valid control with seven real historical records | `P318-cli-recovery-regression.json` |
| `P318-batch-path-probe.cjs` | 4 checks: two batch-path counterexamples, a bad queue client ID, and unchanged adaptation of the original five batches | `P318-batch-path-probe.json` |
| `P318-inspect-snapshot.py` | Inspects the actual 500 sources, 648 versions and five verification batches row by row, recording field and content matches | `P318-snapshot-inspection.json` |
| `P318-make-legacy500.py` | Creates 500 explicitly synthetic choices and records the original draft/pending/seen shapes and exact serialized size | `P318-legacy500-input.json`, `P318-legacy500-size.json` |

Exit `0` means all ten scripts completed successfully and the input files stayed unchanged. Exit `1` means an assertion, execution or input-integrity check failed; `2` means an argument error. Each JavaScript check except the path probe accepts the same `--root` and `--output` arguments. For the path probe, use `node tests/P318-batch-path-probe.cjs --help`; the runner supplies its exact paths.

Run either Python tool from the repository root:

```sh
python tests/P318-inspect-snapshot.py --root . --output /tmp/P318-snapshot
python tests/P318-make-legacy500.py --root . --output /tmp/P318-legacy500
``` Successful exit means inspection or fixture generation finished; read the JSON for the individual findings.

The VM and in-memory Storage checks cover application logic. Separate browser checks cover a real browser, WebStorage quotas, HTTP image caching and screen state. The old 500-entry fixture is synthetic: migration can produce 1,000 snapshot and queue_event evidence records from those same 500 choices. The recovery CLI is `tools/P318-recover.cjs`; its usage is documented in `docs/P318-annotation-contract.md`.

## Older-reader compatibility

**Restore new backups with the new reader.** `node tests/P318-old-reader-check.cjs --output ../P318-old-reader` reuses the original isolated environment. The schema 1 control imports its own data successfully; the old page collapses an actual schema 2 merged input and produces no current choices. Eight named assertions cover this compatibility risk. This is a separate step in the delivery entry point `P318-run.py check`, outside the ten-script gate above. The input is marked as test data and the original app.js bytes are unchanged.

## Legacy queue recovery and rejection controls

**Import and refresh must reconstruct the same history from an original batch.** These commands use batches 1 and 3. Each runs the actual CLI, then corrupts only a history timestamp in its export and checks the real page import, startup bridge and CLI. One batch lacks an outer manifest declaration; the other has one. After the fix, each retains five history records, five current choices, one quarantined record and five original pending entries. The batch contents remain unchanged.

```bash
node tests/P318-legacy-queue-recovery-check.cjs --batch-index 0 --output ../P318-legacy-unknown
node tests/P318-legacy-queue-recovery-check.cjs --batch-index 2 --output ../P318-legacy-known
```

The batch 1 branch also tests conflicting choices in pending and batch records with the same original ID. The CLI returns 3, keeps the raw record in quarantine, and prevents the conflicting pending entry from creating a fifth current choice. The recorded branches contain 22 and 18 named assertions respectively and completed with exit 0. They run as separate `P318-run.py check` steps, outside the ten-script gate. `demo/P318-legacy-queue-browser-check.py` uses the same generated inputs for real file import, download and refresh; its arguments are in the main run guide.
