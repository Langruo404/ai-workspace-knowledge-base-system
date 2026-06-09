# 证据回溯（Evidence Traceability）

本文说明结构化摘要如何通过 `source_msg_ids` 关联原始消息，使长期记忆保持可检查、可调试的来源链路。

## 问题（Problem）

摘要可以压缩对话，但摘要本身是模型生成的解释。如果摘要与来源完全分离，后续系统就难以判断：

- 这条摘要来自哪些消息；
- 摘要是否准确表达了原始内容；
- 召回异常是检索问题还是摘要问题。

因此，每条 Memory 都保存来源消息 ID。

## 数据关系（Data Relationship）

```text
messages
  id: 101  "Project Alpha should use a local database."
  id: 102  "SQLite is sufficient for the first release."
  id: 103  "Record this as the current decision."
       |
       v
memory
  id: 20
  summary: "Example User selected SQLite for Project Alpha."
  source_msg_ids: [101, 102, 103]
       |
       v
vector row
  rowid: 20
```

Vector row ID 对应 memory ID；`source_msg_ids` 再把 memory 关联回原始 messages。

## 回溯流程（Recall Flow）

1. 混合检索返回排序后的 memory IDs；
2. Storage 加载对应 Memory Record；
3. 解析 `source_msg_ids`；
4. 按时间顺序读取来源消息；
5. 在数量与字符预算内选择证据；
6. Formatter 生成可注入的上下文块；
7. 如果没有来源 ID，则降级使用摘要文本。

## 设计价值（Why This Matters）

### 可检查性（Inspectability）

开发者可以查看某条召回记忆由哪些消息支持，而不只看到模型生成的摘要。

### 可调试性（Debugging）

出现错误上下文时，可以分别检查：

- Query 是否正确；
- FTS / Vector 候选是否合理；
- RRF 是否选中正确 Memory；
- Summary 是否忠实于 Source Messages。

### 更可靠的压缩（Safer Compression）

摘要承担索引与压缩作用，但不成为完全脱离来源的“新事实”。

### 评估基础（Future Evaluation）

来源关系可用于评估：

- 是否召回正确 Memory；
- Summary 是否覆盖来源批次的关键信息；
- 最终回答是否获得相关证据支持。

## 上下文预算（Context Budget）

系统不会注入所有来源消息，而是限制：

- RRF 入选的 Memory 数量；
- 每条 Memory 读取的 Source Message 数量；
- 长期记忆块的总字符数。

## 当前限制（Limitations）

- ID 来源关系不等于自动证明 Summary 正确；
- 当前没有 Citation-level Entailment 检查；
- Source Message 被编辑或删除时需要明确一致性策略；
- 未来公开 Demo 应展示诊断信息，但不能暴露私有消息内容。

## 实现证据（Reference Evidence）

- 保存来源 ID：`server/modules/memory/services/summarizer.js`
- Schema 迁移：`server/core/bootstrap.js`
- 来源消息读取：`server/modules/memory/storage.js`
- 回溯与降级：`server/modules/memory/services/recall.js`

## English Summary

Each structured memory stores `source_msg_ids` that link the generated summary back to its original messages. Retrieved memories can therefore recover bounded source evidence instead of relying on detached summaries alone.
