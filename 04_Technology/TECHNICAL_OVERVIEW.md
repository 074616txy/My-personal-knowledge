---
type: technical-overview
created: 2026-11-28
updated: 2026-11-28
status: evidence-based
confidence: mixed
tags: [技术能力, 技能地图]
ownership: ai-maintained
---

# 技术能力总览

“代码/项目出现”表示有实践证据，不自动表示熟练掌握。近期能力应通过无资料复现、讲解和测试重新验证。

| 技术方向 | 资料证据 | 当前可下结论 | 可信度/边界 |
|---|---|---|---|
| Java | 78 个 Java 源文件在 UnSky-Java，233 个在 IdeaProjects；Java 后端项目与学习笔记 | 有 Java 语法练习及 Spring Boot 业务开发实践 | [FACT] 实践可确认；[UNCONFIRMED] 熟练度 |
| Spring Boot / Web 后端 | UnSky Market Maven 多模块、Controller/Service/Mapper/DTO/VO；Skybot Java 接口 | 实际使用分层开发、REST API、JWT 拦截认证 | 不等于框架底层原理已掌握 |
| MyBatis-Plus | Maven 配置、Mapper/Service、业务代码，项目说明 | 有 ORM/CRUD 项目实践 | 索引、事务、查询优化深度待测 |
| MySQL / SQL | 数据库初始化脚本、按天 schema、查询/订单实现、部署日志 | 设计和使用多张业务表，执行 SQL 测试 | 数据库原理及高级优化待验证 |
| Redis | Java 项目依赖，AI Headline 缓存代码/配置，苍穹外卖笔记 | 有缓存接入/缓存逻辑材料 | 一致性、穿透/击穿/雪崩等掌握未知 |
| 前端 | Vue 3 + TypeScript + Vite + Element Plus + Pinia 的 UnSky 前端；Vue 3 新闻项目 | 有页面、API 封装、路由、状态管理代码 | 个人承担比例和独立开发程度待确认 |
| Python | 94 个 .py 文件于 PyCharmProjects，27 个在 UnSky-Python，Agent 项目源码 | 有基础练习、应用项目和 FastAPI 实践 | 语言熟练度待测 |
| FastAPI / SQLAlchemy / Pydantic | AI Headline 项目分层、异步路由、模型、schema、CRUD、异常处理 | 有较完整 Python 后端应用实践 | 运行状态与测试覆盖需现场确认 |
| AI Agent | ReAct Agent、LangGraph StateGraph、Skybot 工具循环、会话记忆和业务工具 | 从教学型示例到与业务项目联动均有实践材料 | 不代表生产级 Agent 或框架专家 |
| MCP | skybot-agent 有 MCP Client 与 AIHOT 工具转换实现 | 有客户端/工具适配代码 | 部署稳定性、协议覆盖和当前使用状况待验证 |
| 自动化 | Playwright 文档、CSDN 发布脚本与技能说明 | 有浏览器自动化知识材料和脚本资产 | 自动化流水线当前可运行性未测；会话状态文件未读取 |
| 算法/数据结构 | MergeSortTest、排序比较、集合链表练习、LeetCode 两个源文件；本人旧述 20+ 题 | 有排序与题目练习经历 | 数量和当前解题能力是历史自述/待验证 |
| Docker / Nginx / Linux | Docker 笔记、compose、UnSky 部署日记记载云端 Docker、容器、Nginx 排障 | 有部署实操记录 | 当前资源状态与独立排障能力待确认 |
| Godot / GDScript | Godot 4.6 项目配置、CharacterBody2D 脚本、场景和素材 | 完成/保存了极简 2D 移动原型结构 | 证据范围小，属于初步探索 |
| 网络/计算机组成 | Nova 网络笔记、Logisim 电路实验和教材资料 | 接触过理论/实验资料 | 是否完成、掌握程度不确定 |

## 代码实践深度的校准原则

- [FACT] “有代码”与“有学习/部署记录”都只证明相应实践曾发生。
- [UNCONFIRMED] 代码中第三方框架脚手架或 AI 协助部分，没有可靠逐行归属记录，不能推定全由本人独立完成。
- [INFERENCE] 最有效的能力核验对象是 UnSky Market 的认证、商品/订单链路和 Skybot 数据调用链，因为文档和真实代码较完整。

## 相关项目

[[UnSky-Market]] · [[AI-Headline]] · [[Skybot-Agent]] · [[AI-Agent-Study]] · [[UnSky-Game]] · [[Java-Python-Practice]]
