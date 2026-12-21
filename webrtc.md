# WebRTC

*Browser video calls*

Звук, видео и данные между браузерами напрямую.

| Уровень OSI | Порт | Стандарт |
|---|---|---|
| 7, прикладной | обычно UDP | W3C; RFC 8825 and others |

## Как проходит обмен

1. Вход в звонок (Join the Call)
2. Мой публичный адрес? (Public Address?)
3. Предложение (offer) (The Offer)
4. Ответ (answer) (The Answer)
5. Пробитие NAT (Punch Through)
6. Рукопожатие DTLS (DTLS Handshake)
7. Идут звук и видео (Media Flows)
8. Напрямую между участниками (Peer to Peer)

## Связи

- [SIP](sip.md)
- [UDP](udp.md)
- [WebSocket](websocket.md)

[← К оглавлению](../README.md)
