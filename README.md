# AI Workspace Knowledge Base System

> A local AI knowledge workspace with SQLite FTS5, embeddings, `sqlite-vec`, RRF hybrid recall, layered memory, and evidence traceability.

一个面向本地 AI 应用的知识工作台架构案例：使用 SQLite FTS5、Embedding / `sqlite-vec` 与倒数排名融合（Reciprocal Rank Fusion, RRF）实现混合召回，并通过 M1/M2/M3 分层记忆和 `source_msg_ids` 建立可回溯的上下文装配链路。

> 当前公开版本采用 docs-first 策略，仅包含系统设计文档。原始私有应用、运行时数据、用户内容和原 Git 历史均未公开。

## 项目概览（Overview）

这个项目关注长期运行的 AI 工作台如何管理上下文，而不是只把全部聊天记录直接发送给模型。

私有参考实现包含以下链路：

- 会话与消息持久化；
- 对话的结构化摘要；
- 基于 SQLite FTS5 的关键词检索；
- 基于 Embedding 与 `sqlite-vec` 的语义检索；
- 使用 RRF 融合两路召回结果；
- M1/M2/M3 三层记忆装配；
- 从摘要回溯原始消息证据；
- 本地模型、OpenAI-compatible API 和原生模型 API 的适配边界。

## 项目动机（Motivation）

长期 AI 会话通常会遇到几个工程问题：

1. 原始消息不断增长，无法长期全部放入上下文窗口。
2. 只做关键词检索会遗漏表达不同但语义相关的历史。
3. 只做向量检索又可能弱化项目名、标识符等精确词。
4. 模型生成的摘要如果没有来源链接，容易变成不可核查的信息。
5. 不同模型 API 的请求结构不同，业务逻辑不应直接依赖某一家协议。

本项目将这些问题拆分为检索、记忆、证据、上下文装配和模型适配等独立边界。

## 核心能力（Core Features）

已在私有参考应用中实现：

- SQLite 会话、消息和记忆存储；
- SQLite FTS5 全文检索；
- 本地 Embedding 生成和 `sqlite-vec` 向量近邻搜索；
- FTS + Embedding 的 RRF 混合召回；
- M1/M2/M3 分层记忆；
- 结构化会话摘要；
- 通过 `source_msg_ids` 回溯摘要来源；
- Provider Gateway / Adapter 模型调用层；
- 浏览器工作台中的会话、模型、记忆状态和配置操作。

## 系统架构（System Architecture）

```text
浏览器工作台
      |
      v
Express Routes
      |
      +-----------------------+
      |                       |
      v                       v
Chat Services           Memory Services
      |                       |
      |                 +-----+------------------+
      |                 |                        |
      v                 v                        v
Provider Gateway    Summary Pipeline       Retrieval Pipeline
      |                 |                  FTS5 + Embedding
      v                 v                        |
Model Adapters      SQLite Memories              v
                                              RRF Fusion
                                                   |
                                                   v
                                        Source Message Recall
```

主要边界包括：

- Route：处理 HTTP 输入输出；
- Service：负责聊天、摘要、召回和上下文编排；
- Storage：封装 SQLite 读写；
- Gateway / Adapter：隔离模型提供方协议；
- Formatter / Composer：将已选数据转换为模型上下文。

详见 [系统架构](docs/architecture.md)。

## 混合检索：FTS5 + Embedding + RRF（Hybrid Retrieval）

检索链路使用两种互补信号：

- **倒排检索（FTS5）**：适合项目名、技术标识符和精确短语。
- **向量检索（Embedding Retrieval）**：适合不同措辞下的语义相关内容。

```text
Query
  +--> SQLite FTS5 search --------+
  |                               |
  +--> Embed query --> vector KNN +--> RRF --> Top memory IDs
```

两路结果分别形成排名列表，再通过 RRF 合并。这里实现的是排名融合，不是独立模型 reranker，也没有调用 Cross-Encoder 或 LLM 做二次重排。

详见 [检索链路](docs/retrieval-pipeline.md)。

## 分层记忆：M1 / M2 / M3（Layered Memory Model）

- **M1：当前会话摘要脉络**
  提供当前会话最近形成的摘要，保证任务连续性。

- **M2：全局近期时间线**
  从跨会话的近期摘要中去重选取内容，补充最近工作背景。

- **M3：查询相关长期召回**
  使用 FTS + Embedding + RRF 找到相关记忆，再回溯原始消息。

三层分别解决“当前在做什么”“最近发生了什么”“过去有哪些相关证据”。

详见 [分层记忆模型](docs/memory-layers.md)。

## 基于 `source_msg_ids` 的证据回溯（Evidence-backed Recall）

每条结构化摘要会保存其来源消息 ID：

```json
{
  "summary": "Example User selected SQLite for Project Alpha.",
  "source_msg_ids": [101, 102, 103]
}
```

召回摘要后，系统可以：

1. 获取命中的 memory ID；
2. 读取对应的 `source_msg_ids`；
3. 按时间顺序加载原始消息；
4. 在字符预算内选择证据片段；
5. 将证据装配进最终上下文。

这样，摘要承担压缩与索引作用，但不会完全脱离原始来源。

详见 [证据回溯设计](docs/evidence-traceability.md)。

## 模型网关与适配器（Provider Gateway / Adapter）

聊天主链通过统一 AI Service 和 Provider Gateway 调用模型。Adapter 负责不同协议之间的转换：

- 本地模型端点；
- OpenAI-compatible Chat Completions API；
- 使用独立请求结构的原生模型 API。

业务层只消费统一结果，不直接处理每家提供方的请求字段、鉴权头和响应结构。

详见 [Provider / Adapter 设计](docs/provider-adapter.md)。

## 工具注册与运行时原型（Tool Registry / Runtime Prototype）

私有参考项目中包含一个 provider-agnostic 工具运行时原型，用于探索：

- 工具定义注册；
- 参数结构校验；
- Provider / Model / Mode 暴露策略；
- 风险等级与用户确认；
- 执行超时；
- 有界审计信息；
- 工具定义与 Executor 分离。

该部分只是 **prototype / architecture exploration**：

- 不是生产可用的 MCP Server；
- 没有接入外部 MCP 服务；
- 没有形成完整的模型到业务工具调用闭环；
- 不代表已有真实业务工具开放给模型。

详见 [工具运行时原型](docs/tool-runtime-prototype.md)。

## 已实现与未实现（Implemented vs. Not Implemented）

| 能力 | 状态 |
|---|---|
| SQLite FTS5 记忆检索 | 已实现 |
| Embedding 生成与 `sqlite-vec` 搜索 | 已实现 |
| FTS + Vector 的 RRF 混合召回 | 已实现 |
| M1/M2/M3 分层记忆装配 | 已实现 |
| 结构化会话摘要 | 已实现 |
| `source_msg_ids` 证据回溯 | 已实现 |
| 本地与云端 Provider Adapter | 已实现 |
| 浏览器工作台 | 私有参考应用已实现，本仓库未公开 |
| 独立模型 reranker | 未实现 |
| 真实 MCP Server | 未实现 |
| 外部 MCP 集成 | 未实现 |
| 完整业务工具调用闭环 | 未实现 |
| 可直接运行的公开 Demo 与合成数据集 | 未提供 |

## 隐私与公开边界（Privacy & Public Release Notes）

本仓库是从零创建的干净公开副本，不包含：

- 原始私有仓库及其 Git 历史；
- `.env`、API 凭据和 Provider Secret；
- 数据库、上传文件、日志、备份或运行时导出；
- 任何真实用户内容和运行时记忆；
- 原始品牌前端和私有 UI 文案。

示例统一使用 **Project Alpha**、**Example User** 和 **Example Memory** 等合成名称。

详见 [公开版本说明](docs/public-release-notes.md)。

## 后续计划（Roadmap）

- 使用合成数据制作最小可运行检索 Demo；
- 为 RRF、摘要去重和证据回溯补充自动化测试；
- 建立小型合成检索评估集；
- 增加候选数量、命中来源和上下文预算的可观测性；
- 将模型 reranker 作为独立可选阶段进行实验；
- 研究 MCP 互操作，但不将当前工具原型描述为 MCP Server；
- 补充公开 Demo 的依赖许可和可复现运行说明。

## 项目收获（What I Learned）

- 关键词检索与语义检索解决的是不同问题，组合后更稳健。
- RRF 可以在不强行归一化异构分数的情况下融合检索结果。
- 长期记忆需要明确区分作用域、时间性、相关性和写入策略。
- 摘要应保留来源关系，避免成为不可核查的独立事实。
- Provider 差异应收敛在 Adapter 边界，而不是扩散到聊天业务代码。
- 公开项目不仅是“删除数据”，还需要重新划定源码、运行时数据和隐私内容的边界。

## 实现证据路径（Reference Implementation Evidence）

文档结论来自对私有参考项目以下抽象模块路径的只读审计：

- `server/core/bootstrap.js`
- `server/core/vectorDb.js`
- `server/core/aiService.js`
- `server/modules/memory/storage.js`
- `server/modules/memory/services/recall.js`
- `server/modules/memory/services/memoryService.js`
- `server/modules/memory/services/summarizer.js`
- `server/modules/chat/gateway/`
- `server/modules/chat/tools/`

这里只引用模块路径和职责，不公开私有源码或运行时内容。
