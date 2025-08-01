## General

* "Custom outbound settings" will be merged into the corresponding outbound.  However, the labels will be automatically generated.
* "Custom settings" will be merged with the final configuration.

## Socks

Add reason: [RFC 1928](https://datatracker.ietf.org/doc/html/rfc1928) defines Socks 5. The other versions also are used widely. And sing-box support it.

## HTTP

Add reason: [RFC 7230](https://datatracker.ietf.org/doc/html/rfc7230) defines HTTP protocol. The HTTP proxy, a part of it, is used widely. And sing-box support it.

Support UDP over TCP, but require the server using sing-box.

The original sing-box client does not support UDP over TCP, while the server support it for no reason. So husi support it.

## Shadowsocks

Add reason: The first pure encrypted tunnel aimming at GFW. Simple and high-performance. It is widely used.. And sing-box support it.

## VMess

Add reason: The protocol invited by proxy platform V2Ray. It was widely used. And sing-box support it.

* [Global padding](https://sing-box.sagernet.org/configuration/outbound/vmess/#global_padding): This option is [force-enabled in V2Ray for all encryption methods except `aes-128-ctr`](https://github.com/v2fly/v2ray-core/blob/45e741bae00e2fda57dc8fb911c0ee16fe2e030b/proxy/vmess/outbound/outbound.go#L207).  For compatibility, Husi also forces this option on.  

* [Authenticated length](https://sing-box.sagernet.org/configuration/outbound/vmess/#authenticated_length): This option was added to V2Ray a long time ago to address some [VMess' flaws](https://github.com/v2fly/v2ray-core/pull/940), but it has never been enabled by default. It may cause compatibility problems. 

## VLESS

Add reason: Widely adopted due to its unique ability to combine with other private protocols, offering robust anti-censorship capabilities, and its strong advertisement. And sing-box support it.

The support of REALITY is limited. And we will not put many time to catch up with Xray-core's updates. So it is not recommaned to use VLESS or REALITY in this software.

## Trojan

Add reason: The first anti-censorship protocol that enables TLS, changging the GFW ecosystem. It, simple and high-oerformance , has been used widely. And sing-box support it.

## Mieru

Add reason: SagerNet and NekoBox support it.

## Hysteria 1/2

Add reason: The most popular QUIC based protocol. It's unique Brutal congesition control algorithm make it lighting fast. It's promotional merchandise also charmful. And sing-box support it.

* Support origin or sing-box style port hopping syntax. When sharing, it will use origin style.

  Ports entry example:

  ```
  443,444-445,446:447,999
  ```

* The speed of brutal should be set in the settings -> protocol settings.

* The official Hysteria 1 server default set ALPN as `hysteria`. If you set a different value, you may fail to connect.

## TUIC

Add reason: The old most popular QUIC protocol based on QUIC, having  high degree of freedom of UDP relay mode. And sing-box support it.

In fact, UDP over Stream is used as a UDP relay mode and can't be set with UDP relay mode. Also, it requires sing-box server as a "hard fork protocol".

## Juicity

Add reason: Aimes to improve the UDP actual experience of TUIC. Also for keep the protocol support of advanced plugin.

* The protocol specification declares that [the implementation MUST support BBR](https://github.com/juicity/juicity/blob/412dbe43e091788c5464eb2d6e9c169bdf39f19c/cmd/client/README.md?plain=1#L64). But [the configuration provides congestion control option](https://github.com/juicity/juicity/blob/412dbe43e091788c5464eb2d6e9c169bdf39f19c/config/config.go#L34) and the documentation [said that this field can write `cubic`, `bbr` or `new_reno`](https://github.com/juicity/juicity/blob/412dbe43e091788c5464eb2d6e9c169bdf39f19c/cmd/client/README.md?plain=1#L64). However, dramically in fact, it just implements BBR and [other congestion controls are linked to BBR](https://github.com/daeuniverse/outbound/blob/00c4fbb38759a34c2693030dfc5947794d97dd5b/protocol/tuic/common/congestion.go#L15-L22).

## WireGuard

Add reason: The protocol that modern enough to be added in to Linux kernel. And sing-box support it.

* `Reserved` field originally is a WireGuard reserved field ( see [protocol specification](https://www.wireguard.com/protocol/) ), consisting of 3 uint8 (byte) and all should be 0. However, due to the fact that Cloudflare WARP use this field as an authentication method in some way and disable the request from some country / area without editing this field, the usage of this filed was found and abused widely.

  Support write this filed as a list ( one line one value or split by comma ) or base64 encode the raw bytes.

## SSH

Add reason: An old protocol. And sing-box support it.

## AnyTLS

Add reason: The first protocol that allows customize padding strategy, which reduce TLS in TLS. And sing-box support it.

* The original server implementation [only to use self-signed certificate](https://github.com/anytls/anytls-go/blob/4636d90462fa21a510420512d7706a9acf69c7b9/cmd/server/main.go#L63-L68), so if you are using it, you have to enable "Allow insecure", or you can use tools-get cert to pin the cert ( It is noticeable that if you restart your server, the cert will be generated again. ). Reference: [AnyTLS documentation](https://github.com/anytls/anytls-go/blob/main/docs/faq.md#为什么选项这么少--为什么是自签证书)

* Some network hit showcase the usage that combines AnyTLS and REALITY. Yes, sing-box can do this. But this may be the accident production of implementing the protocol with sing-box. The developers of mihomo declare that unless the author of AnyTLS creates Pull Request themselves, the will not allow this usage. Husi also decide not not do it.

## NaïveProxy

Add reason: Based on Chromium's network stack, it showcase a real browser's fingerprint perfectlly. And sing-box server support it.

Not support custom certificate. Refer: [Options against spirit of naiveproxy](https://github.com/SagerNet/SagerNet/issues/337).  But considersing some debug situation or others, we still support custom SNI.

Because the sing-box server support UDP over TCP,  we support it, too.

Principle:

```mermaid
graph TD
    A[user] -- "UDP packet" --> B[sing-box client];
    B -- "Socks5<br/>(with UoT magic address sp.v2.udp-over-tcp.arpa)" --> C[naiveproxy client];
    C -- "forward connection as is<br/>" --> D[sing-box server];
```

## Shadow QUIC

Add reason: Yet another QUIC based protocol based on [JLS](https://github.com/JimmyHuang454/JLS), implemented in rust. The protocol head is small. And a protocol based on QUIC that can "steal" the target server's server name.

Thanks to the rust implementation and some meticulous MTU settings, with Android VPN protection, although through socks forwarding, it still as fast as other QUIC based protocol provided by sing-box directly.

## Common

### TLS

#### uTLS

* Each option maps to the newest version of fingerprint.
* In fact, `random` pick a fingerprint between Chrome, FIrefox, Edge, Safari or IOS.
* `randomized` generates a unique fingerprint.
* `random` and `randomized` are picked and generated when core starting. So switching / reloading configuration not update them.

#### ECH

* If you not set ECH config, software will try to get ECH config from DNS record `HTTPS`.
* When using with uTLS, just fingerprint `chrome` and `firefox` can work.
* QUIC proxy provided by sing-box also support it.