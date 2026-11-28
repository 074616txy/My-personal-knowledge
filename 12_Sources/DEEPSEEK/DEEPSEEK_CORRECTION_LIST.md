# DeepSeek 问题与修改清单

> 用途：逐项列出需要确认、补充、修正的内容，供知识库维护参考。
> 分类：**A 确认准确**（保留）/ **B 需要补充**（正确但不完整）/ **C 需要修正**（错误/过时/不准确）/ **D 需要人工确认**（资料不足以定论）/ **E 新发现**（Codex 未见但有价值）。
> 修改原则：本清单**不直接改动 Codex 正式档案**，仅作为"待办+建议"；真正入库时以新增文件/增量更新的方式进行，不覆盖 Codex 原档。
> 优先级：P0=关键（影响"我是谁/我在哪"的准确认知），P1=重要，P2=可选。

---

## A 类：确认准确（保留）

| # | 涉及文件 | 当前记录 | 结论（经核实） | 依据 |
|---|---|---|---|---|
| A1 | `TECHNICAL_OVERVIEW` | Java/SpringBoot/MyBatis/MySQL/前端/异步 Python/Agent 等技术判断 | **准确、无夸大**，且诚实区分"有实践 vs 熟练未验证" | 逐目录核实：UnSky-Market 69 个 Java 全分层、AI-Headline 异步工程、Agent 真实框架、42 个 Vue 等全部吻合 |
| A2 | `UnSky-Market.md` | 技术栈、模块、功能、认证方式 | 与代码逐项吻合 | `Unsky-backend\src\main\java\com\Market\{user,cert,product,order,...}` 控制器/服务/实体/持久层齐全；"统一返回/异常、JWT 拦截器、从 Token 解析归属"均属实 |
| A3 | `AI-Headline.md` | FastAPI/SQLAlchemy2 async/MySQL/Redis async/Pydantic v2 | 准确 | README 255 行 + `cache/news_cache.py` + `config/db_confing.py` 存在，前端 15 个 .vue |
| A4 | `Skybot-Agent.md` | marketbot + skybot-agent 两目录、工具循环、MCP | 准确 | 结构与 14 篇随笔存在 |
| A5 | `UnSky-Game.md` | Godot 早期原型、非完整游戏 | 准确 | 仅 1 个 player.gd(CharacterBody2D) |
| A6 | `AI_COLLABORATION_PRACTICE` | AI 为合作者、人主导架构 | 准确且被多份一手档案印证 | Journey/交接文档/skyron 档案口径一致 |

---

## B 类：需要补充（正确但不完整）

| # | 涉及文件 | 当前记录 | 建议补充 | 优先级 |
|---|---|---|---|---|
| B1 | `PERSONAL_TIMELINE` | 停在 2026-06 前后 | 补"阶段 3/4"：简历、投递上百份、4-5 响应、1 次全栈面试失败、空白/重启阶段 | **P0** |
| B2 | `MY_PERSONAL_PROFILE` / `PERSONAL_TIMELINE` | 无 GitHub 足迹 | 补充两个 GitHub 仓库（`github.com/074616txy/UnSky-Market.git`、`github.com/074616txy/skybot-agent.git`）及"代码公开/t带仓库"这一事实 | P0 |
| B3 | `TECHNICAL_OVERVIEW` | Python Agent 能力 | 补"亲手编写 DSH 插件 topic-branch"（会话主题拆分/学习项目交接助手）作为软件工程实脚印 | P1 |
| B4 | `CREATIVE_INTERESTS` / `TECHNICAL_OVERVIEW` | 自动化管线未单列优势 | 补"图片→豆包→CSDN 自动发布"管线 + 真实发布过博客（911 行 Java、署名天下云、csdnimg 图） | P1 |
| B5 | `LEARNING_OVERVIEW` / `KNOWLEDGE_MAP` | 无 Docker 独立线 | 补 `LearningNotes\Skyron-Learning-Journey\Docker 基础篇`（Docker 入门/随笔） | P2 |
| B6 | 个人档案 | 未知 MBTI/动机机制 | 如需可补 ENTP 自述、内在成就感驱动、动力断链机制（以本人自述为准，非诊断） | P2 |

---

## C 类：需要修正（错误/过时/不准确）

| # | 涉及文件 | 当前记录 | 问题 | 建议修正 |
|---|---|---|---|---|
| C1 | 全局路径 | `D:\Develop\My-Personal-Knowledge-Base`（任务描述 & UPDATE_LOG） | **该路径不存在**；真实知识库在 `D:\Develop\My-Personal-Knowledge` | 更正指向真实路径，避免后续误导入 |
| C2 | `MY_PERSONAL_PROFILE` / `PERSONAL_TIMELINE` | "年级口径为大二"（源自 2026-05-07 档） | 更新的 skyron-profile 自述"本科大三"；知识库当前口径偏旧 | 引入"按时间演进的年级"机制：保留历史大二，明确当前口径为大三并打时间戳 |
| C3 | `MY_PERSONAL_PROFILE` | 当前阶段隐含"在校学习期" | 实际当前为"求职受挫后的空白/重启期" | 更新"当前状态"字段为求职/重启阶段 |
| C4 | `PERSONAL_TIMELINE` | 未含求职失败 | 一次强面试失败是主要情绪触发点（本人自述），是重大节点 | 加入该事件并在画像中体现其影响 |

> 说明：本清单是"建议修改"，不是执行命令；是否需要将 C 类写入正式档案需由你本人决定（按需求不擅自改 Codex 原档）。

---

## D 类：需要人工确认

| # | 涉及文件 | 待确认内容 | 建议 |
|---|---|---|---|
| D1 | `PROJECT_OVERVIEW`/相关卡片 | 公网部署 http://118.31.40.151 当前是否仍在线可访问 | 手动访问确认；若已下线标 [OUTDATED] |
| D2 | `PROJECT_OVERVIEW` | 两个 GitHub 仓库当前是否公开/完整 | 核对链接与内容 |
| D3 | `LEARNING_OVERVIEW` | **苍穹外卖实际学到哪一步**：旧档 Day05 vs 结算自述"除微信小程序外全部完成"+黑马点评 | 以本人确认为准，消除口径冲突（若确已完成，属 B/C 修正） |
| D4 | `MY_PERSONAL_PROFILE` | 当前年级/学期/在校状态；是否仍求职/实习 | 补全现状 |
| D5 | `TECHNICAL_OVERVIEW` | Redis 自主掌握程度（代码仅两处防御式缓存：分类列表缓存+浏览量，含 DB 回退） | 需本人评估是"会用 Redis"还是"已掌握缓存体系" |
| D6 | `KNOWLEDGE_MAP` | 算法/LeetCode 真实体量（当前仅 2 个源文件，自述 20+ 题） | 补充去向/数量以便准确校准 |
| D7 | 个人画像 | "选择困难""追求新鲜感"是否稳定长期特质（仅出现数次） | 时间观察，暂不定性 |

---

## E 类：新发现（Codex 未见但有价值）

| # | 内容 | 证据 | 价值 |
|---|---|---|---|
| E1 | **更新的个人档案 skyron-user-profile.md**（派生自 DeepSeek 深访） | `D:\Develop\Deepseek-talk\skyron-user-profile.md` | 最完整、最新的一手画像：人生阶段/求职受挫/重启/动机/GitHub/大三/ENTP 等大量缺失信息。是本次最重要新发现。 |
| E2 | DSH 插件源码（会写客户端插件） | `D:\Develop\Deepseek-talk\topic-branch\` | 真实软件工程脚印，提升"后端+AI+插件化"能力认知 |
| E3 | 真实 CSDN 发布记录（非仅脚本） | 911 行笔记含 csdnimg URL、署名"天下云" | 证明自动化管线真用过、输出真落地 |
| E4 | Redis 面试自述 vs 代码差异 | 面试复盘称"热点商品/详情缓存"，代码仅分类列表缓存+浏览量 | 自我呈现略高于代码实际（分类+浏览量），建议校准到真实实现，避免面试被追问时不一致 |
| E5 | "有计划未落地"签名 | AI-Learning-System 大量 2026-05 初始化占位、Self-introduction.md 空文件、多个空目录 | 反映"框架搭建强、持续沉淀待加强"的真实行为习惯 |

---

## 附：建议执行的优先级顺序

1. **P0**：B1（时间线补求职重启）、B2（补 GitHub）、C1（修路径）、C2/C3（年级与现状更新）、C4（补面试失败节点）——这些直接影响"我是谁/我在哪"。
2. **P1**：B3（插件能力）、B4（自动化管线）、D1/D2/D3（公网/GitHub/苍穹外卖待确认）、E4（Redis 口径校准）。
3. **P2**：B5（Docker 线）、B6（MBTI/动机补录）、D5-D7、E1-E3/E5 沉淀。

> 再次强调：本清单仅供维护参考，**未经你确认，不写入 Codex 正式档案、不修改任何原始文件**；正式入库建议以新增/增量文件承载。