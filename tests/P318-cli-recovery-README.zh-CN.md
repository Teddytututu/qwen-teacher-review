# P318 离线 CLI 恢复回归检查

[English](P318-cli-recovery-README.md) · [简体中文](P318-cli-recovery-README.zh-CN.md)

把这些文件放在完整仓库的 `tests/` 目录中，并从仓库根目录运行下列命令。测试入口使用 Node 内置模块和已有的 `P318-test-support.cjs`，不发送网络请求。

```bash
node tests/P318-cli-recovery-check.cjs --root . --output /tmp/P318-cli-regression
```

仓库需要包含 `data.json`、核心模块和恢复 CLI。支持两种目录布局：`P318-review-core.js` 配合 `tools/P318-recover.cjs`，或 `qwen-page/P318-review-core.js` 配合 `P318-recover.cjs`。输出写到仓库之外。`P318-cli-recovery-regression.json` 记录执行命令、输入/源码/输出哈希和每项断言。退出码 0 表示五个用例全部通过，且受检查的源码和夹具字节未变；退出码 1 表示断言失败；退出码 2 表示调用方式或输入有误。

## 原始输入夹具

| 夹具 | 原始证据 | 精确字节数 / SHA-256 |
|---|---|---|
| `fixtures/P318-cli-history-queue-conflict.json` | 实际构造的浏览器导入：一条 `old` 历史事件和一条 `new` 待上传事件共用同一个事件 ID | 4,006 / `ac0ffd9034d26779d9aa6519d26b0742b3376fbe98bda53b323640865561d46b` |
| `fixtures/P318-cli-legacy-corrupt-export.json` | 实际修复版浏览器导出，含原始损坏的旧队列字符串和一份已隔离的损坏草稿 | 1,658 / `bf56bf33f730e2d8d25602ccfdd2b004e8a010e254b86a891e4ab373ecb6db0a` |
| `fixtures/P318-cli-real-seven-legacy-test.json` | 来自实际迁移后七条历史记录导出的测试副本；保留原历史绑定，设置测试标记，并从历史合成复制一条匹配的待上传记录 | 25,344 / `58b7beb1f0fd27f06673be5a74326415e7ae1093f2eab7139e1639f9d5d517d6` |

所有输入都标记为 `is_test: true`，测试以 `--test-data` 调用实际 CLI。这些夹具用于检查恢复流程，不新增人工图像质量判断。前两个夹具保留原始字节。第二个输入保留 `legacy_queue.raw`；更早的导出已经丢失该字符串，无法用于检查 CLI 是否将它保留下来。

第一个用例要求 CLI 以退出码 3 结束，并报告队列与历史不一致。传入事件必须进入合并后的隔离区，原 `old` 历史必须保留，冲突的待上传记录必须移除。第二个用例因保留的损坏草稿而要求退出码 3；原损坏队列字符串必须在恢复证据中恰好出现一次，且不能生成新选择。每个用例都会重新打开 CLI 的三个输出文件。

另外两个用例使用第一个夹具：一个仅把 `pending[0].legacy` 改为 `true`，另一个同时修改 `history[0].legacy`。报告分别记录未改的源夹具和每份生成输入的哈希。两者都要求相同的冲突处理：schema-2 条目声明为 legacy 后仍须检查历史绑定。生成的输入只写入 `--output` 指定的位置。

第五个用例检查有效旧数据。七条 schema-2 legacy 历史记录来自 `evidence/P318-real-seven-cli/P318-merged-annotations.json`，原始 SHA-256 为 `63b373768aa95e6d38d17dab5cdc15ac498a4533aac42d273a99d77bcb05a9e5`。夹具记录重建 SHA、全部七个原 `human_choice` 指针、原历史的规范化哈希，以及为测试改动的具体字段。只撤销测试标记后，必须重现该历史哈希。一条合成待上传事件逐字复制第一条已标记为测试的历史事件，仅用作测试输入。CLI 必须接受这条匹配的 schema-2 legacy 记录，保留全部七条历史绑定及该待上传记录。当前图片数量不固定，因为新清单可能把有效的旧版对照归档。

五个用例包含 **33 项具名断言**：原始冲突用例 7 项、损坏原字符串保全 6 项、两个标记变体各 7 项、真实历史对照 6 项。断言数、用例数和初始化校验分别报告。在已有对照记录中，核心 `55ec8483…` 通过 3/5 个用例和 25/33 项断言，两个标记变体失败；核心 `31c8cfab…` 通过 5/5 个用例和 33/33 项断言，恢复 CLI 字节未变。两次既有运行都保留源码和输入哈希，未发送网络请求。

这五个用例应与浏览器恢复、连续会话和最终源码包检查一起运行。独立的 `P318-batch-path-probe.cjs` 使用其文档规定的源码/文件参数，覆盖原来的两个路径输入、一个已存队列分支和五批原始数据。
