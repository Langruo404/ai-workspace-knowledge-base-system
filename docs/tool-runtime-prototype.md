# 工具注册与运行时原型（Tool Registry and Runtime Prototype）

本文说明一个 provider-agnostic 工具运行时原型。它用于探索工具定义、参数校验、安全策略和执行生命周期，不是完整业务能力。

## 状态声明（Status）

该组件是 **prototype / architecture exploration**。

它不是：

- 真实或生产可用的 MCP Server；
- 外部 MCP 集成；
- 完整的模型到业务工具调用闭环；
- 已向模型开放的真实工作台操作集合。

## 设计目标（Design Goal）

```text
Normalized Tool Call
        |
        v
Tool Registry Lookup
        |
        v
Argument Validation
        |
        v
Exposure / Safety Checks
        |
        v
Optional User Confirmation
        |
        v
Executor Lookup
        |
        v
Bounded Execution
        |
        v
Normalized Result + Audit Metadata
```

目标是把模型调用格式、权限判断与实际执行函数分开。

## 工具注册（Tool Registry）

Tool Definition 包含：

- 稳定的 Provider-neutral Name；
- Description；
- Input Schema；
- 可选 Output Schema；
- Safety Policy；
- Exposure Policy；
- 可选 Executor Reference；
- 不含 Secret 的 Metadata。

注册前会验证字段结构，并拒绝将执行函数、Secret 或 Raw Provider State 混入声明式定义。

## 参数校验（Argument Validation）

Runtime 校验：

- Call ID；
- Tool Name；
- Arguments 是否为对象；
- Required Fields；
- Additional Properties；
- 基础字段类型。

这是简化的 JSON-schema-like 校验，不等同于完整 JSON Schema 实现。

合成示例：

```json
{
  "id": "call-example-1",
  "name": "project.lookup",
  "arguments": {
    "project": "Project Alpha"
  }
}
```

## 暴露策略（Exposure Policy）

Tool 可以按以下范围限制：

- Provider Allowlist；
- Model Allowlist；
- Mode Allowlist；
- Enabled State；
- Default Visibility。

暴露策略只描述工具在什么上下文可见，不替代最终权限判断。

## 安全策略（Safety Policy）

原型包含：

- `low` / `medium` / `high` 风险等级；
- 是否影响外部或物理世界；
- 是否需要用户确认；
- 是否支持 Dry Run；
- Allowed Effects。

高风险或外部影响操作应要求明确确认。

## 用户确认（Confirmation）

Runtime 可调用注入的 Confirmation Resolver。调用结果可能是：

- Approved and executed；
- Denied；
- Confirmation required；
- Rejected by policy。

用户同意是执行生命周期的一部分，而不是仅依赖 Prompt 提醒。

## Executor 分离（Executor Separation）

- Tool Registry 存储声明式定义；
- Executor Registry 存储实际函数；
- Runtime 在完成校验、策略判断和确认后连接两者。

这样可避免执行能力和 Secret 直接进入模型可见的工具 Schema。

## 超时与审计（Timeout and Audit Metadata）

执行过程支持 Timeout，并返回有界信息：

- Tool Call ID 与 Tool Name；
- Status；
- Started / Completed Timestamp；
- 可选 Provider Call Reference；
- Arguments Summary；
- Normalized Error Code。

Raw Provider Reasoning State 被排除在 Tool Result 之外。

## 尚未接入（Missing Integration）

当前没有：

- 面向公开项目的真实业务工具；
- Provider-specific Function Schema 转换；
- Chat 主链中的 Model Tool-call Parsing；
- Tool Result 回送模型的迭代循环；
- 持久化 Tool-call Record；
- MCP Transport 或 MCP Server Lifecycle。

这些属于 Roadmap，不是当前已实现声明。

## 实现证据（Reference Evidence）

- Tool Definition：`server/modules/chat/tools/toolRegistry.js`
- Executor Registry：`server/modules/chat/tools/toolExecutorRegistry.js`
- Runtime Lifecycle：`server/modules/chat/tools/toolRuntime.js`
- Prototype Checks：`scripts/check-tool-registry.js`、`scripts/check-tool-runtime.js`

## English Summary

This prototype explores provider-neutral tool registration, argument validation, exposure policies, risk controls, confirmation, timeout, and audit metadata. It is not an MCP server and is not a complete model-to-business-tool execution loop.
