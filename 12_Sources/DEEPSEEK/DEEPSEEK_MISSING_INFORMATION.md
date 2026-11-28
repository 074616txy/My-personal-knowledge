# DeepSeek 遗漏信息清单

> 记录 Codex 知识库可能遗漏的重要信息、尚未确认的经历、以及需要补充的资料。
> 每条都给出**原始文件路径/证据**，不凭猜测提出补充。
> 隐私说明：凡涉真实姓名原文字段、密钥、会话日志，本文件只记路径与"存在"，不粘贴原文。

---

## 一、最重大遗漏：更新的个人档案 `skyron-user-profile.md`

- **原始路径**：`D:\Develop\Deepseek-talk\skyron-user-profile.md`（172 行 / 12 KB）
- **为什么被遗漏**：Codex 扫描时**明确跳过**了 `Deepseek-talk` 目录（其扫描约定"未读取 Deepseek-talk"）；而该文件恰是**信息最集中、日期最新**的一份完整个人深访档案。
- **遗漏的关键内容**：
  1. **当前人生阶段**：求职受挫后的"空白/摆烂 → 重启待发"阶段，知识库完全未覆盖。
  2. **求职经历**：完成简历、投递上百份 → 4-5 个响应 → 1 次全栈面试失败。都未记录。
  3. **年级口径**：自述"本科大三"（知识库/旧档案口径为大二）。
  4. **两个 GitHub 仓库**：`https://github.com/074616txy/UnSky-Market.git`、`https://github.com/074616txy/skybot-agent.git`（知识库从未提及任何 GitHub 足迹）。
  5. **MBTI 自述 ENTP**、完整动机模型（内在成就感、动力断链、新鲜感+群像点火）、沟通边界（当面批评可、背刺/被冤枉是雷区）。
  6. **自我提升方向**：英语（想成为 speaker，六级为近期门槛）、健身自律（工作后启动）。
  7. **笔记体量**：约 35 万字笔记 + 博客。
  8. **真实姓名线索**：简历文件名 `吴自胜-Java后端开发实习生.pdf`（路径 `C:\Users\15\Desktop\新建文件夹\`）。
- **建议**：作为**更新的个人档案来源**纳入审核；当前对本人现状的判断应以它为准（并及时更新）。→ 专题分析见 `DEEPSEEK_PERSONAL_ANALYSIS.md`。

---

## 二、其他被遗漏/低估的事实

| 类别 | 内容 | 证据路径 | 建议 |
|---|---|---|---|
| 能力遗漏（会写插件） | 用户亲手编写了一个 **DSH/Cordis 客户端插件** `@local/dsh-topic-branch`（按会话拆分主题 + 学习项目交接助手，含 storageDomain 持久化/webServer 路由/系统提示注入），注释质量高 | `D:\Develop\Deepseek-talk\topic-branch\`（index.js~328 行 + client.js + README + locale/zh,en.json） | 是真实软件工程脚印，作为"用户会自己写插件/工具"的证据补充能力画像 |
| 能力低估（自动化管线） | 图片草稿 → 豆包 AI 整理 → CSDN 自动发布 的完整 Playwright 自动化管线，且含 `csdnimg.cn` 图片 URL 的笔记证明**真实发布过**（911 行 Java 博客，署名"天下云"） | `D:\Develop\AI-Study\AI-Knowledge\My-Skills\Automation\Skills\auto_post_csdn\README.md`；`D:\Develop\LearningNotes\Back-end-Learning-Notes\双非大二冲 Java 后端实习.md` | 自动化/输出能力应被单独作为一项优势呈现 |
| 学习补充（Docker） | 存在一条独立的 "Skyron-Learning-Journey" 笔记线，含 Docker 入门理解 + 随笔 | `D:\Develop\LearningNotes\Skyron-Learning-Journey\Docker 基础篇\` | 知识库 README/技术清单未提及这条线 |
| 结构遗漏（自我介绍空文件） | `Persional-Ip-Planing\myself\Self-introduction.md` 为**空文件（0 行）**——用户有 IP 规划目录，但自我介绍本体从未填写 | `D:\Develop\Myself\Persional-Ip-Planing\myself\Self-introduction.md` | "有计划未落地"本身值得在个人档案中作为现状记录 |
| 结构事实（建过未持续维护） | AI-Learning-System 庞大的"班主任/学科/复习调度"框架**多数停留在 2026-05 初始化或空白**（交接文档已自认） | `D:\Develop\AI-Learning-System\`（`00-Aegis-班主任总控中心\当前学习阶段.md`、`学习进度记录.md` 等均"初始化 0%"） | 应作为"框架搭建能力强、持续沉淀待加强"的行为签名，而非被埋没 |
| 空目录的事实 | AI-Study\AI-Projects 空、UnSky-Python 下 "Report generate bot" 空、99_Archive 空 | 各处路径 | 空容器本身是"有计划未启动"的证据 |
| 跨语言抽象能力 | AI-Headline 反思文档完整映射 Java SpringBoot ↔ Python FastAPI（DB表/Entity-DTO/Mapper/Service/Controller/Result 全表对应），且对缓存穿透/击穿/雪崩有理解 | `D:\Develop\AI-Learning-System\07-Orion-AI Agent与Python实战\学习笔记--Python\我的感悟\AI Headline Project项目实战感悟.md` | 支持"跨语言后端抽象理解"这一能力证据 |

---

## 三、尚未确认、需本人回答的经历

1. **当前公立阶段是否仍在线可访问**（原 http://118.31.40.151 阿里云 ECS 部署）——[UNCONFIRMED]，需用户确认。
2. **两个 GitHub 仓库当前是否公开、内容是否完整**——[UNCONFIRMED]，需用户提供链接核对。
3. **"苍穹外卖学到哪一步"的真正口径**：旧档案至 Day05；结算性自述"除微信小程序外全部完成"、且提到"黑马点评"。缺少统一记录全文，需本人确认实际完成度以消除口径冲突。（见 `DEEPSEEK_CORRECTION_LIST.md` 问题 2）
4. **当前年级 / 学期 / 在校状态**（大三？是否仍在校/实习/求职中）——[UNCONFIRMED]，是修正档案的关键输入。
5. **是否已形成新的推进计划**（重启后准备做哪个"新且有 AI 结合"的小项目）——待用户补充，便于把"重启待发"阶段落地为下一步。
6. **Skyron 个人 IP 是否已对外发布、是否有外部反馈**——证据文件在，外部结果未知。

---

## 四、需要补充的资料（供后续按需补全）

- 求职时间线明细（投递起止、响应类型、失败面试的角色/轮次），用于给时间线补上"阶段 3/4"。
- LeetCode 刷题真实数量与去向（目前仅有 2 个源文件 + 自述"20+ 题"）。
- 英语/六级的当前目标与进展。
- GitHub 仓库的 README/skill 型文档（补充独立编码证据）。
- 若可公开，`UnSky-Market-Myself` 11 篇"项目真心话"日记的阶段性感悟（私密若不适公开则仅作参考积累）。

---

## 五、说明

- 以上均为**新增信息/待确认项**，未写入任何 Codex 正式档案；如需入库，建议以"独立报告"或"补充档案"的新文件形式，而不覆盖 Codex 原档。
- 涉私密内容一律仅指路径、不粘贴原文。