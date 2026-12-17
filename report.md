# Отчет по ДЗ 5

Я нарешал на **10**

## 4. Готовый инструмент на localhost

Функция для запросов к MCP серверу:

```
function mcp {
    $headers = @(
        "-H", "Content-Type: application/json",
        "-H", "Accept: application/json, text/event-stream"
    )
    if ($MCPVersion) {
        $headers += @("-H", "MCP-Protocol-Version: $MCPVersion")
    }
    $args[0] | curl.exe -i -X POST http://127.0.0.1:8000/mcp @headers --data-binary "@-"
}
```

- `initialize`: 
```
PS C:\Users\User\Desktop\hw4> mcp '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"zxclient","version":"1.0"}}}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 02:33:26 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
- `notifications/initialized`: 
```
PS C:\Users\User\Desktop\hw4> mcp '{"jsonrpc":"2.0","method":"notifications/initialized"}'
HTTP/1.1 202 Accepted
date: Thu, 17 Dec 2026 02:34:08 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`: 
```
PS C:\Users\User\Desktop\hw4> mcp '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 02:34:14 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`: 
```
PS C:\Users\User\Desktop\hw4> mcp '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 02:34:28 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:  
`properties` является пустым объектом, следовательно, аргументов инструменту передавать не надо, в вызове так и есть: `...{"name":"ping","arguments":{}}...`

![Скриншот](assets/4.png)

## 6. Поиск аудитории на localhost

- Вывод тестов:
```
PS C:\Users\User\Desktop\mcp_server\starter> .venv/Scripts/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```
- Список инструментов после регистрации поиска:
```
PS C:\Users\User\Desktop\mcp_server\starter> mcp '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 02:47:52 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```
PS C:\Users\User\Desktop\mcp_server\starter> mcp '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 02:48:10 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
PS C:\Users\User\Desktop\mcp_server\starter> mcp '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 02:48:14 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
PS C:\Users\User\Desktop\mcp_server\starter>
```

Скриншоты:

![Тесты](assets/6_test.png)

![Запросы](assets/6_requests.png)

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
```
PS C:\Users\User\Desktop\mcp_server\starter> docker build -t hw5-mcp .
[+] Building 0.8s (10/10) FINISHED                                                          docker:desktop-linux
 => [internal] load build definition from Dockerfile                                                        0.0s
 => => transferring dockerfile: 240B                                                                        0.0s
 => [internal] load metadata for docker.io/library/python:3.14-slim                                         0.6s
 => [internal] load .dockerignore                                                                           0.0s
 => => transferring context: 114B                                                                           0.0s
 => [1/5] FROM docker.io/library/python:3.14-slim@sha256:03d49e06b761277805c529646a538515c22d7b1e2240fc62b  0.0s
 => => resolve docker.io/library/python:3.14-slim@sha256:03d49e06b761277805c529646a538515c22d7b1e2240fc62b  0.0s
 => [internal] load build context                                                                           0.0s
 => => transferring context: 158B                                                                           0.0s
 => CACHED [2/5] WORKDIR /app                                                                               0.0s
 => CACHED [3/5] COPY requirements.txt ./                                                                   0.0s
 => CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt                                         0.0s
 => CACHED [5/5] COPY . .                                                                                   0.0s
 => exporting to image                                                                                      0.1s
 => => exporting layers                                                                                     0.0s
 => => exporting manifest sha256:5a3c67b04b98b1f67e3fc1a93590095503a085b264645c3cd6591cb177e2b252           0.0s
 => => exporting config sha256:fb1808b1736cdec10ceb428ff0fd6e25c972b86118b5b127001fab9c2fc8fa0a             0.0s
 => => exporting attestation manifest sha256:b59ce317b93fb0fbf205b955ac51c9d7fe967bef88cc29bd07817b517c21e  0.0s
 => => exporting manifest list sha256:8e8b90ccd7ad961c63a7f03a3c971ed1c82b1244b0ac6a8123e83f4cf0cdc885      0.0s
 => => naming to docker.io/library/hw5-mcp:latest                                                           0.0s
 => => unpacking to docker.io/library/hw5-mcp:latest                                                        0.0s

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/swjntv3wf0z92jgjbjrowhf9j
PS C:\Users\User\Desktop\mcp_server\starter> docker run -d --name hw5-mcp -p 127.0.0.1:8000:8000 hw5-mcp
33d937f4cc979603d4fbfe900b37c5da9edcdbccfbd8c756e0832e9a56c3edd6
PS C:\Users\User\Desktop\mcp_server\starter> docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                      NAMES
33d937f4cc97   hw5-mcp   "python ./server.py …"   5 seconds ago   Up 4 seconds   127.0.0.1:8000->8000/tcp   hw5-mcp
PS C:\Users\User\Desktop\mcp_server\starter>
```
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
```
PS C:\Users\User\Desktop\mcp_server\starter> docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                      NAMES
33d937f4cc97   hw5-mcp   "python ./server.py …"   3 minutes ago   Up 3 minutes   127.0.0.1:8000->8000/tcp   hw5-mcp
PS C:\Users\User\Desktop\mcp_server\starter> mcp '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"zxclient","version":"1.0"}}}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 03:06:51 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
PS C:\Users\User\Desktop\mcp_server\starter> $MCPVersion = "2025-11-25"
PS C:\Users\User\Desktop\mcp_server\starter> mcp '{"jsonrpc":"2.0","method":"notifications/initialized"}'
HTTP/1.1 202 Accepted
date: Thu, 17 Dec 2026 03:07:09 GMT
server: uvicorn
content-type: application/json
content-length: 0

PS C:\Users\User\Desktop\mcp_server\starter> mcp '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 03:07:19 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
PS C:\Users\User\Desktop\mcp_server\starter> mcp '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 03:07:24 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
PS C:\Users\User\Desktop\mcp_server\starter> mcp '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
HTTP/1.1 200 OK
date: Thu, 17 Dec 2026 03:07:27 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
PS C:\Users\User\Desktop\mcp_server\starter>
```

Скриншот:

![Скрин](assets/8.png)

## 10. Вопрос ассистенту

Для демонстрации вызова я чуть чуть изменил сервер, понизил уровень логгирования до `trace`, что бы более наглядно показать вызовы MCP

- Название клиента и способ подключения к серверу на ВМ (без секретов):  
VS Code + GitHub Copilot, способ подключения - Streamable HTTP, MCP запущен локально в Docker контейнере из предыдущего подзадания
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:  
Вопрос про клуб `orbit`:
![Клуб](assets/10-lower.png)
Вопрос про клуб `ORBIT`:
![Клуб](assets/10-upper.png)