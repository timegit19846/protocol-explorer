# HTTP Proxy

*Forward proxy and CONNECT*

Посредник, отправляющий запросы от имени клиента.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | 8080, 3128 | RFC 9110 (CONNECT: §9.3.6) |

## Как проходит обмен

1. Настройка прокси (Proxy Settings)
2. Обращение к прокси (To the Proxy)
3. Полный URL (The Whole URL)
4. Прокси скачивает страницу (Proxy Fetches It)
5. Передача клиенту (Page Passed On)
6. HTTPS: метод CONNECT (HTTPS: CONNECT)
7. Внутри туннеля (In the Tunnel)

## Связи

- [HTTP](http.md)
- [Reverse Proxy](reverse.md)
- [SOCKS5](socks.md)

[← К оглавлению](../README.md)
