---
type: project
created: 2026-11-28
updated: 2026-11-28
status: early prototype
confidence: high for code artifacts
tags: [项目, Godot, 游戏开发]
ownership: ai-maintained
---

# UnSky-Game

## 目标与内容

- [FACT] Godot 项目 `godot-first`，项目配置标记 Godot 4.6、GL Compatibility、1280×720，并设置出生岛主场景。
- 场景含 `BirthIsland.tscn` 与玩家场景，GDScript 玩家继承 `CharacterBody2D`，使用 `Input.get_vector` 读取四方向输入并 `move_and_slide()` 移动，速度默认为 220。
- 另有出生岛、角色和通用道具素材目录。

## 状态与技术体现

- [FACT] 仅发现一个约 7 行的玩家移动脚本和少量场景文件，足以证明 Godot 2D 入门实践，不足以证明完整游戏或高级引擎能力。
- [INFERENCE] 体现将个人创作兴趣转成角色/地图/素材组织和可运行原型的尝试。
- [UNCONFIRMED] 当前场景完整性、输入映射、动画/碰撞/游戏循环是否已实现，未打开 Godot 运行验证。

## 来源

- `D:\Develop\UnSky-Game\godot-first\project.godot`
- `D:\Develop\UnSky-Game\godot-first\scripts\player\player.gd`
- `D:\Develop\UnSky-Game\godot-first\scenes\`
- `D:\Develop\UnSky-Game\游戏素材\`
