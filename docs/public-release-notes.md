# 公开版本说明（Public Release Notes）

本文说明为什么当前仓库采用 docs-first 策略，以及公开内容与私有参考项目之间的边界。

## 公开策略（Release Strategy）

本仓库是单独创建的干净公开仓库，没有公开或重写原始私有项目的 Git 历史。

目标是在准确展示工程能力的同时，隔离：

- 私有运行时数据；
- 原始产品语境；
- Provider 配置；
- 历史提交中可能残留的敏感信息。

## 当前包含内容（Included）

- 系统架构说明；
- 混合检索链路；
- M1/M2/M3 分层记忆；
- `source_msg_ids` 证据回溯；
- Provider Gateway / Adapter 边界；
- Tool Runtime Prototype 的设计与限制；
- 经过抽象的模块路径证据；
- Project Alpha、Example User、Example Memory 等合成示例。

## 明确排除内容（Excluded）

- 原始私有源码仓库；
- 原始 Commit、Branch 和 Git History；
- `.env`、Credential 和 Provider Secret；
- SQLite 数据库与 Vector Runtime Records；
- Upload、Log、Backup、Export 和 Generated Artifact；
- 真实用户内容和运行时记忆；
- 原始品牌前端和私有 UI 文案；
- 私有 Provider Endpoint 或外部服务地址。

## 为什么不清理原历史后公开（Why a Clean Repository）

只删除当前版本中的敏感文件并不充分。旧 Commit 仍可能包含：

- 已删除数据；
- 旧配置；
- 本地绝对路径；
- 历史导出；
- 已替换的 UI 与产品文案。

新建公开仓库可以让公开边界更明确，也更容易审计。

## 能力声明规则（Claim Policy）

### 私有参考应用已实现

- SQLite FTS5 Retrieval；
- Embedding Generation 与 `sqlite-vec` Search；
- RRF Hybrid Recall；
- M1/M2/M3 Layered Memory；
- Structured Summaries；
- `source_msg_ids` Evidence Traceability；
- Provider Gateway / Adapter。

### 原型或架构探索

- Provider-neutral Tool Registry；
- Argument / Policy Validation；
- Confirmation、Timeout 与 Audit Lifecycle。

### 未作为完整能力实现

- 独立模型 Reranker；
- 真实 MCP Server；
- External MCP Integration；
- 完整业务工具调用闭环；
- 可直接运行的公开 Demo 数据。

本仓库不声明生产级多用户部署能力。

## 合成数据策略（Synthetic Data Policy）

文档示例仅使用：

- Project Alpha；
- Example User；
- Example Memory；
- Example Model / Provider ID。

示例不来自真实会话、Profile、Memory Record 或 Uploaded File。

## 后续源码发布条件（Future Source Release）

未来可以增加最小可运行 Demo，但应重新为公开用途构建，并满足：

- 只使用合成 Seed Data；
- 环境变量只有占位示例；
- 不继承私有 Git 历史；
- 包含自动化测试；
- 完成依赖和 License 清单；
- 默认采用隐私友好的日志策略；
- 提供可复现的本地运行步骤。

在这些条件满足前，仓库保持 docs-first。

## English Summary

This repository is a clean, docs-first public release. It documents verified architecture and implementation boundaries while excluding the private repository, Git history, runtime data, original frontend, credentials, and user content.
