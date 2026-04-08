# crush-chat

Say what you feel without losing your dignity.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Chinese](https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-blue.svg)](README.md)
[![Codex](https://img.shields.io/badge/Codex-Supported-black.svg)](README_EN.md#installation)
[![Claude%20Code](https://img.shields.io/badge/Claude%20Code-Supported-orange.svg)](README_EN.md#installation)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Supported-6f42c1.svg)](README_EN.md#installation)

[Chinese](README.md)

A playful chat coaching skill for people who want to flirt, reply, and move things forward without sounding needy.

It supports both pasted chat text and uploaded chat screenshots by default.

## Installation

### Codex

Clone this repository into your skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/aixngg/crush-chat-skill.git ~/.codex/skills/crush-chat
```

### Claude Code

Clone this repository into your skills directory:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/aixngg/crush-chat-skill.git ~/.claude/skills/crush-chat
```

### OpenClaw

Clone this repository into your global OpenClaw skills directory:

```bash
mkdir -p ~/.openclaw/skills
git clone https://github.com/aixngg/crush-chat-skill.git ~/.openclaw/skills/crush-chat
```

If OpenClaw is already installed, you can also install from GitHub directly:

```bash
openclaw skills install github:aixngg/crush-chat-skill
```

Restart your session or reload the skills directory after installation.

## Core Principles

- Compliment, but do not beg
- Flirt, but do not pressure
- Be proactive, but do not lose composure
- Be excited for a second, but do not lose your dignity

## Modes

- `analyze`: read the signal and tell you whether the situation is worth pushing
- `message`: give you a reply you can send right away, plus the reasoning
- `upgrade`: warm the chat up without jumping too fast
- `invite`: turn the momentum into a light, natural invitation
- `crisis`: handle cold replies, awkward turns, and low-interest situations
- `progress`: judge whether you are in the ice-breaking stage, comfort stage, flirt stage, invite window, or cooldown stage

## Signature Commands

- `醒醒` (`wake-up`): translate the current situation into plain language when you are obviously getting carried away
- `收手` (`back-off`): generate a graceful retreat when the other side is clearly cold

## Quick Start

1. Say whether you are a man or a woman.
2. Say whether you are chatting with your crush or your prince charming.
3. Pick a mode, paste the chat history, or upload a chat screenshot.
4. If you do not specify a style, the default is the playful style.
5. If you cannot read the situation, type `醒醒`; if you decide to stop pushing, type `收手`.

If screenshots are more natural for you, you can also trigger it like this:

```text
I am a man chatting with my crush.
Mode: message
Style: playful
Treat this screenshot as the input and help me write one reply.
```

Include the most recent few turns in the screenshot, and do not send only the last line, or the situation can be misread too easily.

## Safety Boundaries

- No PUA
- No manipulation
- No spammy chasing
- No guilt-tripping
- No fake identity, fake resources, or fake personal history

This skill helps you express interest, not throw away your dignity.

## Project Structure

The public GitHub release stays intentionally lightweight and includes only the files needed to install and understand the skill:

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

- `SKILL.md`: the entry point that defines the core behavior, modes, and boundaries
- `references/`: scenes, styles, decision logic, output contract, and example library
- `README.md` / `README_EN.md`: installation, usage, and the public landing page

---

## Notes

- Input quality determines output quality: real chat logs or screenshots with context are better than a short manual summary
- Include the most recent few turns in screenshots, not just the final line, or the situation can be misread
- This skill follows the rule "show interest without losing dignity" and will prefer a graceful retreat in low-interest situations
- This project is for expressing interest and reading signals, not for harassment, manipulation, or guilt-tripping

---

<p align="center">
  MIT License © <a href="https://github.com/aixngg">aixngg</a>
</p>
