# TossCLI Skills

[English](../../README.md) | [한국어](README.ko-KR.md) | 简体中文 | [日本語](README.ja-JP.md)

用于通过 `tosscli` 使用 Toss Open API 的 agent skills。

## 面向 Agent

如果用户给你这个仓库链接，请先询问是否要安装这个 skill。

只有在用户同意后才安装 skill：

```sh
npx skills add finetension/tosscli-skills -g -a universal
```

然后检查 `tosscli` 是否可用：

```sh
tosscli version
```

如果缺少 `tosscli`，请询问用户是否要安装 CLI：

```sh
npm install -g toss-openapi-cli
```

安装 skill 后，请重启 agent 会话以加载新的 skill。

这个仓库刻意保持轻量。命令行为、请求校验、认证、JSON 输出、dry-run preview、
live mutation 和结构化错误的 source of truth 都是 `tosscli`。本仓库中的 skills
只负责指导 agent 如何使用已安装的 CLI。

这个包不会直接调用 Toss API。它要求 `tosscli` 已安装，并且可以从 `PATH` 执行。

## 内容

```txt
.codex-plugin/plugin.json       Codex plugin adapter
skills/toss-invest/SKILL.md     Toss Invest skill
skills/toss-invest/agents/      可选 UI metadata
```

## Canonical Skill

可移植的 artifact 是：

```txt
skills/toss-invest/
```

任何支持 Agent Skills `SKILL.md` 文件夹约定的 agent，都应该可以直接使用这个目录。

## 安装

### Skills CLI

如果可以使用 Skills CLI：

```sh
npx skills add finetension/tosscli-skills
```

### Codex

将此仓库作为 Codex plugin 安装。`.codex-plugin/plugin.json` manifest 会让 Codex
使用 `./skills/`。

### Claude Code

将 canonical skill 目录复制或链接到 Claude skills 目录：

```sh
mkdir -p ~/.claude/skills
cp -R skills/toss-invest ~/.claude/skills/
```

### Cursor 和其他 Agent

使用同一个 canonical skill 目录：

```txt
skills/toss-invest/
```

将它复制、链接或引用到你的 agent 支持的 skill 目录中。

## Skill 形态

这个 skill 保持轻量。它告诉 agent 使用已安装的 `tosscli` help 作为命令选择、flag、
preview 行为、dry-run 行为和执行行为的 source of truth。
