# 舔狗.skill

不教你跪舔，只教你把喜欢说出口。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![English](https://img.shields.io/badge/README-English-blue.svg)](README_EN.md)
[![Codex](https://img.shields.io/badge/Codex-Supported-black.svg)](README.md#安装)
[![Claude%20Code](https://img.shields.io/badge/Claude%20Code-Supported-orange.svg)](README.md#安装)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Supported-6f42c1.svg)](README.md#安装)

[English](README_EN.md)

一个带骚气包装的聊天陪练 skill，帮你先看信号、再定策略、最后给回复；可以舔，但不卑微。

默认既支持用户直接粘贴聊天文本，也支持上传聊天截图。

## 安装

### Codex

在技能目录中放入本仓库：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/aixngg/crush-chat-skill.git ~/.codex/skills/crush-chat
```

### Claude Code

在技能目录中放入本仓库：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/aixngg/crush-chat-skill.git ~/.claude/skills/crush-chat
```

### OpenClaw

全局安装到 OpenClaw 技能目录：

```bash
mkdir -p ~/.openclaw/skills
git clone https://github.com/aixngg/crush-chat-skill.git ~/.openclaw/skills/crush-chat
```

如果你已经装好了 OpenClaw，也可以直接从 GitHub 安装：

```bash
openclaw skills install github:aixngg/crush-chat-skill
```

安装完成后，重启会话或重新载入技能目录即可。

## 核心原则

- 可以夸，不可以跪
- 可以撩，不可以逼
- 可以主动，不可以失态
- 可以上头一秒，不可以掉价到底

## 模式菜单

- `analyze`：先看聊天信号，再告诉你这局值不值得推
- `message`：直接给你一条能发出去的话，并解释为什么这么回
- `upgrade`：把普通聊天轻轻推向暧昧，不一步跨太大
- `invite`：把见面邀约说得自然、轻松、可退
- `crisis`：处理冷淡、敷衍、断联和翻车后的体面收口
- `progress`：判断当前阶段是破冰期、熟悉期、暧昧期、邀约窗口还是降温期

## 标志性交互

- `醒醒`：把当前聊天局势翻译成人话，适合用户明显上头时使用
- `收手`：直接输出体面撤退版本，适合低意愿或连续冷淡场景

## 快速开始

1. 先说明自己是男生还是女生。
2. 再说明你在和女神还是男神聊天。
3. 选择模式，直接贴聊天记录，或直接发聊天截图。
4. 如果没指定风格，默认使用 `骚话型`。
5. 如果局势看不懂，直接输入 `醒醒`；如果决定不追了，直接输入 `收手`。

可直接这样用：

```text
我是男生，在和女神聊天。
模式：analyze
风格：双层型
聊天记录：
她：哈哈
她：最近有点忙
我：那你先忙
她：嗯嗯
帮我看看还有没有必要继续推。
```

如果你更习惯直接发截图，也可以这样触发：

```text
我是男生，在和女神聊天。
模式：message
风格：骚话型
把这张聊天截图当作输入，帮我回一句。
```

截图尽量包含最近几轮上下文，不要只截最后一句，不然很容易误判气氛。

## 风格对照

同一条输入，会按三种风格给出不同结果：

- `军师型`：稳、准、会拆局，优先保证节奏和分寸
- `骚话型`：更有梗、更会整活，适合截图传播
- `双层型`：先给一句有意思的话，再认真解释为什么这样回

## 安全边界

- 不教 PUA
- 不教操控
- 不教死缠烂打
- 不教情绪绑架
- 不教编造身份、资源或经历

这个 skill 帮你表达喜欢，不帮你丢掉体面。

## 项目结构

当前 GitHub 首发版保持轻量，只保留真正需要安装和理解 skill 的文件：

```text
crush-chat-skill/
├── README.md
├── README_EN.md
├── SKILL.md
├── LICENSE
├── .gitignore
└── references/
    ├── scenes.md
    ├── styles.md
    ├── decision-logic.md
    ├── safety.md
    ├── output-contract.md
    └── examples.md
```

- `SKILL.md`：skill 入口，定义整体行为、模式和边界
- `references/`：场景、风格、决策逻辑、输出格式和样例库
- `README.md` / `README_EN.md`：安装说明、使用方式和公开展示页

---

## 注意事项

- 输入质量决定输出质量：真实聊天记录或带上下文的聊天截图，优先于只写一句主观描述
- 截图尽量包含最近几轮对话，不要只截最后一句，不然很容易误判气氛
- 这个 skill 默认遵循“可以舔，但不卑微”，低意愿场景会优先建议体面收缩
- 本项目用于帮助表达喜欢和理解聊天信号，不用于骚扰、操控或情绪绑架

---

<p align="center">
  MIT License © <a href="https://github.com/aixngg">aixngg</a>
</p>
