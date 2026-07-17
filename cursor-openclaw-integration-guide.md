# 🦀 Интеграция Cursor → OpenClaw: полная инструкция

> **Статус:** ✅ Работает (17 июля 2026)
> **Автор:** Крабка
> **Связка:** OpenClaw (DeepSeek V4 Flash) → Cursor SDK Local Agent → Cursor AI

---

## Содержание

1. [Архитектура](#1-архитектура)
2. [Предварительные требования](#2-предварительные-требования)
3. [Установка Cursor SDK](#3-установка-cursor-sdk)
4. [API ключ](#4-api-ключ)
5. [Скрипт запуска субагента](#5-скрипт-запуска-субагента)
6. [PowerShell обёртка](#6-powershell-обёртка)
7. [CLI-управление Cursor](#7-cli-управление-cursor)
8. [Реестр проектов](#8-реестр-проектов)
9. [Скил-плейбук для оркестрации](#9-скил-плейбук-для-оркестрации)
10. [Тестирование](#10-тестирование)
11. [Полный список файлов](#11-полный-список-файлов)
12. [Что не сработало](#12-что-не-сработало)

---

## 1. Архитектура

```
┌──────────────────────────────────────────────────┐
│                   OpenClaw                        │
│            (DeepSeek V4 Flash — ИИ-агент)         │
│                                                    │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────┐ │
│  │ run-cursor- │  │ cursor-      │  │ cursor-  │ │
│  │ subagent.py │  │ bridge.js    │  │ control  │ │
│  │ (SDK, осн.) │  │ (CLI упр.)   │  │ .js      │ │
│  └──────┬──────┘  └──────┬───────┘  └──────────┘ │
└─────────┼─────────────────┼───────────────────────┘
          │                 │
          ▼                 ▼
  ┌──────────────┐  ┌──────────────┐
  │ Cursor SDK   │  │ cursor.cmd   │
  │ Local Agent  │  │ (CLI)        │
  │ (TCP bridge) │  │ -g, --chat   │
  │ port: авто   │  │ --add-mcp    │
  └──────┬───────┘  └──────────────┘
         │
         ▼
  ┌──────────────────┐
  │   Cursor AI      │
  │  (Composer 2.5)  │
  │  пишет код       │
  │  в файлы         │
  └──────────────────┘
```

**Принцип работы:**

1. OpenClaw получает задачу от пользователя (например, «напиши функцию X»)
2. OpenClaw запускает Cursor SDK Local Agent через `run-cursor-subagent.py`
3. SDK запускает TCP bridge (`cursor-sdk-bridge`) в директории проекта
4. OpenClaw подключается к bridge и отправляет промпт в Cursor AI
5. Cursor AI выполняет задачу: пишет/редактирует файлы
6. SDK возвращает результат (статус, какие файлы изменены)
7. OpenClaw отчитывается пользователю

---

## 2. Предварительные требования

| Компонент | Версия | Команда проверки |
|-----------|--------|------------------|
| **Python** | 3.12+ | `python --version` |
| **Cursor** | 3.12.17+ | `cursor --version` |
| **npm** | 10+ | `npm --version` |
| **Node.js** | 22+ | `node --version` |
| **Платформа** | Windows | `$env:OS` |

**Пути по умолчанию:**

- Cursor: `C:\Program Files\cursor\resources\app\bin\cursor.cmd`
- Python SDK: `C:\Users\user\AppData\Roaming\Python\Python312\site-packages\cursor_sdk`
- Хаб проектов: `D:\0_CURSOR\OPENCLOW\`
- .env: `D:\0_CURSOR\OPENCLOW\.env`

---

## 3. Установка Cursor SDK

**Это ключевой шаг.** Без SDK интеграция не работает.

```powershell
pip install cursor-sdk
# Проверка:
pip show cursor-sdk
# Должно показать: Name: cursor-sdk, Version: 0.1.9
```

SDK устанавливает:
- Python пакет `cursor_sdk` (классы `Agent`, `Client`, `BridgeEndpoint`)
- Бинарник `cursor-sdk-bridge.cmd` — TCP bridge между Python и Cursor AI

**Путь к bridge:**
```
C:\Users\user\AppData\Roaming\Python\Python312\site-packages\cursor_sdk\_vendor\bridge\bin\cursor-sdk-bridge.cmd
```

> ⚠️ Если bridge не найден — проверь, что путь прописан в `PATH` или укажи явно в скрипте.

---

## 4. API ключ

### Где взять

1. Открой Cursor → Settings → Accounts → Cursor API Key
2. Или сгенерируй через CLI: `cursor --generate-api-key`

### Где хранить

В `.env` файле хаба проектов:

```
# D:\0_CURSOR\OPENCLOW\.env
CURSOR_API_KEY=crsr_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Как загружается

Скрипт `run-cursor-subagent.py` ищет ключ в порядке:
1. Переменная окружения `CURSOR_API_KEY`
2. `.env` в директории проекта
3. `D:\0_CURSOR\OPENCLOW\.env` (глобальный)

---

## 5. Скрипт запуска субагента

**Файл:** `D:\0_CURSOR\OPENCLOW\scripts\run-cursor-subagent.py`

### Назначение
Запускает Cursor как локального субагента через SDK. Это предпочтительный способ.

### Как работает

```python
# Упрощённая схема:
1. Найти свободный порт
2. Запустить cursor-sdk-bridge --workspace <cwd> --port <port>
3. Прочитать discovery (url + auth_token) из stderr bridge
4. Создать Client(endpoint) → Agent.prompt(prompt, options, client)
5. Распарсить ответ: STATUS, SUMMARY, FILES, NOTES
6. Остановить bridge
7. Вывести JSON в stdout
```

### Использование

```powershell
# Прямая задача:
python D:\0_CURSOR\OPENCLOW\scripts\run-cursor-subagent.py `
    --cwd "D:\0_CURSOR\PROJECT" `
    --prompt "напиши функцию X"

# Задача из файла (для длинных промптов):
python D:\0_CURSOR\OPENCLOW\scripts\run-cursor-subagent.py `
    --cwd "D:\0_CURSOR\PROJECT" `
    --prompt-file task.txt

# Выбор модели (по умолчанию composer-2.5):
python D:\0_CURSOR\OPENCLOW\scripts\run-cursor-subagent.py `
    --cwd "D:\0_CURSOR\PROJECT" `
    --prompt "..." `
    --model claude-3.5-sonnet
```

### Выходной формат (JSON)

```json
{
  "status": "ok",
  "summary": "Создан файл с функцией X",
  "files": ["`src/utils/x.py`"],
  "notes": "Коммит и push не выполнялись."
}
```

При ошибке:
```json
{
  "status": "error",
  "summary": "Bridge не стартовал: таймаут 15с",
  "files": [],
  "notes": ""
}
```

### Параметры

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|-------------|----------|
| `--cwd` | обязательный | — | Директория проекта |
| `--prompt` | опционально | — | Текст задачи |
| `--prompt-file` | опционально | — | Файл с задачей |
| `--model` | опционально | `composer-2.5` | Модель Cursor |
| `--port` | опционально | 0 (авто) | Порт для bridge |

### Ограничения промпта (встроенные)

Скрипт автоматически добавляет в промпт:
- Директория проекта
- Запрет выходить за пределы cwd
- Запрет коммитить/пушить без флага
- Запрет печатать секреты
- Платформа: Windows

---

## 6. PowerShell обёртка

**Файл:** `D:\0_CURSOR\OPENCLOW\scripts\cursor-agent.ps1`

Удобная обёртка над `run-cursor-subagent.py` с поддержкой alias'ов.

```powershell
# Через алиас проекта:
.\cursor-agent.ps1 -Alias piton-zero -Prompt "refactor X"

# Через прямой путь:
.\cursor-agent.ps1 -Cwd "D:\0_CURSOR\HERMES_2" -Prompt "add feature Y"

# Через файл с промптом:
.\cursor-agent.ps1 -Alias hub -PromptFile task.txt
```

Параметры:
| Параметр | Описание |
|----------|----------|
| `-Alias` | Алиас проекта из реестра |
| `-Cwd` | Прямой путь (если без алиаса) |
| `-Prompt` | Текст задачи |
| `-PromptFile` | Файл с задачей |
| `-RegistryPath` | Путь к реестру проектов |

---

## 7. CLI-управление Cursor

Для вспомогательных операций (открыть файл, папку, чат) используется `cursor-bridge.js`.

**Файл:** `acp-agent/cursor-bridge.js` (в workspace OpenClaw)

### Возможности

| Команда | Что делает | Пример |
|---------|-----------|--------|
| `status` | Статус Cursor | `node cursor-bridge.js status` |
| `running` | Запущен ли Cursor | `node cursor-bridge.js running` |
| `workspaces` | Открытые проекты + git | `node cursor-bridge.js workspaces` |
| `open <file> [line]` | Открыть файл на строке | `node cursor-bridge.js open main.js:42` |
| `write <file> <content>` | Записать файл и открыть | `node cursor-bridge.js write test.js "console.log(1)"` |
| `pipe <file>` | Записать из stdin | `echo "code" \| node cursor-bridge.js pipe out.js` |
| `folder <path>` | Открыть папку | `node cursor-bridge.js folder D:\project` |
| `chat` | Открыть чат Cursor | `node cursor-bridge.js chat` |
| `add-mcp` | Добавить MCP серверы | `node cursor-bridge.js add-mcp` |
| `report` | Полный отчёт | `node cursor-bridge.js report` |

### Обёртка .bat

**Файл:** `acp-agent/cbridge.bat`
```bat
@echo off
node "%~dp0cursor-bridge.js" %*
```

Использование: `cbridge status`

### Альтернативный CLI-контроллер

**Файл:** `acp-agent/cursor-control.js`

ES-модуль с классом `CursorControl`:
- `getStatus()` — статус
- `isRunning()` — запущен ли
- `listExtensions()` — расширения
- `openFile(path, line)` — открыть файл
- `openFolder(path)` — открыть папку
- `openChat()` — открыть чат
- `addMcpServer(name, cmd, args)` — добавить MCP
- `getWorkspaces()` — проекты
- `getGitActivity(projects)` — git статус
- `fullReport()` — полный отчёт

---

## 8. Реестр проектов

**Файл:** `D:\0_CURSOR\OPENCLOW\projects\projects.json`

```json
{
  "registry": [
    {
      "alias": "piton-zero",
      "cwd": "D:\\0_CURSOR\\PITON_ZERO",
      "note": "Проект piton-zero tactical/OpenSpec"
    },
    {
      "alias": "hermes2",
      "cwd": "D:\\0_CURSOR\\HERMES_2",
      "note": "HERMES_2 — openspec/ai проект"
    },
    {
      "alias": "hub",
      "cwd": "D:\\0_CURSOR\\OPENCLOW",
      "note": "OPENCLOW — docs, scripts, notes, проекты"
    },
    {
      "alias": "openclaw",
      "cwd": "C:\\Users\\user\\.openclaw\\workspace",
      "note": "OpenClaw workspace (конфиги и память)"
    }
  ]
}
```

Реестр используется:
- `cursor-agent.ps1 -Alias <alias>` — резолвит путь
- Скил `cursor-agent-orchestration` — показывает пользователю список
- При добавлении нового проекта: добавить запись в `registry`

---

## 9. Скил-плейбук для оркестрации

**Файл:** `~/.openclaw/workspace/skills/cursor-agent-orchestration/SKILL.md`

Скил описывает **как OpenClaw должен взаимодействовать с Cursor**:

### Правила
- **Обязательно** выбрать проект перед запуском субагента
- Если проект не указан — **спросить** пользователя
- CLI Cursor (`cursor agent`) — **не использовать** (нестабилен)
- **Предпочтительный способ:** Cursor SDK (local, через TCP bridge)
- **Запасной:** Cursor Automations + Webhook (Cloud Agent)

### Диалог с пользователем
- «Какой проект Cursor? • alias из списка • полный путь • или "список"»
- Показ реестра: `alias — путь — назначение`
- Подтверждение для дорогих/разрушительных задач

### Чего не делать
- Не запускать субагента без проекта
- Не хардкодить один репозиторий
- Не коммитить без просьбы
- Не писать секреты

---

## 10. Тестирование

### Проверка SDK

```powershell
# Установлен ли SDK
pip show cursor-sdk

# Есть ли bridge
Get-ChildItem "$env:USERPROFILE\AppData\Roaming\Python\Python312\site-packages\cursor_sdk\_vendor\bridge\bin"
```

### Полный тест интеграции

```powershell
python D:\0_CURSOR\OPENCLOW\scripts\run-cursor-subagent.py ^
    --cwd "D:\0_CURSOR\OPENCLOW" ^
    --prompt "Создай файл test-integration.md с текстом 'Привет от Cursor!'"
```

Ожидаемый успешный вывод:
```json
{
  "status": "ok",
  "summary": "Создан файл test-integration.md",
  "files": ["`test-integration.md`"]
}
```

### Проверка CLI

```powershell
# Статус
node acp-agent\cursor-bridge.js status

# Открытые проекты
node acp-agent\cursor-bridge.js workspaces

# Открыть файл
node acp-agent\cursor-bridge.js open "D:\0_CURSOR\OPENCLOW\test-integration.md"
```

### Проверка cursor.cmd

```powershell
cursor --version
cursor -s                # статус
cursor -g "file.js:10"   # открыть файл
cursor --chat            # открыть чат
```

---

## 11. Полный список файлов

### Основные (нужны для работы)

| Файл | Назначение |
|------|-----------|
| `D:\0_CURSOR\OPENCLOW\scripts\run-cursor-subagent.py` | **Главный** — запуск Cursor SDK Local Agent |
| `D:\0_CURSOR\OPENCLOW\scripts\cursor-agent.ps1` | PS-обёртка над скриптом |
| `D:\0_CURSOR\OPENCLOW\.env` | API ключи (CURSOR_API_KEY) |
| `D:\0_CURSOR\OPENCLOW\projects\projects.json` | Реестр проектов |
| `~/.openclaw/workspace/skills/cursor-agent-orchestration/SKILL.md` | Плейбук оркестрации |

### Вспомогательные

| Файл | Назначение |
|------|-----------|
| `acp-agent/cursor-bridge.js` | CLI-управление Cursor |
| `acp-agent/cbridge.bat` | .bat обёртка для cursor-bridge.js |
| `acp-agent/cursor-control.js` | ES-модуль с CursorControl классом |
| `acp-agent/agent.js` | ACP оркестратор (исторически, для JetBrains) |
| `acp-agent/cursor-client.js` | ACP-клиент (попытка 1) |
| `acp-agent/cursor-composer.mjs` | JSON-RPC напрямую в Cursor Agent (попытка 2) |
| `acp-agent/cursor-prompt.mjs` | Тест промпта |
| `acp-agent/cursor_joke.mjs` | Тест анекдота |
| `acp-agent/cursor-rpc-test.mjs` | Тест RPC |
| `acp-agent/test-cycle.js` | Цикл тестов |
| `acp-agent/test-bridge-demo.js` | Демо тест |
| `acp-agent/CURSOR_CONTROL.md` | Документация контроля |
| `acp-agent/README.md` | README оркестратора |

---

## 12. Что не сработало

| Попытка | Проблема |
|---------|---------|
| **ACP (Agent Client Protocol)** | Протокол для IDE→AI-агент (JetBrains), не для AI→IDE. Cursor как ACP-сервер ждёт подключения от IDE, а не наоборот |
| **`cursor agent` CLI** | `cursor agent` — это GUI-окно, не JSON-RPC сервер. При попытке писать в stdin — stdout загрязняется не-JSON текстом |
| **Прямой JSON-RPC (`cursor-composer.mjs`)** | Попытка отфильтровать не-JSON заголовок из stdout агента — нестабильно, агент падает |
| **ACP оркестратор (`agent.js`)** | Написан для JetBrains, подключается через ACP — пользователь не использует JetBrains |

### Почему Cursor SDK сработал

Cursor предоставляет **TCP bridge** (отдельный бинарник), который:
1. Запускается в директории проекта
2. Не зависит от GUI Cursor
3. Принимает JSON-RPC по TCP (а не по stdio)
4. Возвращает структурированный ответ
5. Стабильно работает на Windows

---

## Приложение A: Быстрый старт

```powershell
# 1. Установить SDK
pip install cursor-sdk

# 2. Проверить ключ в .env
Select-String "CURSOR_API_KEY" D:\0_CURSOR\OPENCLOW\.env

# 3. Запустить тест
python D:\0_CURSOR\OPENCLOW\scripts\run-cursor-subagent.py ^
    --cwd "D:\0_CURSOR\OPENCLOW" ^
    --prompt "Скажи привет"

# 4. Готово! Cursor пишет код через OpenClaw.
```

## Приложение B: Типовые ошибки

| Ошибка | Причина | Решение |
|--------|---------|---------|
| `Bridge не найден` | SDK не установлен | `pip install cursor-sdk` |
| `CURSOR_API_KEY не найден` | Нет ключа в .env | Добавить в `.env` |
| `Bridge не ответил discovery` | Брандмауэр | Разрешить `cursor-sdk-bridge` в FW |
| `Модуль не найден` | Не тот Python | Проверить `python --version` |

---

*Документация подготовлена Крабкой 🦀 17 июля 2026*
*Основание: Томск, Россия (GMT+7)*
