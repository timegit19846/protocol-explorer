# Протоколы интернета

База знаний по 39 урокам [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/) (автор Dilum Sanjaya).

- `index.html`: интерактивный сайт
- `notes/`: 39 связанных между собой заметок

## Оглавление по уровням OSI

### 7. Прикладной

[HTTP](notes/http.md) · [HTTPS](notes/https.md) · [WebSocket](notes/websocket.md) · [WebRTC](notes/webrtc.md) · [SIP](notes/sip.md) · [RTSP](notes/rtsp.md) · [RTMP](notes/rtmp.md) · [BGP](notes/bgp.md) · [DNS](notes/dns.md) · [DNS over HTTPS](notes/doh.md) · [DNSSEC](notes/dnssec.md) · [DHCP](notes/dhcp.md) · [NTP](notes/ntp.md) · [Captive Portal](notes/portal.md) · [SMTP](notes/smtp.md) · [POP3](notes/pop3.md) · [IMAP](notes/imap.md) · [FTP](notes/ftp.md) · [SMB](notes/smb.md) · [SSH](notes/ssh.md) · [HTTP Proxy](notes/proxy.md) · [Reverse Proxy](notes/reverse.md) · [Modbus](notes/modbus.md)

### 6. Представления

[TLS/SSL](notes/tls.md)

### 5. Сеансовый

[SOCKS5](notes/socks.md)

### 4. Транспортный

[QUIC](notes/quic.md) · [TCP](notes/tcp.md) · [UDP](notes/udp.md)

### 3. Сетевой

[IP](notes/ip.md) · [IPv6](notes/ipv6.md) · [ICMP](notes/icmp.md) · [IGMP](notes/igmp.md) · [WireGuard](notes/wireguard.md) · [IPsec](notes/ipsec.md)

### 2. Канальный

[Ethernet](notes/ethernet.md) · [PPPoE](notes/pppoe.md) · [Wi-Fi](notes/wifi.md) · [WPA3](notes/wpa3.md) · [RADIUS](notes/radius.md)

## Кто на чём работает

Стрелка ведёт от протокола к тому, что передаётся поверх него.

```mermaid
flowchart BT
  L[Ethernet / Wi-Fi] --> IP
  IP --> TCP
  IP --> UDP
  TCP --> TLS --> HTTPS
  TCP --> SMTP
  TCP --> SSH
  UDP --> DNS
  UDP --> DHCP
  UDP --> QUIC --> H3[HTTP/3]
```

## Что происходит при открытии сайта

```mermaid
flowchart TD
  A[DHCP: получаем IP-адрес] --> B[DNS: узнаём адрес сайта]
  B --> C[TCP: открываем соединение]
  C --> D[TLS: включаем шифрование]
  D --> E[HTTP: получаем страницу]
```
