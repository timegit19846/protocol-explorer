# DNS over HTTPS

*Private DNS lookups*

Прячет DNS-запросы внутри HTTPS.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | 443 | RFC 8484 |

## Как проходит обмен

1. Обычный DNS (Plain DNS)
2. Соединение HTTPS (An HTTPS Link)
3. Скрытый запрос (Sealed Question)
4. Скрытый ответ (Sealed Answer)
5. Что всё ещё видно (What Still Shows)

## Связи

- [DNS](dns.md)
- [HTTPS](https.md)

[← К оглавлению](../README.md)
