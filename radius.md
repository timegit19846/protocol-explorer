# RADIUS

*802.1X Enterprise Wi-Fi*

Проверяет каждый вход в корпоративный Wi-Fi по стандарту 802.1X.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 2, канальный | UDP 1812/1813 | RFC 2865, 3579, 5216 |

## Как проходит обмен

1. Кто вы? (Who Are You?)
2. Запрос к RADIUS (Ask RADIUS)
3. TLS внутри EAP (TLS Inside EAP)
4. Доказательство ноутбука (Laptop’s Proof)
5. Рукопожатие завершено (Handshake Done)
6. Доступ разрешён (Access-Accept)
7. 4-стороннее рукопожатие (4-Way Handshake)
8. Зачем корпоративный режим (Why Enterprise)

## Связи

- [Ethernet](ethernet.md)
- [PPPoE](pppoe.md)
- [UDP](udp.md)
- [Wi-Fi](wifi.md)
- [WPA3](wpa3.md)

[← К оглавлению](../README.md)
