TX device implements complete TCP/IP stack. It uses IP address **192.168.1.238** by default. There is no DHCP server, so to establish connection, computer have to have its configuration set manually. Working set of parameters is listed below.
* IP address: **192.168.1.1**
* Subnet mask: **255.255.255.0**
* Gateway: **127.0.0.1**

Services
===

UDP/RTP video
---

Video is transmitted through RTP-like protocol to broadcast. The transmission is started as soon as Ethernet is plugged in and is sent to broadcast address **239.255.42.42**. Both input and output port is **5004**. It can be received by VLC by opening network stream from:
`udp://@239.255.42.42:5004`

HTTP server
---
Device has working HTTP server on standard port - **80**. It is available on its IP address **192.168.1.238**. On most firmwares, including stock it allows to only upload new firmware through its interface. It is known to have some hidden features.

More info on [HTTP server](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/HTTP-server) page.

Port 7000
---
Unknown service.

Port 7002
---
Unknown service.

Port 9001
---
Unknown service.

Telnet
---
Available on port 9999, but only on some firmwares. Not present on stock.