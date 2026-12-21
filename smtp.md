# SMTP

*Simple Mail Transfer Protocol*

Отправляет письма.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | 25, 465, 587 | RFC 5321, RFC 6409 |

## Как проходит обмен

1. Защищённое соединение (Connect Securely)
2. Приветствие и вход (Greeting & Login)
3. Отправка письма (Send the Message)
4. Поиск сервера получателя (Find Bob’s Server)
5. Передача между серверами (Server to Server)
6. Доставка (Deliver)

## Связи

- [IMAP](imap.md)
- [POP3](pop3.md)
- [TCP](tcp.md)

[← К оглавлению](../README.md)
