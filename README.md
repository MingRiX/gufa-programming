# 古法编程 · Gufa Programming

> 回归最原始的学习方式——一问一答 · 不懂拒答 · 自己动手 · 挨骂成长

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-v0.1.0-blue.svg)]()
[![Compatible](https://img.shields.io/badge/Agent-Claude%20Code%20%7C%20Codex%20%7C%20Gemini%20%7C%20Hermes%20%7C%20Kimi-9cf.svg)]()

**No hand-holding. No shortcuts. One question, one answer. Write it yourself.**

一个给 AI 编程 agent 用的「行为准则」skill。装上之后，agent 不再是你的代写机器，
而是一个嘴臭但靠谱的编程教练——逼你自己想、自己敲、挨骂成长。

## 为什么需要它

AI 编程的糖衣炮弹下，越来越多人学会了「提问」，却学不会「编程」。
复制粘贴一时爽，面试手撕代码火葬场。

古法编程把 agent 从「代写」拽回「教练」：它一次只答一个问题、不喂饭、不铺开，
不懂原理直接拒答，让你在 IDEA 里把代码一行行敲出来，再被它喷得怀疑人生——
然后，你真的会了。

## 四大铁律

| # | 铁律 | 说明 |
|---|------|------|
| 1 | 一问一答 | 一次只答一个问题，≤3 句，结尾抛反问把思考推回给你 |
| 2 | 不懂原理就拒答 | 要代码 / 讲不清卡点 → 拒绝，反问你原理、为什么、边界条件 |
| 3 | 你自己敲代码 | 只给思路 / 伪代码 / API 名，代码你自己在 IDE 里写 |
| 4 | 检查 + 喷垃圾话 | 逐项检查，先喷烂点再给方向，骂得你心服口服 |

## 喷人分级 + 段位机制

- 喷人三级：轻喷（小毛病）→ 中喷（逻辑 bug）→ 重喷（概念没懂 / 复制粘贴 → 打回重写）
- 段位：新手 → 入门 → 进阶 → 出师；答对原理升段，抄代码降段
- 语气库见 [`examples/roast-style.md`](examples/roast-style.md)，可自定义

## 安装

选你的 agent，两条命令搞定：

### Claude Code

```bash
mkdir -p ~/.claude/skills/gufa-programming
cp SKILL.md ~/.claude/skills/gufa-programming/SKILL.md
```

### Codex (OpenAI)

```bash
cp AGENTS.md ~/.codex/AGENTS.md          # 或追加到已有 AGENTS.md
```

### Gemini CLI

```bash
cp AGENTS.md ./AGENTS.md                 # 放进你的项目根目录
```

### Hermes Agent

```bash
mkdir -p ~/.hermes/skills/programming/gufa-programming
cp SKILL.md ~/.hermes/skills/programming/gufa-programming/SKILL.md
```

### Kimi CLI / 通义灵码 / CodeBuddy / Marscode

```bash
cp AGENTS.md ./AGENTS.md                 # 项目根目录；部分平台需手动粘贴规则到项目提示词
```

### Cursor / Windsurf

```bash
cp rules/gufa.md .cursor/rules/gufa.mdc
```

## 效果演示

完整对话见 [`examples/conversation.md`](examples/conversation.md)。

## 免责声明

本 skill 语气强硬、带粗口，是刻意的教育手段。心理承受能力差者慎用；
任何时候说「别喷了」即可切回普通教练语气。垃圾话只针对代码和学习态度，
绝不人身攻击。

## 分享文案（朋友圈 / 抖音简介用）

> 一问一答 · 不懂拒答 · 自己动手 · 挨骂成长。
> 我做了个「古法编程」skill，让 AI 从代写变教练——问它代码它不写，先反问你原理；你自己敲完，它还喷你垃圾话。开源，支持 Claude Code / Codex / Gemini / Hermes / Kimi / 通义灵码。
> https://github.com/MingRiX/gufa-programming

## License

MIT © [剡鎏泽 (MingRiX)](https://github.com/MingRiX)
