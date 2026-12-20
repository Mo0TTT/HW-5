# ДЗ 5. Свой инструмент для ассистента (MCP-сервер)

**Выполнил:** Дмитриев Матвей, группа 269  
**Уровень выполнения:** 8 баллов  
**Подробный отчёт с командами и выводами:** [report.md](report.md)

## Что сделано в этой работе

1. **Запуск готового MCP-сервера на `localhost` (на 4 балла)**
   - Развернул виртуальное окружение `.venv` в [starter/](starter/) и установил зависимости из [requirements.txt](starter/requirements.txt).
   - Запустил сервер на `127.0.0.1:8000` и вручную провёл полный цикл обмена по MCP (JSON-RPC 2.0 поверх Streamable HTTP) через `curl`: `initialize`, `notifications/initialized` (получил `HTTP/1.1 202 Accepted` без тела), `tools/list` и `tools/call` для `ping` (получил `pong`).
   - Проверил `inputSchema` инструмента `ping` и убедился, что он не требует аргументов (`"arguments": {}`).

2. **Реализация и регистрация инструмента `lookup_club_room` (на 6 баллов)**
   - В [starter/tools.py](starter/tools.py) реализовал функцию `lookup_club_room(club_id: str) -> str`, которая ищет клуб в `SCHEDULE` (из [starter/schedule.json](starter/schedule.json)) по точному совпадению `club_id` с учётом регистра и возвращает аудиторию (`room`) либо строку `Клуб не найден` без выброса исключения.
   - В [starter/server.py](starter/server.py) импортировал и зарегистрировал `lookup_club_room` на MCP-сервере рядом с `ping`.
   - Проверил решение unit-тестами (`python -m unittest discover -s tests -v` — все 4 теста пройдены) и локальными HTTP-вызовами через `curl`: в `tools/list` отображаются оба инструмента, для `orbit` возвращается `Б-204`, для `ORBIT` — `Клуб не найден` (оба без ошибки инструмента).

3. **Упаковка в Docker и запуск контейнера (на 8 баллов)**
   - На основе шаблона написал [starter/Dockerfile](starter/Dockerfile) на образе `python:3.14-slim`: установка зависимостей из `requirements.txt`, копирование `server.py`, `tools.py`, `schedule.json` и запуск `server.py --host 0.0.0.0 --port 8000`.
   - Собрал образ `club-schedule-mcp` и запустил контейнер `club-schedule` с публикацией порта только на loopback-интерфейс (`-p 127.0.0.1:8000:8000`).
   - В одном сеансе подтвердил работу контейнера через `docker ps` и серию `curl`-запросов (`initialize`, `notifications/initialized`, `tools/list`, `tools/call` для `orbit` и `ORBIT`).

## Структура репозитория

- [report.md](report.md) — подробный отчёт по всем пунктам (4, 6, 8) с командами, пояснениями и выводами терминала.
- [starter/tools.py](starter/tools.py) — реализация инструментов `ping` и `lookup_club_room`.
- [starter/server.py](starter/server.py) — настройка MCP-сервера и регистрация инструментов.
- [starter/Dockerfile](starter/Dockerfile) — Dockerfile для сборки и запуска MCP-сервера.
- [starter/schedule.json](starter/schedule.json) — расписание и аудитории клубов.
- [starter/tests/](starter/tests/) — unit-тесты для `ping` и `lookup_club_room`.

## Как воспроизвести локально

```bash
cd starter
python -m unittest discover -s tests -v
docker build -t club-schedule-mcp .
docker run -d --name club-schedule -p 127.0.0.1:8000:8000 club-schedule-mcp
```
