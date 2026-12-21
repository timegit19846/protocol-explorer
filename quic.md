# QUIC

*HTTP/3 over UDP*

Быстрый защищённый транспорт с TLS 1.3; основа HTTP/3.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 4, транспортный | UDP 443 | RFC 9000, RFC 9114 |

## Как проходит обмен

1. Выбор HTTP∕3 (Choosing HTTP/3)
2. Начальные пакеты (Initial Packets)
3. Ответ сервера (Server Hello)
4. Завершение и GET (Finished + GET)
5. Ответ (The Response)
6. Смена сети (New Network)

## Связи

- [HTTPS](https.md)
- [TLS/SSL](tls.md)
- [UDP](udp.md)

[← К оглавлению](../README.md)
