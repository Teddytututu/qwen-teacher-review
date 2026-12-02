# P318 offline CLI recovery regressions

[English](P318-cli-recovery-README.md) · [Simplified Chinese](P318-cli-recovery-README.zh-CN.md)

Keep these files under `tests/` in the complete repository. Run the command below from the repository root. The entry point uses Node built-ins and the existing `P318-test-support.cjs`, with no network requests.

```bash
node tests/P318-cli-recovery-check.cjs --root . --output /tmp/P318-cli-regression
```

The repository needs `data.json`, the core and the recovery CLI. Both layouts are accepted: `P318-review-core.js` with `tools/P318-recover.cjs`, or `qwen-page/P318-review-core.js` with `P318-recover.cjs`. Write output outside the repository. `P318-cli-recovery-regression.json` records the commands, input/source/output hashes and individual assertions. Exit 0 means all five cases passed and the tracked source and fixture bytes stayed unchanged; exit 1 means an assertion failed; exit 2 means an invocation or input error.

## Original input fixtures

| Fixture | Original evidence | Exact bytes / SHA-256 |
|---|---|---|
| `fixtures/P318-cli-history-queue-conflict.json` | Actual constructed browser import: one `old` history event and one `new` pending event with the same event ID | 4,006 / `ac0ffd9034d26779d9aa6519d26b0742b3376fbe98bda53b323640865561d46b` |
| `fixtures/P318-cli-legacy-corrupt-export.json` | Actual fixed-browser export containing the original malformed legacy queue string and an already quarantined malformed draft | 1,658 / `bf56bf33f730e2d8d25602ccfdd2b004e8a010e254b86a891e4ab373ecb6db0a` |
| `fixtures/P318-cli-real-seven-legacy-test.json` | Test derivative of the actual migrated seven-history export; original historical bindings are retained, test markers are set, and one matching pending record is synthetically copied from history | 25,344 / `58b7beb1f0fd27f06673be5a74326415e7ae1093f2eab7139e1639f9d5d517d6` |

Every input is marked `is_test: true`, and the test calls the actual CLI with `--test-data`. These fixtures test recovery and contain no new human image-quality decisions. The first two fixture files keep their original bytes. The second input retains `legacy_queue.raw`; an earlier export that had already lost this string could not test whether the CLI preserves it.

In the first case, the CLI must exit 3 and report the queue/history disagreement. The incoming event must appear in merged quarantine, the original `old` history must remain, and the conflicting pending upload must be absent. In the second, the retained malformed draft requires exit 3; the exact malformed queue string must appear once in recovered evidence, with no new choices created. Each case reopens all three CLI outputs.

Two more cases use the first fixture. One changes only `pending[0].legacy` to `true`; the other also changes `history[0].legacy`. The report hashes the unchanged source fixture and each generated input separately. Both cases require the same conflict handling: declaring a schema-2 entry legacy must not bypass its history binding. Generated inputs are written only under `--output`.

The fifth case checks valid older data. Its seven schema-2 legacy history records come from `evidence/P318-real-seven-cli/P318-merged-annotations.json`, original SHA-256 `63b373768aa95e6d38d17dab5cdc15ac498a4533aac42d273a99d77bcb05a9e5`. The fixture records the reconstruction SHA, all seven original `human_choice` pointers, the canonical hash of the original history and the exact fields changed for testing. Reverting only the test markers must reproduce that history hash. A synthetic pending event copies the first test-marked history event exactly and is used only as test input. The CLI must accept the matching schema-2 legacy entry, preserve all seven historical bindings and keep that pending record. The current-image count is left open because a newer manifest can archive a valid older comparison.

The five cases contain **33 named assertions**: 7 for the original conflict, 6 for malformed-raw preservation, 7 each for the two flag variants, and 6 for the real-history control. Report assertion counts separately from cases and setup validation. In the recorded comparison, core `55ec8483…` passes 3/5 cases and 25/33 assertions; the two flag variants fail. Core `31c8cfab…` passes 5/5 cases and 33/33 assertions with unchanged recovery CLI bytes. Both recorded runs retain their source/input hashes and make no network requests.

Run browser recovery, continuous-session and final source-package checks alongside these five cases. The separate `P318-batch-path-probe.cjs` uses its documented source/file arguments and covers the two original path inputs, one stored-queue branch and the five original batches.
