# Reverse Proxy

*TLS offloading*

Принимает запросы посетителей вместо сервера и передаёт их приложению; часто сам завершает TLS.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | 80, 443 | — |

## Как проходит обмен

1. Входная дверь (The Front Door)
2. Здесь заканчивается TLS (TLS Ends Here)
3. Дальше без шифрования (In the Clear)
4. Ответ приложения (The App Answers)
5. Снова шифрование (Encrypted Again)
6. Три варианта (Three Options)

## Связи

- [HTTP](http.md)
- [HTTPS](https.md)
- [HTTP Proxy](proxy.md)
- [TLS/SSL](tls.md)

[← К оглавлению](../README.md)
