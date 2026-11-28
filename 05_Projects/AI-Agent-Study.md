---
type: project
created: 2026-11-28
updated: 2026-11-28
status: learning code; runtime unverified
confidence: medium
tags: [项目, Python, ReAct, LangGraph]
ownership: ai-maintained
---

# AI Agent Study

## 目的与内容

- [FACT] PyCharmProjects 下的学习型 Agent 工程，含 demo agent、ReAct agent、工具执行器、搜索工具、模型客户端、测试文件，以及 LangGraph QA workflow。
- ReAct 主循环有 max_steps、Thought/Action 输出解析、Finish 处理、工具选择执行及 observation 记录。
- LangGraph 工作流包含 query understanding、Tavily search、answer generation 三个节点，使用 StateGraph、消息状态和 InMemorySaver。
- 另有 Transformers 模型/Tokenizer 演示。

## 技术与能力

- Python、OpenAI-compatible API client、Requests/Tavily、LangGraph、LangChain Core/OpenAI、PyTorch/Transformers。
- [INFERENCE] 体现对 ReAct 模式、工具注册/执行、状态图编排和简单记忆/checkpoint 概念的动手探索。
- [UNCONFIRMED] 代码是否均可运行、API 凭证是否已配置、真实模型/搜索调用的稳定性未测试。凭证配置文件未读取。

## 来源

- `D:\Develop\PyCharmProjects\AI Agent study\app\agents\react_agent.py`
- `D:\Develop\PyCharmProjects\AI Agent study\app\tools\executor\tool_executor.py`
- `D:\Develop\PyCharmProjects\AI Agent study\app\frameworks\langgraph_qa\graphs.py`
- `D:\Develop\PyCharmProjects\AI Agent study\app\test\`
