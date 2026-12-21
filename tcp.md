# TCP

*Transmission Control Protocol*

Надёжная доставка по порядку; соединение открывается тремя шагами.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 4, транспортный | — | RFC 9293 |

## Как проходит обмен

1. Открытие соединения (Open Connection)
2. Отправка данных (Send Data)
3. Два сегмента в ответ (Two Segments Back)
4. Замечен пропуск (A Gap Is Noticed)
5. Повторная отправка (Resend the Gap)
6. Закрытие соединения (Close Connection)

## Связи

- [BGP](bgp.md)
- [DNS](dns.md)
- [FTP](ftp.md)
- [HTTP](http.md)
- [IMAP](imap.md)
- [IP](ip.md)
- [Modbus](modbus.md)
- [POP3](pop3.md)
- [RTMP](rtmp.md)
- [RTSP](rtsp.md)
- [SIP](sip.md)
- [SMB](smb.md)
- [SMTP](smtp.md)
- [SOCKS5](socks.md)
- [SSH](ssh.md)
- [TLS/SSL](tls.md)
- [UDP](udp.md)
- [WebSocket](websocket.md)

[← К оглавлению](../README.md)
