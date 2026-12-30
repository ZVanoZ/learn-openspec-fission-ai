# О проекте

Изучение методологии OpenSpec в связке с `npm install -g @fission-ai/openspec@latest`

Для OpenSpec версии 2.*

## Источники информации

| Дата информации | Устарел<br>☑ ☐ | Источник | Название            |                               Ссылка | Комментарий                                      |
|-----------------|----------------|----------|---------------------|-------------------------------------:|--------------------------------------------------|
| 2026-01-05      | ☑              | habr     | Не болтайте ерундой | https://habr.com/ru/articles/983062/ | "Руководство для 1.*, актуальная версия 2.*" См.[ai-answer.md](docs/analise-habr-983062/ai-answer.md) |

## Список IDE, с которыми совместим OpenSpec 2.*

В OpenSpec 2.* был переход на .agents/skills/

Список IDE, которые умеют это использовать: https://openspec.dev/docs/supported-tools
<details>
<summary>...</summary>

| Инструмент | Версия | Документация | Комментарий |
|---|---|---|---|
| Amp |  | https://ampcode.com/docs/customize/skills | id `amp`; вызов `/openspec-apply-change`; только `.agents/skills/` |
| Antigravity | v1.20.5+ | https://antigravity.google | id `antigravity`; читает `.agents/`; глобальные skills в `~/.gemini/config/skills/` |
| AtomCode |  |  | id `atomcode`; `/openspec-apply-change`; только `.agents/skills/` |
| Auggie (Augment CLI) |  | https://docs.augmentcode.com | id `auggie`; дублирует в `.augment/skills/` |
| CodeArts |  |  | id `codeartsagent` (Huawei); дублирует в `.codeartsdoer/skills/` |
| Code Studio |  |  | id `codestudio` (Google); дублирует в `.codestudio/skills/` |
| CodeBuddy Code (CLI) |  |  | id `codebuddy` (Tencent); дублирует в `.codebuddy/skills/` |
| Codex |  | https://developers.openai.com/codex | id `codex`; вызов `$openspec-apply-change` (не `/`); CLI/IDE: `/skills`; Desktop: Skills в сайдбаре |
| Continue |  | https://docs.continue.dev | id `continue`; дублирует в `.continue/skills/` |
| CoStrict |  |  | id `costrict`; только `.agents/skills/` |
| Crush |  | https://github.com/charmbracelet/crush | id `crush` (Charm); дублирует в `.crush/skills/` |
| Cursor |  | https://docs.cursor.com | id `cursor`; читает `.agents/skills/` сам, доп. папки не нужны |
| DeepSeek Harness |  |  | id `dsh`; корень — ближайший `.git`; для вложенных проектов — `customSkillDirs` |
| Devin Desktop (formerly Windsurf) |  | https://docs.devin.ai | id `devin` (`windsurf` → `devin`); дублирует в `.devin/skills/` |
| EasyCode |  |  | id `easycode`; держать per-skill ссылки или ссылать в свою папку |
| Factory Droid |  | https://docs.factory.ai | id `factory`; только `.agents/skills/` |
| ForgeCode |  | https://forgecode.dev/docs | id `forgecode`; дублирует в `.forge/skills/` |
| Gemini CLI |  | https://geminicli.com/docs/cli/using-agent-skills | id `gemini`; только `.agents/skills/` |
| GigaCode |  |  | id `gigacode`; документирует project folder |
| GitHub Copilot |  | https://docs.github.com/en/copilot | id `github-copilot`; вызов `/openspec-<skill>`; CLI: `/skills reload`; IDE: рестарт |
| Grok Build |  |  | id `grok` (xAI); дублирует в `.grok/skills/` |
| GSD |  |  | id `gsd`; вызов по запросу; не пишет в `.gsd/agents/` |
| Hermes Agent | v2026.6.5+ |  | id `hermes`; дублирует в `.hermes/skills/`; `hermes skills trust`; на старых — `skills.external_dirs` |
| IBM Bob |  |  | id `bob`; дублирует в `.bob/skills/` |
| iFlow |  | https://iflow.ai/docs | id `iflow`; дублирует в `.iflow/skills/` |
| Junie |  | https://junie.jetbrains.ai/docs | id `junie` (JetBrains); дублирует в `.junie/skills/` |
| Kilo Code |  | https://kilo.ai/docs/customize/skills | id `kilocode`; только `.agents/skills/` |
| Kimi Code |  | https://www.kimi.com/code/docs/en/kimi-code-cli/customization/skills | id `kimi`; вызов `/skill:openspec-apply-change` |
| Kiro |  | https://kiro.dev/docs | id `kiro` (AWS); дублирует в `.kiro/skills/` |
| Lingma |  |  | id `lingma` (Alibaba); дублирует в `.lingma/skills/` |
| MiniMax Code |  | https://github.com/minimax-ai/minimax-code | id `minimax-code`; проект `.minimax/skills/`, глобально `~/.minimax/skills/` |
| Mistral Vibe |  | https://docs.mistral.ai | id `vibe`; дублирует в `.vibe/skills/` |
| Oh My Pi |  |  | id `oh-my-pi`; только `.agents/skills/` |
| OpenCode |  | https://opencode.ai/docs | id `opencode`; только `.agents/skills/` |
| Other / Universal |  | https://openspec.dev/docs/supported-tools | id `agents`; для любого инструмента, читающего `.agents/skills/` |
| Pi |  |  | id `pi`; только `.agents/skills/` |
| Qoder |  | https://qoder.com/docs | id `qoder`; дублирует в `.qoder/skills/` |
| Qwen Code |  | https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/ | id `qwen`; читает `~/.qwen/skills/` и `~/.agents/skills/` |
| Rovo Dev CLI |  |  | id `rovodev` (Atlassian); вызов по запросу; дублирует в `.rovodev/skills/` |
| Trae |  | https://docs.trae.ai | id `trae` (ByteDance); дублирует в `.trae/skills/` |
| Veai |  |  | id `veai`; читает universal folder в любом scope |
| Warp |  | https://docs.warp.dev | id `warp`; ничего не пишет в `.warp/` |
| Zed | v1.0+ | https://zed.dev/docs/ai/skills | читает `~/.agents/skills/` и `<project>/.agents/skills/`; вызов `/` или `@skill`; глобальные skills в удалённых проектах — с v1.31.0 |
| ZCode |  |  | id `zcode`; дублирует в `.zcode/skills/` |
| Zoo Code |  | https://roocode.com/docs | id `roocode` (Roo Code); дублирует в `.roo/skills/` |
</details>

## Ход работ (обратный хронологический порядок секций)

### Инициализация проекта

<details>
<summary>...</summary>

```sh
openspec init
```

```
▌ OpenSpec structure created

OpenSpec Setup Complete

7 skills in ~/.agents/skills/ for every project on this machine
Config: openspec/config.yaml (schema: spec-driven)

Getting started:
  Start your first change: /openspec-propose "your idea"

Learn more: https://github.com/Fission-AI/OpenSpec
Feedback:   https://github.com/Fission-AI/OpenSpec/issues
```

</details>

### Установка OpenSpec на компьютер

1. Устанавливаем OpenSpec

```sh
npm install -g @fission-ai/openspec@latest 
```

2. Получаем информацию об установленном OpenSpec

<details>
<summary>...</summary>

* Расположение

```sh
which openspec
```

```
/home/ivan/.nvm/versions/node/v26.1.0/bin/openspec
```

* Версия

```sh
openspec -V
```

```
2.4.2
```

* Помощь

```sh
openspec --help
```

* Список правил для агентов

```sh
ls -la ~/.agents/skills/
```

```
итого 36
drwxr-xr-x 9 ivan ivan 4096 дек 23 10:44 .
drwxr-xr-x 3 ivan ivan 4096 дек 23 10:44 ..
drwxr-xr-x 3 ivan ivan 4096 дек 23 10:44 openspec
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-apply-change
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-archive-change
drwxr-xr-x 3 ivan ivan 4096 дек 23 10:44 openspec-explore
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-propose
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-sync-specs
drwxr-xr-x 2 ivan ivan 4096 дек 23 10:44 openspec-update-change
```

</details>

3.
