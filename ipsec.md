# IPsec

*IKEv2 and ESP*

Шифрует и проверяет IP-пакеты в VPN.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 3, сетевой | UDP 500/4500 | RFC 7296, RFC 4303 |

## Как проходит обмен

1. IKE_SA_INIT: ключи (IKE_SA_INIT)
2. NAT на пути (A NAT in the Way)
3. IKE_AUTH: проверка (IKE_AUTH)
4. Вход в туннель (Into the Tunnel)
5. Туда и обратно (Out and Back)
6. Какой VPN выбрать (Which VPN?)

## Связи

- [IP](ip.md)
- [WireGuard](wireguard.md)

[← К оглавлению](../README.md)
