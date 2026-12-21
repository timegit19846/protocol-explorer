# TLS/SSL

*Transport Layer Security*

Шифрует соединение и проверяет сервер по сертификату.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 6, представления | — | — |

## Как проходит обмен

1. Приветствие клиента (Client Hello)
2. Приветствие сервера (Server Hello)
3. Сертификат (Certificate)
4. Завершение рукопожатия (Finished)
5. Шифрованные данные (Encrypted Data)
6. Закрытие (Closing)

## Связи

- [HTTPS](https.md)
- [QUIC](quic.md)
- [Reverse Proxy](reverse.md)
- [TCP](tcp.md)

[← К оглавлению](../README.md)
