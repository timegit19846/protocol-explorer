# HTTPS

*HTTP Secure*

HTTP под защитой TLS.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | 443 | RFC 9110, RFC 8446 |

## Как проходит обмен

1. Защищённый запрос (Secure Request)
2. Поиск в DNS (DNS Lookup)
3. Рукопожатие TCP (TCP Handshake)
4. Рукопожатие TLS (TLS Handshake)
5. Зашифрованный обмен (Encrypted Exchange)
6. Отрисовка страницы (Page Rendering)

## Связи

- [DNS over HTTPS](doh.md)
- [HTTP](http.md)
- [QUIC](quic.md)
- [Reverse Proxy](reverse.md)
- [TLS/SSL](tls.md)

[← К оглавлению](../README.md)
