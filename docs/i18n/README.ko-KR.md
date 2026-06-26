# Toss OpenAPI CLI Skills

[English](../../README.md) | 한국어 | [简体中文](README.zh-CN.md) | [日本語](README.ja-JP.md)

`tosscli`로 Toss Open API를 사용하도록 돕는 agent skill입니다.

이 저장소는 의도적으로 얇게 유지됩니다. 명령 동작, 요청 검증, 인증, JSON 출력,
dry-run preview, live mutation, 구조화된 에러의 source of truth는 `tosscli`입니다.
이 저장소의 skill은 agent가 설치된 CLI를 사용하는 방법만 안내합니다.

이 패키지는 Toss API를 직접 호출하지 않습니다. `tosscli`가 설치되어 있고 `PATH`에서
실행 가능해야 합니다.

## 구성

```txt
.codex-plugin/plugin.json       Codex plugin adapter
skills/toss-invest/SKILL.md     Toss Invest skill
skills/toss-invest/agents/      선택적 UI metadata
```

## Canonical Skill

portable artifact는 다음 경로입니다.

```txt
skills/toss-invest/
```

Agent Skills의 `SKILL.md` 폴더 규약을 지원하는 agent라면 이 디렉터리를 직접 사용할
수 있어야 합니다.

## 설치

### Skills CLI

Skills CLI를 사용할 수 있다면:

```sh
npx skills add finetension/toss-openapi-cli-skills@toss-invest
```

### Codex

이 저장소를 Codex plugin으로 설치합니다. `.codex-plugin/plugin.json` manifest가
Codex에 `./skills/` 경로를 알려줍니다.

### Claude Code

canonical skill 디렉터리를 Claude skills 디렉터리로 복사하거나 링크합니다.

```sh
mkdir -p ~/.claude/skills
cp -R skills/toss-invest ~/.claude/skills/
```

### Cursor 및 기타 Agent

같은 canonical skill 디렉터리를 사용합니다.

```txt
skills/toss-invest/
```

사용 중인 agent가 지원하는 skill 디렉터리에 복사, 링크, 또는 참조합니다.

## Skill 형태

이 skill은 얇게 유지됩니다. agent에게 설치된 `tosscli` help를 source of truth로
사용하고, 위험한 작업 전에는 dry-run 또는 preview flow를 사용하도록 안내합니다.

