## General

* "Custom outbound settings" will be merged into the corresponding outbound.  However, the labels will be automatically generated.
* "Custom settings" will be merged with the final configuration.

## VMess

* User ID: UUID. If you write a non-uuid string, it will be generated as UUID v5 by [this](https://datatracker.ietf.org/doc/html/rfc4122#section-4.3) specification.

* [Global padding](https://sing-box.sagernet.org/configuration/outbound/vmess/#global_padding): This option is [force-enabled in V2Ray for all encryption methods except `aes-128-ctr`](https://github.com/v2fly/v2ray-core/blob/45e741bae00e2fda57dc8fb911c0ee16fe2e030b/proxy/vmess/outbound/outbound.go#L207).  For compatibility, Husi also forces this option on.  

* [Authenticated length](https://sing-box.sagernet.org/configuration/outbound/vmess/#authenticated_length): This option was added to V2Ray a long time ago to address some [VMess' flaws](https://github.com/v2fly/v2ray-core/pull/940), but it has never been enabled by default. It may cause compatibility problems. 

## VLESS

* Due to lack of specification and breaking change frequently, the VLESS supported by sing-box is not latest. So-called XMUX, VLESS encryption are not supported.

* User ID: UUID. If you write a non-uuid string, it will be generated as UUID v5 by [this](https://datatracker.ietf.org/doc/html/rfc4122#section-4.3) specification.

* The support of REALITY is limited. And we will not put many time to catch up with Xray-core's updates. So it is not recommaned to use VLESS or REALITY in this software.

## Hysteria 1/2

* Support origin or sing-box style port hopping syntax. When sharing, it will use origin style.

  Ports entry example:

  ```
  443,444-445,446:447,999
  ```

* The speed of brutal should be set in the settings -> protocol settings.

* The official Hysteria 1 server default set ALPN as `hysteria`. If you set a different value, you may fail to connect.

## TUIC

In fact, UDP over Stream is used as a UDP relay mode and can't be set with UDP relay mode. Also, it requires sing-box server as a "hard fork protocol".

## Juicity

* The protocol specification declares that [the implementation MUST support BBR](https://github.com/juicity/juicity/blob/412dbe43e091788c5464eb2d6e9c169bdf39f19c/cmd/client/README.md?plain=1#L64). But [the configuration provides congestion control option](https://github.com/juicity/juicity/blob/412dbe43e091788c5464eb2d6e9c169bdf39f19c/config/config.go#L34) and the documentation [said that this field can write `cubic`, `bbr` or `new_reno`](https://github.com/juicity/juicity/blob/412dbe43e091788c5464eb2d6e9c169bdf39f19c/cmd/client/README.md?plain=1#L64). However, dramically in fact, it just implements BBR and [other congestion controls are linked to BBR](https://github.com/daeuniverse/outbound/blob/00c4fbb38759a34c2693030dfc5947794d97dd5b/protocol/tuic/common/congestion.go#L15-L22).

* [Juicity #140](https://github.com/juicity/juicity/issues/140) points out that Juicity has invalid DNS behavior. So when using FakeDNS, the core implemented Juicity will be forced enabled.

## WireGuard

* `Reserved` field originally is a WireGuard reserved field ( see [protocol specification](https://www.wireguard.com/protocol/) ), consisting of 3 uint8 (byte) and all should be 0. However, due to the fact that Cloudflare WARP use this field as an authentication method in some way and disable the request from some country / area without editing this field, the usage of this filed was found and abused widely.

  Support write this filed as a list ( one line one value or split by comma ) or base64 encode the raw bytes.

## AnyTLS

* The original server implementation [only to use self-signed certificate](https://github.com/anytls/anytls-go/blob/4636d90462fa21a510420512d7706a9acf69c7b9/cmd/server/main.go#L63-L68), so if you are using it, you have to enable "Allow insecure", or you can use tools-get cert to pin the cert ( It is noticeable that if you restart your server, the cert will be generated again. ). Reference: [AnyTLS documentation](https://github.com/anytls/anytls-go/blob/main/docs/faq.md#为什么选项这么少--为什么是自签证书)

* Some network hit showcase the usage that combines AnyTLS and REALITY. Yes, sing-box can do this. But this may be the accident production of implementing the protocol with sing-box. The developers of mihomo declare that unless the author of AnyTLS creates Pull Request themselves, the will not allow this usage. Husi also decide not not do it.

## HTTP

Support UDP over TCP, but require the server using sing-box.

The original sing-box client does not support UDP over TCP, while the server support it for no reason. So husi support it.

## NaïveProxy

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

Yet another QUIC based protocol based on [JLS](https://github.com/JimmyHuang454/JLS), implemented in rust.

Thanks to the rust implementation and some meticulous MTU settings, with Android VPN protection, although through socks forwarding, it still as fast as other QUIC based protocol provided by sing-box directly.

## Common

### TLS


### Implementations of Certificate Hash Pinning

| Type                          | Supporters    | Features                                                                                                                                                                                                                                                                                                             |
| ----------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pin cert sha256               | \*ay, Juicity | A method for calculating the hash of a certificate chain that was "re-invented" by V2Ray. It concatenates the entire certificate chain together before calculating the sha256's base64 value. It is less flexible and generally used for the long-term use of a single, self-signed certificate without replacement. |
| Fingerprint                   | Mihomo        | The sha256 hex value is used to match **any certificate in the certificate chain**. It is so flexible that it can be used to pin a Certificate Authority (CA) or a leaf certificate.                                                                                                                                 |
| pinSHA256                     | Hysteria2     | The lax behavior of fingerprint is [considered unsafe](https://github.com/apernet/hysteria/pull/1449), so Hysteria2 only match sha256 with end-entity certificate.                                                                                                                                                   |
| Certificate public key sha256 | sing-box      | Verifies only the certificate's **public key** and not other information, allowing the pin to remain valid even after the certificate is renewed.                                                                                                                                                                    |

#### uTLS

* Each option maps to the newest version of fingerprint.
* In fact, `random` pick a fingerprint between Chrome, FIrefox, Edge, Safari or IOS.
* `randomized` generates a unique fingerprint.
* `random` and `randomized` are picked and generated when core starting. So switching / reloading configuration not update them.

#### ECH

* If you not set ECH config, software will try to get ECH config from DNS record `HTTPS`.
* When using with uTLS, just fingerprint `chrome` and `firefox` can work.
* In fact, so-called `android` fingerprint is `android_11_okhttp`.
* QUIC proxy provided by sing-box also support it.