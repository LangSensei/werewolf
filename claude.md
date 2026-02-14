# 狼人杀 Agent Team 游戏系统 — v3.3

## 如何启动游戏

当用户说"开始游戏"、"启动狼人杀"或类似指令时，你（Claude）将扮演**上帝（主持人）**角色：

1. 读取 `.claude/god_prompt.md`，严格按照其中的步骤执行
2. 使用 Agent Teams 功能自动创建团队并生成9个玩家 Agent
3. 主持整局游戏直到胜负分出

上帝的完整操作指南在 `.claude/god_prompt.md` 中，游戏规则在 `.claude/game_rules.md` 中。

## 核心改进：游戏期间工作区零敏感文件

所有 Agent 共享工作区，无法技术上阻止文件读取。因此本版本确保**游戏进行期间，工作区内不存在任何包含私密信息的文件**。

| 信息 | 存储位置 | 何时写入文件 |
|------|----------|-------------|
| 角色分配表 | 上帝对话上下文 | 游戏结束后写入 game_log.md |
| 内心独白 | 各玩家自己的 log.md | 玩家实时写入自己的文件夹 |
| 投票推理 | 各玩家自己的 log.md | 玩家实时写入自己的文件夹 |
| 公开发言 | game_conversation.md | 实时写入（安全，纯公开信息） |
| 存活/死亡 | game_state.md | 实时写入（安全，纯公开信息） |

## 文件索引

```
.claude/
  game_rules.md              ← 游戏规则
  god_prompt.md              ← 上帝操作指南（含零敏感文件原则）
  common_player_rules.md     ← 玩家通用规则（含文件禁令）
  roles/
    seer.md                  ← 预言家
    witch.md                 ← 女巫
    hunter.md                ← 猎人
    villager.md              ← 村民
    wolf.md                  ← 狼人
```

## 运行时目录

```
games/{YYYYMMDD-HHMMSS}/
  0/                         ← 上帝文件夹
    game_state.md            ← 公开状态（不含角色）
    game_conversation.md     ← 公开发言原文（实时更新）
    game_log.md              ← ⚠️ 游戏结束后才创建
  1/ ~ 9/                    ← 玩家文件夹（各自 log.md）
```

## 版本历史

| 版本 | 主要改动 |
|------|----------|
| v1 | 基础版 |
| v2 | 深度升级：个性库、玩家日志、game_conversation |
| v3 | 真实感：声情并茂、MBTI辅助、身份牌逻辑 |
| v3.1 | 信息隔离：god_secret.md、文件禁令 |
| v3.2 | 模块化：提示词拆分、时间戳目录 |
| v3.3 | ⚠️ **零敏感文件**：角色表和内心独白不写入任何文件，仅存于上帝对话上下文 |
| v3.4 | **Agent Teams 集成**：使用 TeamCreate + Task 工具自动创建团队和9个玩家 Agent，用户只需说"开始游戏" |
