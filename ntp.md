# NTP

*Network Time Protocol*

Синхронизирует часы устройств.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | UDP 123 | RFC 5905 |

## Как проходит обмен

1. Часы расходятся (Clocks Drift)
2. Запрос времени (Ask for the Time)
3. Ответ (The Answer)
4. Расчёт смещения (The Offset)
5. Плавная коррекция (Ease It In)

## Связи

- [UDP](udp.md)

[← К оглавлению](../README.md)
