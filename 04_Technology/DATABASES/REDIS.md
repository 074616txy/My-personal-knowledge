---
type: technology
ownership: ai-maintained
created: 2026-11-28
updated: 2026-11-28
tags: [redis, database]
---

# Redis

**代码校准**：UnSky Market `ProductServiceImpl` 可见商品详情浏览量计数使用 `StringRedisTemplate`，异常时回退数据库自增；AI Headline 有新闻分类/列表/详情缓存读写实现。苍穹外卖笔记涉及 String 缓存和营业状态缓存。

DeepSeek 报告指出面试项目复盘中“热点商品/详情缓存”的表述可能比当前代码实现宽。应以具体代码和部署版本为准，不泛化成完整缓存体系掌握。缓存一致性和防穿透/击穿/雪崩能力待本人解释/实测。来源：[[UnSky-Market]]、[[AI-Headline]]、[[DEEPSEEK_CORRECTION_LIST]]。
