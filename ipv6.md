# IPv6

*Address setup, neighbour discovery*

Новая версия IP с 128-битными адресами.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 3, сетевой | — | RFC 8200, 4861, 4862 |

## Как проходит обмен

1. Локальный адрес (Link-Local First)
2. Поиск маршрутизаторов (Any Routers?)
3. Ответ маршрутизатора (Router Answers)
4. Глобальный адрес (A Global Address)
5. Поиск соседа (Neighbour Lookup)
6. Готово без DHCP (Ready, No DHCP)

## Связи

- [ICMP](icmp.md)
- [IP](ip.md)

[← К оглавлению](../README.md)
