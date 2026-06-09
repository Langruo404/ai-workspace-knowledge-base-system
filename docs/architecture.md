# 系统架构（System Architecture）

本文说明本地 AI 知识工作台中前端、后端模块、SQLite、Memory Service 与模型 Provider 的关系。重点是系统边界和数据流，不涉及私有 UI 或运行时数据。

## 系统范围（Scope）

系统承担五类职责：

1. 提供浏览器工作台；
2. 保存会话、消息、摘要和配置；
3. 装配模型所需上下文；
4. 检索长期记忆并回溯证据；
5. 通过 Provider Adapter 调用不同模型 API。

## 组件关系（Component Map）

```text
Browser Workspace
      |
      v
Express Application
      |
      +--> Chat Routes ------> Chat Services ------> Provider Gateway
      |                              |                     |
      |                              |                     +--> Local Adapter
      |                              |                     +--> OpenAI-compatible Adapter
      |                              |                     +--> Native API Adapter
      |                              |
      |                              +--> Context Assembler
      |                              +--> Prompt Composer
      |                              +--> Session Storage
      |
      +--> Memory Routes ----> Memory Service
      |                              |
      |                              +--> Summarizer
      |                              +--> Layered Memory Builder
      |                              +--> Hybrid Recall
      |                              +--> Formatter
      |
      +--> Profile Routes ---> Profile Services / Read Models

SQLite
  +--> sessions / messages
  +--> structured memories
  +--> FTS5 virtual tables
  +--> sqlite-vec virtual table
  +--> provider / model metadata
```

## 后端模块（Backend Modules）

### Chat 模块

Chat 模块负责主流程编排：

- 读取会话配置；
- 解析当前 Provider 与 Model；
- 请求 Profile 和 Memory 上下文；
- 装配历史消息与附件；
- 调用 AI Service；
- 保存本轮消息；
- 触发非阻塞的摘要等后续任务。

Route 负责 HTTP 输入输出，Service 和 Storage 承担可复用逻辑。当前主 Route 仍保留一定编排职责，这是后续可继续收敛的边界。

### Memory 模块

Memory 模块覆盖完整记忆生命周期：

```text
messages
  -> structured summary
  -> memory record
  -> embedding
  -> hybrid retrieval
  -> source evidence lookup
  -> context block
```

模块内部进一步区分摘要、持久化、召回、格式化和三层记忆装配。

### Profile 模块

Profile 与 Memory 是不同上下文来源：

- Profile 表示经过选择、相对稳定的配置或用户信息；
- Memory 表示从历史会话中形成的摘要与证据；
- Session Prompt 只影响当前会话。

这种分离可以避免把所有上下文都写入同一个全局 Prompt。

## 前端工作台（Frontend Workspace）

私有参考应用中的浏览器工作台支持：

- 会话创建与切换；
- 模型选择；
- 上下文长度与 Temperature 配置；
- 附件管理；
- 记忆状态与手动摘要；
- Profile 选择和可见性元数据。

当前公开仓库不包含原始前端，只保留架构说明。

## 数据库边界（Database Boundary）

SQLite 是本地数据源，逻辑上包括：

- sessions 与 messages；
- structured memories 与 `source_msg_ids`；
- FTS5 索引；
- vector embeddings；
- Provider / Model 配置；
- Profile 元数据。

数据库文件属于运行时数据，不属于公开源码。

## 上下文装配（Context Assembly）

最终请求由多个独立块组成：

```text
selected profile context
        +
session-specific instruction
        +
M1 / M2 / M3 memory context
        +
bounded message history
        +
current user input
```

分块设计使系统可以单独关闭记忆注入进行对照测试，而不必停止普通消息保存。

## Provider 边界（Provider Boundary）

Provider Gateway 负责解析 Provider、Model、Adapter 和 Transport。Adapter 只处理具体协议的请求构造与响应解析，业务层消费统一结果。

这样可以将模型供应商差异限制在明确边界内，降低切换模型或增加新协议时对主聊天流程的影响。

## 实现证据（Reference Evidence）

- 数据库初始化：`server/core/bootstrap.js`
- 向量基础设施：`server/core/vectorDb.js`
- 模型调用：`server/core/aiService.js`
- Chat 编排：`server/modules/chat/routes/chat.js`
- 上下文装配：`server/modules/chat/services/contextAssembler.js`
- Memory 生命周期：`server/modules/memory/`
- Provider 抽象：`server/modules/chat/gateway/`

## English Summary

The system separates HTTP handling, chat orchestration, memory lifecycle, SQLite storage, context assembly, and provider-specific model protocols. The public repository documents these boundaries without releasing the private frontend, source history, or runtime data.
