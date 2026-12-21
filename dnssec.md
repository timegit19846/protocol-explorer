# DNSSEC

*Signed DNS answers*

Подписывает DNS-записи, защищая от подмены; не шифрует.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | — | RFC 4033, 4034, 4035 |

## Как проходит обмен

1. Обычный запрос (Ask as Usual)
2. Подписанный ответ (Signed Answer)
3. Ключи зоны (The Zone’s Keys)
4. Поручительство .com (Vouched by .com)
5. До корня (Up to the Root)
6. Проверенный ответ (A Checked Answer)

## Связи

- [DNS](dns.md)

[← К оглавлению](../README.md)
