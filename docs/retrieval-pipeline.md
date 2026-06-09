# 检索链路（Retrieval Pipeline）

本文说明系统如何组合倒排检索（FTS5）与向量检索（Embedding Retrieval），并通过倒数排名融合（Reciprocal Rank Fusion, RRF）选择长期记忆。

## 目标（Goal）

单一检索方式难以同时处理精确术语和语义近似表达。系统使用两路召回：

- FTS5 提供精确词与短语匹配；
- Embedding 提供语义相似度；
- RRF 在排名层融合结果。

## 处理流程（Pipeline）

```text
User Query
   |
   +--> FTS5 Search -------------------+
   |                                   |
   +--> Embedding Generation           |
            |                          |
            v                          |
       sqlite-vec KNN Search ----------+
                                       |
                                       v
                                  RRF Fusion
                                       |
                                       v
                               Top Memory IDs
                                       |
                                       v
                            Source Evidence Lookup
```

## FTS5 倒排检索（FTS5 Retrieval）

结构化记忆字段被写入 SQLite FTS5 虚表，并使用 BM25 顺序返回候选。

FTS5 适合：

- 项目名；
- 技术标识符；
- 不常见术语；
- 需要精确匹配的短语。

合成示例：

```text
Query: "Project Alpha migration decision"
```

该查询中的项目名和决策术语可以直接参与倒排匹配。

## 向量检索（Embedding Retrieval）

系统通过本地 Embedding Endpoint 生成查询向量，再使用 `sqlite-vec` 对记忆向量执行近邻搜索。向量表的 row ID 与 memory ID 对应。

合成示例：

```text
Stored: "Example User chose to move the prototype to SQLite."
Query:  "Which local database was selected for Project Alpha?"
```

两段文本的字面词不完全相同，但语义相关。

## 倒数排名融合（RRF Fusion）

FTS 与向量搜索的原始分数含义不同，不适合直接相加。RRF 使用排名位置计算贡献：

```text
score = 1 / (k + rank + 1)
```

同一 memory 如果同时出现在两路结果中，会获得两部分排名贡献。最终按融合分数排序并选取少量 memory ID。

## 为什么使用 RRF（Why RRF）

- 不需要强行归一化异构分数；
- 逻辑简单，结果可解释；
- 同时被两路召回支持的候选会得到提升；
- 某一路失败时，另一路仍可独立工作。

## 降级处理（Failure Handling）

- Embedding 或向量搜索失败时，FTS 仍可返回结果；
- FTS 没有命中时，向量候选仍可使用；
- 两路均无候选时，不注入 M3 长期记忆。

## 上下文预算（Bounded Retrieval）

链路设置多级限制：

- FTS 候选数量；
- Vector 候选数量；
- RRF 最终入选数量；
- 每条 memory 回溯的消息数量；
- 最终注入文本字符上限。

## 不包含模型 Reranker（Not a Model Reranker）

当前能力是 RRF 排名融合。系统没有调用 Cross-Encoder 或 LLM 对候选进行独立二次重排，模型 reranker 仅作为后续可选实验方向。

## 实现证据（Reference Evidence）

- FTS Schema：`server/core/bootstrap.js`
- FTS 查询与 BM25：`server/modules/memory/storage.js`
- Embedding 与 Vector KNN：`server/core/vectorDb.js`
- RRF 与混合召回：`server/modules/memory/services/recall.js`

## English Summary

The retrieval pipeline combines SQLite FTS5 and `sqlite-vec` semantic search through Reciprocal Rank Fusion. It supports graceful fallback and bounded context injection. No independent model-based reranker is implemented.
