# WebSocket

*Two-way web messaging*

Постоянный двусторонний канал; начинается с HTTP-запроса.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | 80/443 | RFC 6455 |

## Как проходит обмен

1. TCP-соединение (TCP Connection)
2. Запрос на переход (Ask to Upgrade)
3. Смена протокола (Switch Protocols)
4. Обновления на лету (Live Updates)
5. Поддержание связи (Keeping It Alive)
6. Закрытие (Closing)

## Связи

- [HTTP](http.md)
- [TCP](tcp.md)
- [WebRTC](webrtc.md)

[← К оглавлению](../README.md)
