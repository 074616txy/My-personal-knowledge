---
type: project
created: 2026-11-28
updated: 2026-11-28
status: historical completion claimed; current status unverified
confidence: high for artifacts, medium for self-reported outcomes
aliases: [UnSky Market, UnSky-Market]
tags: [项目, Java, SpringBoot, Vue, 校园二手交易]
ownership: ai-maintained
---

# UnSky Market

## 背景与目的

- [FACT] 校园二手交易平台，来自校园二手交易信息分散的观察，服务校园用户。品牌与个人 Skyron/UnSky 相关。
- [FACT] 项目文档目标为独立设计、手工开发并完整上线；项目日记说明项目开发中持续有 AI 辅助。

## 技术栈

- 后端：Java、Spring Boot、Maven 多模块、MyBatis-Plus、MySQL、Redis、JWT、REST API。
- 前端：Vue 3、TypeScript、Vite、Element Plus、Pinia、Vue Router、Axios。
- 部署材料：Docker/Compose、MySQL、Redis、Nginx、Ubuntu 云主机。

## 结构

- 后端父工程 `UnSky-Market-Backend`，模块 `Unsky-backend`、`Unsky-common`，另有数据库 SQL、部署初始化脚本和 docs。
- 后端业务目录可见 `user`、`cert`、`product`、`order`、`review`、`admin`、`skybot`，并有 Controller/Service/Mapper/DTO/VO 等层。
- 前端有 user/admin 页面、API 模块、pinia stores、路由和公共组件。
- 数据库脚本按 day 组织，表涵盖用户、学生认证、商品分类/商品、收藏、购物车、订单、评价、管理员。

## 核心功能与实现

- 用户注册/登录、JWT 身份解析和拦截认证；学生认证申请与管理员审核。
- 商品发布、浏览、搜索/过滤、详情；收藏与购物车。
- 订单创建、按状态查询、取消、卖家发货、买家确认收货。项目日记说明未接支付时通过数据库手工把待付款转待发货。
- 评价/信用、管理员后台以及 Skybot 商品分析入口。
- 用户归属等关键标识由后端从 Token 解析，文档明确指出不能由前端传入 seller/user 身份，订单操作会检查用户角色、所有权与状态。

## 开发难点与学习成果

- [FACT] 日记记载 Maven 多模块拆分、通用返回/异常处理、前后端联调、数据库中文乱码、容器网络中 `localhost` 语义、Nginx 反向代理和部署期间 502 排查。
- [OBSERVATION] 项目从骨架逐步迭代为按业务分模块，个人会维护版本结构说明、业务流程图式说明和阶段复盘。
- [INFERENCE] 项目能体现 Java Web 分层、关系数据建模、JWT 权限上下文、交易状态机思维、前后端联调及基础部署实践。

## 完成度与当前状态

- [FACT] Day11 收尾日记（2026-05-12）称完成项目阶段和公网部署，可通过公网 IP 访问。
- [OUTDATED] 该公网可访问描述仅为当时记录。本次没有连接云资源、启动本地项目或测试外网，当前状态未知。
- [UNCONFIRMED] 代码与日记之间的个人独立贡献比例、测试覆盖、部署是否持续运行均需确认。
- 活动源码根：`D:\Develop\UnSky-Java\UnSky-Market\`。`AI-Learning-System/Archive-归档区/旧笔记/2026-05-14-导入前备份` 下存在历史副本，结构可能过时。

## 后续可验证/改进点

- [INFERENCE] 对照当前代码复现注册登录、学生认证、商品发布和订单状态链路，补充自动化测试和接口权限用例。
- [INFERENCE] 验证订单事务和并发库存/重复提交处理；当前材料不足以确认这些边界已处理。
- [INFERENCE] 核实公网部署与密钥管理现况，并决定图片存储、支付沙箱、缓存一致性等历史待办是否仍有价值。

## 来源

- `D:\Develop\UnSky-Java\UnSky-Market\UnSky-Market-Backend\README.md`
- `D:\Develop\UnSky-Java\UnSky-Market\UnSky-Market-Backend\Unsky-backend\pom.xml`
- `D:\Develop\UnSky-Java\UnSky-Market\UnSky-Market-Frontend\package.json`
- `D:\Develop\UnSky-Java\UnSky-Market\UnSky-Market-Backend\Unsky-docs\UnSky-Market-项目大纲.md`
- `D:\Develop\UnSky-Java\UnSky-Market\UnSky-Market-Backend\Unsky-docs\面试项目复盘.md`
- `D:\Develop\UnSky-Java\UnSky-Market\UnSky-Market-Backend\Unsky-docs\UnSky Market项目日记\`
