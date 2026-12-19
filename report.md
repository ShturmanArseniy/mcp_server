# Отчет по ДЗ 5

Я нарешал на **8** (примечание: уровень на 8 сделан без ВМ на облаке - локально на моем ноутбуке. Правилами это разрешено)

## 4. Готовый инструмент на localhost

### 4.1. `initialize`: команда и ответ

Команда:

```bash
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"hw-curl-client","version":"1.0"}}}'
```

Ответ сервера:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 17:09:21 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер откликнулся, вернул тот же протокол `2025-11-25`, объявил функции (prompts, resources, tools) и назвался («Клубное расписание», версия 0.1.0). Поле `id: 1` из запроса возвращено в ответе. Сопоставление запросов и ответов работает.

### 4.2. `notifications/initialized`: команда и HTTP-статус

Команда:

```bash
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

Ответ сервера:

```text
HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 17:11:12 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Уведомление не имеет `id` и не требует ответа — сервер подтвердил получение статусом 202 с пустым телом, это и было нужно.

### 4.3. `tools/list`: команда и ответ

Команда:

```bash
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","id":34275797,"method":"tools/list"}'
```

Ответ сервера:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 17:12:33 GMT
server: uvicorn
content-type: application/json
content-length: 341

{"jsonrpc":"2.0","id":34275797,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

Сервер выдал каталог инструментов. Доступен один инструмент `ping` с описанием входной и выходной схем.

### 4.4. `tools/call`: команда и ответ

Команда:

```bash
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","id":74251,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

Ответ сервера:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 17:14:10 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":74251,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

Единственный метод, который запускает функцию на сервере — `tools/call`. Инструмент `ping` реально исполнился и вернул `pong`, признак ошибки `isError: false`.

### 4.5. На что я посмотрел в `inputSchema`, чтобы выбрать аргументы

В `inputSchema` у `ping` поле `properties` пустое (видно это: `"properties": {}`, тип объекта — `"type": "object"`) — это значит, что схема не объявляет аргументы. Поэтому в `tools/call` я передал пустой объект аргументов `"arguments": {}`. Если бы у инструмента были параметры, в `properties` были бы их имена и типы, а обязательные из них дублировались бы в поле `required` — тогда их значения пришлось бы передавать по этим именам.

## 6. Поиск аудитории на localhost

Вывод тестов:

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

Список инструментов после регистрации поиска:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 18:04:53 GMT
server: uvicorn
content-type: application/json
content-length: 769

{"jsonrpc":"2.0","id":601,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Мои вызовы для `orbit` и `ORBIT` и оба результата:

Вызов для `orbit`:

```bash
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","id":602,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

Ответ:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 18:05:44 GMT
server: uvicorn
content-type: application/json
content-length: 137

{"jsonrpc":"2.0","id":602,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

Вызов для `ORBIT`:

```bash
curl --include --request POST http://127.0.0.1:8000/mcp \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","id":603,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

Ответ:

```text
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 18:06:05 GMT
server: uvicorn
content-type: application/json
content-length: 177

{"jsonrpc":"2.0","id":603,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

это показывает, что после реализации функции и её регистрации в `server.py` инструмент `lookup_club_room` появился в `tools/list` с обязательным аргументом `club_id`. Все тесты прошли (4 из 4), поиск находит клуб `orbit` и возвращает аудиторию `Б-204`, а поиск с идентификатором в ином регистре (`ORBIT`) возвращает «Клуб не найден» - поиск зависит от регистра, что и требовалось. В обоих вызовах получаем `isError: false`.

## 8. Контейнер на ВМ

Важный комментарий: таблица оценивания разрешает запустить контейнер «на учебной ВМ, ВМ из ДЗ № 4 или локальном ПК/ноутбуке». Я использовал свой локальный ПК (WSL Ubuntu), учебная ВМ не использовалась. Всё, что названо «на ВМ», выполнялось локально: команды там те же, а `127.0.0.1` в командах означает машину, на которой работает контейнер.

Dockerfile — копия `Dockerfile.example` с заполненными TODO (код и Dockerfile прикладываются вместе с отчётом в составе `starter/`):

```dockerfile
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

EXPOSE 8000

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

- Мои команды сборки и запуска:

```bash
docker build -t mcp-schedule .
docker run -d --name mcp-schedule -p 127.0.0.1:8000:8000 mcp-schedule
```

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

```text
$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS                      NAMES
df121de5308e   mcp-schedule   "python server.py --…"   19 seconds ago   Up 18 seconds   127.0.0.1:8000->8000/tcp   mcp-schedule
```

В колонке `PORTS` видно привязку к нужному порту: `127.0.0.1:8000->8000/tcp` - порт доступен только с самой машины, в интернет MCP-порт не открыт.

Список инструментов:

```text
$ curl --include --request POST http://127.0.0.1:8000/mcp \
    --header "Content-Type: application/json" \
    --header "Accept: application/json, text/event-stream" \
    --data '{"jsonrpc":"2.0","id":701,"method":"tools/list"}'
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 19:08:12 GMT
server: uvicorn
content-type: application/json
content-length: 769

{"jsonrpc":"2.0","id":701,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Вызов поиска:

```text
$ curl --include --request POST http://127.0.0.1:8000/mcp \
    --header "Content-Type: application/json" \
    --header "Accept: application/json, text/event-stream" \
    --data '{"jsonrpc":"2.0","id":703,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 19:08:53 GMT
server: uvicorn
content-type: application/json
content-length: 137

{"jsonrpc":"2.0","id":703,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

Что это доказывает: тот же сервер собран в образ из моего Dockerfile, запущен в контейнере с привязкой порта только к `127.0.0.1`, и обмен через curl воспроизводится: `docker ps` показывает работающий контейнер, `tools/list` показывает оба инструмента, вызов поиска для `orbit` возвращает `Б-204` без ошибки инструмента.

По окончании выполнения задания контейнер остановлен:

```text
$ docker stop mcp-schedule
mcp-schedule
```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов): **не выполнялось** — я это не сделал.
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ: **не выполнялось**
