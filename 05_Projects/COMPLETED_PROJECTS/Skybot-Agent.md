---
type: project
created: 2026-11-28
updated: 2026-11-28
status: implementation artifacts present; runtime unverified
confidence: high for repository structure, medium for recorded completion
tags: [项目, Python, AI-Agent, MCP]
ownership: ai-maintained
---

# Skybot Agent

## 背景与目标

- [FACT] 面向 UnSky Market 的二手商品助手，目标是基于真实商品数据回答详情、分析和搜索问题，并通过 Java 服务与前端接入。
- [FACT] `UnSky-Agent` 有 `marketbot` 与 `skybot-agent` 两套实现目录。后者代码包括 MCP 客户端，可能代表演进/新实验，不据目录名断言替代关系。

## 技术栈与结构

- Python、FastAPI、Pydantic、OpenAI-compatible LLM client、requests/httpx、MCP Python client。
- `agents` 管理决策/流程，`core` 管配置与模型调用，`memory` 管短期会话，`schemas` 定义请求响应，`tools` 封装商品/计算器/外部工具，`mcp` 对接 AIHOT MCP 服务。
- Java 后端有 `skybot` Controller/Service/DTO，Vue 前端有 `SkybotChatWidget.vue` 和 `api/skybot.ts`。

## 核心实现

- marketbot 的 Agent 可决策是否调用商品搜索/详情 API，得到真实业务数据后交给 LLM 总结。
- 有短期记忆、商品分析与搜索、个性化 `user_context`、安全规则 Prompt，以及 Java → Python → LLM → Java/前端的接入链。
- skybot-agent 新版本代码可见工具列表加载与执行、MCP 工具转 OpenAI function schema、会话管理和受限轮数的工具调用循环，另有 calculator 工具。
- 文档强调不能编造商品/交易数据、不代用户执行下单/支付/删除等真实操作，信息不足需说明。

## 可见进度与技术体现

- [FACT] `marketbot/docs/Skybot项目随笔` 有 Day01–Day14 的阶段材料，至 2026-06-11，记录前端初步接入和部署准备。
- [FACT] 当前磁盘中存在两套源码和 README。源文件结构证实实现了 API 入口、Agent、记忆、业务工具与 MCP 适配。
- [INFERENCE] 能体现 LLM 工具调用、结构化请求/响应、外部业务 API 集成、上下文与安全边界设计等应用工程实践。
- [UNCONFIRMED] 当前运行状态、LLM 服务配置、MCP 可用性、测试是否通过、两套实现的维护关系均未验证。

## 主要来源

- `D:\Develop\UnSky-Agent\marketbot\README.md`
- `D:\Develop\UnSky-Agent\marketbot\app\agents\skybot.py`
- `D:\Develop\UnSky-Agent\marketbot\app\tools\product_tool.py`
- `D:\Develop\UnSky-Agent\marketbot\docs\Skybot项目随笔\`（Day01–Day14）
- `D:\Develop\UnSky-Agent\skybot-agent\README.md`
- `D:\Develop\UnSky-Agent\skybot-agent\app\mcp\aihot.py`
- `D:\Develop\UnSky-Java\UnSky-Market\UnSky-Market-Frontend\src\components\SkybotChatWidget.vue`
