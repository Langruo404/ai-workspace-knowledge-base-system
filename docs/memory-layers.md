# 分层记忆模型（Layered Memory Model）

本文说明 M1/M2/M3 三层记忆分别解决什么问题，以及它们如何组合为模型上下文。

## 为什么需要分层（Why Multiple Layers）

一次检索无法覆盖所有上下文需求：

```text
M1: 当前会话连续性
M2: 跨会话近期时间线
M3: 查询相关长期召回
```

三层独立生成，再组合为有界的 Memory Block。

## M1：当前会话摘要（Session Continuity）

M1 读取当前 Session 最近形成的摘要。

作用：

- 保持当前任务连续性；
- 在原始消息退出 History Window 后保留主要脉络；
- 不依赖当前 Query 是否包含完整关键词。

合成示例：

```text
Project Alpha currently uses SQLite.
The next task is to design an import validation step.
```

## M2：全局近期时间线（Recent Global Timeline）

M2 从多个 Session 的近期摘要中选择内容，并排除 M1 已包含的记录和重复摘要。

作用：

- 补充最近一段时间的工作背景；
- 连接分散在不同 Session 中的近期任务；
- 避免完全依赖语义检索。

合成示例：

```text
Example Memory: A retrieval benchmark was added yesterday.
Example Memory: Project Alpha documentation was reviewed this week.
```

## M3：查询相关长期召回（Query-relevant Long-term Recall）

M3 按当前 Query 执行：

1. FTS5 Search；
2. Query Embedding；
3. Vector KNN Search；
4. RRF Fusion；
5. 选择 Top memory IDs；
6. 回溯原始消息证据。

M3 关注相关性，而不是单纯按时间取最近内容。

## 三层组合（Combined Context）

```text
M1 session summaries
    +
M2 recent timeline
    +
M3 retrieved evidence
    =
memory context
```

每一层补足其他层的局限：

- M1 可能找不到较早但相关的历史；
- M2 可能包含近期但与当前问题无关的内容；
- M3 在 Query 很短时可能缺少当前任务连续性。

## 记忆生成（Memory Creation）

当未摘要消息达到阈值后，Summarizer：

1. 选择有界消息批次；
2. 请求模型生成结构化 JSON；
3. 保存摘要和结构化字段；
4. 保存 `source_msg_ids`；
5. 标记消息已摘要；
6. 异步生成并保存 Embedding。

摘要属于模型生成内容，因此系统继续保留与原始消息的来源关系。

## 记忆隔离（Memory Isolation）

系统支持关闭记忆的测试模式。在该模式中：

- 不注入 Profile 与 Memory Context；
- 跳过自动摘要和 Profile 写回；
- 普通消息仍可按会话策略保存。

该模式用于比较有记忆与无记忆情况下的行为差异。

## 实现证据（Reference Evidence）

- 三层编排：`server/modules/memory/services/memoryService.js`
- 摘要生成：`server/modules/memory/services/summarizer.js`
- 长期召回：`server/modules/memory/services/recall.js`
- 格式化：`server/modules/memory/services/formatter.js`
- Chat 接入：`server/modules/chat/routes/chat.js`

## English Summary

The memory model separates current-session continuity (M1), recent cross-session context (M2), and query-relevant long-term recall (M3). The layers are independently bounded and assembled into one memory context block.
