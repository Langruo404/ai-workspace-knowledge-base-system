# 模型网关与适配器（Provider Gateway and Adapter Design）

本文说明系统如何隔离本地模型、OpenAI-compatible API 和原生模型 API 的协议差异。

## 目标（Goal）

Chat 业务流程不应到处出现 Provider-specific 判断。系统将模型调用拆为：

- Target Resolution；
- Request Normalization；
- Provider Request Building；
- HTTP Transport；
- Response Parsing。

## 调用流程（Request Flow）

```text
Chat Orchestration
       |
       v
AI Service
       |
       v
Provider Gateway
       |
       +--> Resolve Profile / Provider / Model
       +--> Select Adapter
       +--> Build Provider Request
       +--> Invoke Transport
       +--> Parse Normalized Result
```

## Adapter 类型（Adapter Types）

### 本地模型适配器（Local Model Adapter）

本地路径支持 Ollama-style Chat Endpoint，负责构造本地请求并统一提取 Reply 与可选 Reasoning 字段。

### OpenAI-compatible Adapter

该 Adapter 面向 Chat Completions 风格接口，转换：

- Model ID；
- System 与 Conversation Messages；
- Temperature；
- 当前调用路径支持的多模态消息结构。

### 原生模型 API Adapter（Native Model API Adapter）

部分 Provider 不使用 OpenAI-compatible 协议，因此需要独立处理：

- System Instruction；
- Provider-specific Content / Part；
- Native Endpoint URL；
- Provider-specific Authentication Header；
- Native Response Parsing。

当前原生路径以文本调用为主。Provider-native Tool Call 和 Provider State Replay 不能视为已完成能力。

## 注册表（Registries）

Gateway 通过注册表解析：

- Profile；
- Provider；
- Model；
- Adapter Kind；
- Model Capabilities。

选择策略和 HTTP Payload 构造因此可以独立演进。

## Transport 注入（Transport Injection）

Adapter 负责协议转换，但 HTTP 调用由注入的 Transport 执行。这样可以：

- 使用 Mock Transport 测试；
- 避免凭据进入声明式 Schema；
- 替换 HTTP Client；
- 为未来 Streaming 预留独立实现位置。

## 统一结果（Normalized Result）

业务层消费稳定结果：

```json
{
  "reply": "Synthetic model response for Project Alpha.",
  "thinking": "",
  "model": "example-model"
}
```

原始 Provider Response 不应在没有明确策略时直接扩散到业务层或持久化层。

## 当前边界与限制（Current Boundaries and Limitations）

已实现：

- 本地文本模型调用；
- OpenAI-compatible 云端文本调用；
- 显式配置的原生文本 API；
- Provider / Model / Adapter 解析。

尚未作为完整能力实现：

- Provider-aware Tool Calling；
- Streaming；
- Provider State 持久化与回放；
- 完整多模态统一协议。

本项目不声明生产级多用户部署能力。

## 实现证据（Reference Evidence）

- AI Service：`server/core/aiService.js`
- Gateway：`server/modules/chat/gateway/chatGateway.js`
- Contracts：`server/modules/chat/gateway/contracts.js`
- Adapters：`server/modules/chat/gateway/adapters/`
- Provider / Model Resolution：`server/modules/chat/gateway/registries/`

## English Summary

The provider layer keeps local, OpenAI-compatible, and native API protocols behind a gateway and adapter boundary. Application services consume normalized results, while tool calling, streaming, and provider-state replay remain incomplete.
