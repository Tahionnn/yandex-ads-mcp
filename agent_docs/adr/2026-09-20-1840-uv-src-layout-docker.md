# [2026-09-20 18:40] uv, src-layout и Docker-образ для stdio-сервера

Файл: `agent_docs/adr/2026-09-20-1840-uv-src-layout-docker.md`

## Статус

Принято

## Контекст

Проект жил на pip + `requirements.txt`, модули лежали в корне рядом с тестом и конфигами.
`build-backend` в `pyproject.toml` указывал на несуществующий `setuptools.backends._legacy`,
поэтому `pip install .` не работал, а консольный скрипт `yandex-ads-mcp` был мёртвым.
Для развёртки понадобился Docker; заготовка Dockerfile была под uvicorn-приложение.

## Решение

- Менеджер пакетов — uv: `uv.lock` в репозитории, сборщик `uv_build`, `requirements.txt` удалён.
- Код в `src/yandex_ads_mcp/`, тест в `tests/`; запуск — консольный скрипт `yandex-ads-mcp`
  (`uv run --project <путь> yandex-ads-mcp`), а не `python server.py`.
- Dockerfile — multi-stage: в финальный образ копируется только `.venv`, `ENTRYPOINT yandex-ads-mcp`,
  не root. Запуск — `docker run -i --rm --env-file .env`.

## Обоснование

- Рабочая точка входа и воспроизводимые зависимости (лок) для локального запуска и образа.
- src-layout не даёт тестам импортировать пакет «случайно» из корня и убирает россыпь файлов в корне.
- stdio-сервер не слушает порт: `CMD uvicorn`, `EXPOSE`, `HEALTHCHECK` не применимы.

## Последствия

- Ломается прежний способ запуска `python /path/server.py`: пользователям нужно поправить конфиг
  ассистента (записано в `CHANGELOG.md`, «Не выпущено»).
- Контрибьюторам нужен uv (pip тоже работает: `pip install -e .`).
- Импорты внутри пакета — `yandex_ads_mcp.<модуль>`; тесты импортируют пакет, а не файлы из корня.

## Связанные записи

- `agent_docs/development-history/2026-09-20-1840-uv-src-layout-docker.md`

## Альтернативы рассмотрены

- Оставить `server.py` тонкой обёрткой в корне ради обратной совместимости — отвергнуто: возвращает
  мусор в корень, а миграция сводится к одной строке в конфиге.
- `hatchling`/`setuptools.build_meta` вместо `uv_build` — рабочие, но `uv_build` не добавляет
  сторонний сборщик в цепочку и сам определяет src-layout по имени проекта.
