# Отчет по ДЗ 5

Дмитриев Матвей. 
Группа - 269.
Я нарешал на **8**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ

  Команда:
  ```bash
  curl --silent --show-error --include \
    --header "Content-Type: application/json" \
    --header "Accept: application/json, text/event-stream" \
    --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"manual-curl-client","version":"0.1.0"}}}' \
    http://127.0.0.1:8000/mcp
  ```

  Ответ сервера (сервер подтвердил версию протокола `2025-11-25`):
  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 10:50:37 GMT
  server: uvicorn
  content-type: application/json
  content-length: 275

  {"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
  ```

- `notifications/initialized`: моя команда и HTTP-статус

  Команда:
  ```bash
  curl --silent --show-error --include \
    --header "Content-Type: application/json" \
    --header "Accept: application/json, text/event-stream" \
    --header "MCP-Protocol-Version: 2025-11-25" \
    --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
    http://127.0.0.1:8000/mcp
  ```

  Ответ сервера (пустое тело и статус `HTTP/1.1 202 Accepted`):
  ```http
  HTTP/1.1 202 Accepted
  date: Sun, 20 Dec 2026 10:50:37 GMT
  server: uvicorn
  content-type: application/json
  content-length: 0
  ```

- `tools/list`: моя команда и ответ

  Команда:
  ```bash
  curl --silent --show-error --include \
    --header "Content-Type: application/json" \
    --header "Accept: application/json, text/event-stream" \
    --header "MCP-Protocol-Version: 2025-11-25" \
    --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
    http://127.0.0.1:8000/mcp
  ```

  Ответ сервера:
  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 10:50:37 GMT
  server: uvicorn
  content-type: application/json
  content-length: 334

  {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
  ```

- `tools/call`: моя команда и ответ

  Команда:
  ```bash
  curl --silent --show-error --include \
    --header "Content-Type: application/json" \
    --header "Accept: application/json, text/event-stream" \
    --header "MCP-Protocol-Version: 2025-11-25" \
    --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' \
    http://127.0.0.1:8000/mcp
  ```

  Ответ сервера:
  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 10:50:37 GMT
  server: uvicorn
  content-type: application/json
  content-length: 131

  {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
  ```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

  В описании инструмента `ping` его схема входных данных выглядит так: `{"properties": {}, "type": "object", "title": "pingArguments"}`. Поле `"type": "object"` означает, что в `params.arguments` нужно передать JSON-объект; пустой словарь `"properties": {}` и отсутствие списка `"required"` показывают, что у инструмента нет ни обязательных, ни необязательных параметров. Поэтому при вызове `tools/call` я передал пустой объект `"arguments": {}`.

## 6. Поиск аудитории на localhost

- Вывод тестов:

  Команда (из каталога `starter`):
  ```bash
  python -m unittest discover -s tests -v
  ```

  Результат:
  ```text
  test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
  test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
  test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
  test_ping (test_ping.PingTests.test_ping) ... ok

  ----------------------------------------------------------------------
  Ran 4 tests in 0.001s

  OK
  ```

- Список инструментов после регистрации поиска:

  Команда:
  ```bash
  curl --silent --show-error --include \
    --header "Content-Type: application/json" \
    --header "Accept: application/json, text/event-stream" \
    --header "MCP-Protocol-Version: 2025-11-25" \
    --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
    http://127.0.0.1:8000/mcp
  ```

  Ответ сервера (видны оба инструмента — `ping` и `lookup_club_room`):
  ```http
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 10:51:13 GMT
  server: uvicorn
  content-type: application/json
  content-length: 767

  {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
  ```

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

  1. Вызов для `orbit`:
     ```bash
     curl --silent --show-error --include \
       --header "Content-Type: application/json" \
       --header "Accept: application/json, text/event-stream" \
       --header "MCP-Protocol-Version: 2025-11-25" \
       --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' \
       http://127.0.0.1:8000/mcp
     ```

     Ответ (`Б-204`, `"isError": false`):
     ```http
     HTTP/1.1 200 OK
     date: Sun, 20 Dec 2026 10:51:13 GMT
     server: uvicorn
     content-type: application/json
     content-length: 135

     {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
     ```

  2. Вызов для `ORBIT`:
     ```bash
     curl --silent --show-error --include \
       --header "Content-Type: application/json" \
       --header "Accept: application/json, text/event-stream" \
       --header "MCP-Protocol-Version: 2025-11-25" \
       --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' \
       http://127.0.0.1:8000/mcp
     ```

     Ответ (`Клуб не найден`, `"isError": false`):
     ```http
     HTTP/1.1 200 OK
     date: Sun, 20 Dec 2026 10:51:13 GMT
     server: uvicorn
     content-type: application/json
     content-length: 175

     {"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
     ```

## 8. Контейнер на ВМ

Контейнер собран и запущен на локальном ПК (в соответствии с условием ДЗ: «Подойдет ВМ из ДЗ № 4 или ваш локальный ПК/ноутбук»).

- Мой `starter/Dockerfile`:

  ```dockerfile
  FROM python:3.14-slim
  WORKDIR /app

  COPY requirements.txt .
  RUN pip install --no-cache-dir -r requirements.txt

  COPY server.py tools.py schedule.json ./

  EXPOSE 8000
  CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
  ```

- Мои команды сборки и запуска (из каталога `starter`):

  ```bash
  docker build -t club-schedule-mcp .
  docker run -d --name club-schedule -p 127.0.0.1:8000:8000 club-schedule-mcp
  ```

- Вывод одного сеанса на локальном ПК: `docker ps`, список инструментов и вызов поиска с результатом:

  ```text
  $ docker ps
  CONTAINER ID   IMAGE               COMMAND                  CREATED         STATUS        PORTS                      NAMES
  b033722e2cf4   club-schedule-mcp   "python server.py --…"   2 seconds ago   Up 1 second   127.0.0.1:8000->8000/tcp   club-schedule

  $ curl --silent --show-error --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"manual-curl-client","version":"0.1.0"}}}' http://127.0.0.1:8000/mcp
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 10:58:26 GMT
  server: uvicorn
  content-type: application/json
  content-length: 275

  {"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

  $ curl --silent --show-error --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' http://127.0.0.1:8000/mcp
  HTTP/1.1 202 Accepted
  date: Sun, 20 Dec 2026 10:58:26 GMT
  server: uvicorn
  content-type: application/json
  content-length: 0

  $ curl --silent --show-error --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' http://127.0.0.1:8000/mcp
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 10:58:26 GMT
  server: uvicorn
  content-type: application/json
  content-length: 767

  {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

  $ curl --silent --show-error --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 10:58:26 GMT
  server: uvicorn
  content-type: application/json
  content-length: 135

  {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

  $ curl --silent --show-error --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' http://127.0.0.1:8000/mcp
  HTTP/1.1 200 OK
  date: Sun, 20 Dec 2026 10:58:26 GMT
  server: uvicorn
  content-type: application/json
  content-length: 175

  {"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
  ```
