# TossCLI Skills

English | [한국어](docs/i18n/README.ko-KR.md) | [简体中文](docs/i18n/README.zh-CN.md) | [日本語](docs/i18n/README.ja-JP.md)

Agent skills for using `tosscli` with Toss Open APIs.

## For Agents

If a user gives you this repository link, ask whether they want you to install
this skill.

Install the skill only after the user agrees:

```sh
npx skills add finetension/tosscli-skills -g -a universal
```

Then check whether `tosscli` is available:

```sh
tosscli version
```

If `tosscli` is missing, ask whether the user wants you to install the CLI:

```sh
npm install -g toss-openapi-cli
```

Restart the agent session after installing the skill so the new skill is
loaded.

This repository is intentionally thin. `tosscli` is the source of truth for
command behavior, request validation, authentication, JSON output, dry-run
previews, live mutations, and structured errors. The skills in this repository
only teach agents how to use the installed CLI.

This package does not call Toss APIs directly. It requires `tosscli` to be
installed and available on `PATH`.

## Contents

```txt
.codex-plugin/plugin.json       Codex plugin adapter
skills/toss-invest/SKILL.md     Toss Invest skill
skills/toss-invest/agents/      Optional UI metadata
```

## Canonical Skill

The portable artifact is:

```txt
skills/toss-invest/
```

Any agent that supports the Agent Skills `SKILL.md` folder convention should be
able to use that directory directly.

## Install

### Skills CLI

Use the Skills CLI when available:

```sh
npx skills add finetension/tosscli-skills
```

### Codex

Install this repository as a Codex plugin. The `.codex-plugin/plugin.json`
manifest points Codex at `./skills/`.

### Claude Code

Copy or link the canonical skill directory into your Claude skills directory:

```sh
mkdir -p ~/.claude/skills
cp -R skills/toss-invest ~/.claude/skills/
```

### Cursor and Other Agents

Use the same canonical skill directory:

```txt
skills/toss-invest/
```

Copy, link, or reference it from the skill directory supported by your agent.

## Skill Shape

The skill stays thin. It tells agents to use the installed `tosscli` help as
the source of truth for command selection, flags, preview behavior, dry-run
behavior, and execution behavior.
