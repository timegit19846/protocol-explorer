# DHCP

*Dynamic Host Configuration*

Выдаёт устройству IP-адрес, шлюз и DNS-сервер.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | UDP 67/68 | RFC 2131, RFC 2132 |

## Как проходит обмен

1. Адреса ещё нет (No Address Yet)
2. Поиск сервера (Discover)
3. Предложение (Offer)
4. Запрос адреса (Request)
5. Подтверждение (Acknowledge)
6. Продление (Renew)

## Связи

- [DNS](dns.md)
- [IP](ip.md)
- [UDP](udp.md)

[← К оглавлению](../README.md)
