# DNS

*Domain Name System*

Переводит доменное имя в IP-адрес.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | UDP/TCP 53 | RFC 1034, RFC 1035 |

## Как проходит обмен

1. Запрос к резолверу (Ask the Resolver)
2. Корневой сервер (Root Server)
3. Сервер зоны .com (.com TLD Server)
4. Авторитетный сервер (Authoritative Server)
5. Ответ и кеш (Answer & Cache)

## Связи

- [DHCP](dhcp.md)
- [DNSSEC](dnssec.md)
- [DNS over HTTPS](doh.md)
- [Captive Portal](portal.md)
- [TCP](tcp.md)
- [UDP](udp.md)

[← К оглавлению](../README.md)
