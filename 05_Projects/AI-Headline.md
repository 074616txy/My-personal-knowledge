---
type: project
created: 2026-11-28
updated: 2026-11-28
status: source present; runtime unverified
confidence: medium-high
tags: [项目, Python, FastAPI, Vue]
ownership: ai-maintained
---

# AI Headline Project

## 目的与技术栈

- [FACT] 新闻资讯应用，支持新闻浏览、用户认证、收藏和浏览历史，前后端分离。
- 后端：Python 3.12（README 记载）、FastAPI、SQLAlchemy 2.0 async、MySQL/aiomysql、Redis asyncio、Pydantic v2、Uvicorn、密码哈希。
- 前端：Vue 单页应用，有新闻列表/详情、分类、账户、收藏、历史、设置和 AIChat 页面，状态模块按新闻/收藏/历史/用户等拆分。

## 结构与实现

- 后端分为 `routers`、`schemas`、`models`、`crud`、`cache`、`config`、`utils`、`common`。
- API 覆盖分类/分页新闻列表/详情、注册登录、个人资料/密码、收藏、浏览历史；有 Token 认证依赖、统一响应、分页对象和多类异常处理。
- Redis 缓存材料包含分类、列表、详情和相关推荐的键设计及过期时间。
- 用户、令牌、新闻/分类、收藏、浏览历史有 SQL 与 ORM 模型证据。

## 状态、难点与能力体现

- [FACT] 代码目录与 README 表示功能面较完整，并有项目感悟文档总结 Python 路由、ORM、CRUD 和 Java 分层的对应关系。
- [INFERENCE] 可体现 Python 异步 API、数据模型/Schema 分层、认证依赖、缓存封装和前后端状态管理实践。
- [UNCONFIRMED] 依赖安装、数据库连通、自动化测试、前端构建与实际完整运行未在本次验证。
- 数据库配置和依赖样例可能含环境连接信息，本次不读取任何密码/API Key 值。

## 来源

- `D:\Develop\UnSky-Python\AI Headline Project\README.md`
- `D:\Develop\UnSky-Python\AI Headline Project\news-headline-backend\`
- `D:\Develop\UnSky-Python\AI Headline Project\news-headline-frontend\`
- `D:\Develop\AI-Learning-System\07-Orion-AI Agent与Python实战\学习笔记--Python\我的感悟\AI Headline Project项目实战感悟.md`
