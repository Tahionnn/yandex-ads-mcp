# [2026-09-20 18:40] Перевод на uv, src-layout, Docker

Файл: `agent_docs/development-history/2026-09-20-1840-uv-src-layout-docker.md`

## Что сделано

- `pyproject.toml`: `uv_build` вместо битого `setuptools.backends._legacy`, `license = "MIT"`,
  скрипт `yandex-ads-mcp = "yandex_ads_mcp.server:main_sync"`; добавлен `uv.lock`,
  удалён `requirements.txt`.
- Модули перенесены `git mv` в `src/yandex_ads_mcp/` (+ пустой `__init__.py`), `test_safety.py`
  — в `tests/`; импорты в `server.py` и тесте переведены на `yandex_ads_mcp.*`.
- `Dockerfile` переписан под stdio-сервер (был под uvicorn, с `--reload`, `PYTHONPATH=/app/app`),
  `.dockerignore` — настоящий (был точной копией Dockerfile).
- CI `test.yml` — через `astral-sh/setup-uv`, `uv sync --locked`.
- Обновлены README (установка, конфиг ассистента, раздел про Docker), CHANGELOG, AGENTS.md,
  `architecture.md`, `invariants.md`, `guides/operations.md`.

## Зачем

Развернуть проект у себя: воспроизводимые зависимости, рабочая точка входа, образ для запуска
без установки Python. Решение и отвергнутые варианты — в ADR.

## Проверка

- `uv run python tests/test_safety.py` — 111 проверок зелёные, в том числе на Python 3.10.
- `uv run yandex-ads-mcp` и `docker run -i` отвечают на `initialize`; `tools/list` — 152 инструмента.
- Образ: 238 МБ, `uid=999`, без исходников и `.env`; слой зависимостей кэшируется при правке кода.

## Обновлено

- [x] agent_docs/architecture.md
- [x] agent_docs/adr/2026-09-20-1840-uv-src-layout-docker.md
- [x] Тесты (перенесены, импорты поправлены)
- [x] Документация

## Связанные решения

- agent_docs/adr/2026-09-20-1840-uv-src-layout-docker.md

## Следующие шаги

- Запуск CI на GitHub не проверялся (только локально): убедиться, что `test.yml` зелёный после пуша.
- Решить, выпускать ли изменение отдельным релизом (версия + дата в CHANGELOG + скобки в коммите).
