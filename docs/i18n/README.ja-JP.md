# TossCLI Skills

[English](../../README.md) | [한국어](README.ko-KR.md) | [简体中文](README.zh-CN.md) | 日本語

`tosscli` で Toss Open API を使うための agent skills です。

## Agent 向け

ユーザーがこのリポジトリのリンクを渡した場合は、この skill をインストールするか
先に確認してください。

ユーザーが同意した場合だけ skill をインストールします。

```sh
npx skills add finetension/tosscli-skills -g -a universal
```

次に `tosscli` が利用できるか確認します。

```sh
tosscli version
```

`tosscli` が見つからない場合は、CLI をインストールするかユーザーに確認してください。

```sh
npm install -g toss-openapi-cli
```

skill をインストールした後は、新しい skill を読み込むために agent session を
再起動してください。

このリポジトリは意図的に薄く保っています。コマンド動作、リクエスト検証、認証、
JSON 出力、dry-run preview、live mutation、構造化エラーの source of truth は
`tosscli` です。このリポジトリの skills は、agent にインストール済み CLI の使い方を
教えるだけです。

このパッケージは Toss API を直接呼び出しません。`tosscli` がインストールされ、
`PATH` から実行できる必要があります。

## 内容

```txt
.codex-plugin/plugin.json       Codex plugin adapter
skills/toss-invest/SKILL.md     Toss Invest skill
skills/toss-invest/agents/      任意の UI metadata
```

## Canonical Skill

portable artifact は次のパスです。

```txt
skills/toss-invest/
```

Agent Skills の `SKILL.md` フォルダ規約をサポートする agent であれば、この
ディレクトリを直接利用できるはずです。

## インストール

### Skills CLI

Skills CLI を利用できる場合:

```sh
npx skills add finetension/tosscli-skills
```

### Codex

このリポジトリを Codex plugin としてインストールします。
`.codex-plugin/plugin.json` manifest が Codex に `./skills/` を指し示します。

### Claude Code

canonical skill ディレクトリを Claude skills ディレクトリへコピーまたはリンクします。

```sh
mkdir -p ~/.claude/skills
cp -R skills/toss-invest ~/.claude/skills/
```

### Cursor とその他の Agent

同じ canonical skill ディレクトリを使います。

```txt
skills/toss-invest/
```

利用している agent がサポートする skill ディレクトリへコピー、リンク、または参照します。

## Skill の形

この skill は薄く保ちます。agent に、インストール済み `tosscli` の help を
コマンド選択、flag、preview 動作、dry-run 動作、実行動作の source of truth として
使うよう案内します。
