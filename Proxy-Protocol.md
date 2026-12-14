## General

* "Custom outbound settings" will be merged into the corresponding outbound.  However, the labels will be automatically generated.
* "Custom settings" will be merged with the final configuration.

## VMess

* User ID: UUID. If you write a non-uuid string, it will be generated as UUID v5 by [this](https://datatracker.ietf.org/doc/html/rfc4122#section-4.3) specification.

* [Global padding](https://sing-box.sagernet.org/configuration/outbound/vmess/#global_padding): This option is [force-enabled in V2Ray for all encryption methods except `aes-128-ctr`](https://github.com/v2fly/v2ray-core/blob/45e741bae00e2fda57dc8fb911c0ee16fe2e030b/proxy/vmess/outbound/outbound.go#L207).  For compatibility, Husi also forces this option on.  

* [Authenticated length](https://sing-box.sagernet.org/configuration/outbound/vmess/#authenticated_length): This option was added to V2Ray a long time ago to address some [VMess' flaws](https://github.com/v2fly/v2ray-core/pull/940), but it has never been enabled by default. It may cause compatibility problems. 

## VLESS

* Due to lack of specification and breaking change frequently, the VLESS supported by sing-box is not latest. So-called XMUX, reverse proxy are not supported.

* The reason why Husi forked sing-box to implement encryption is to add missing "asymmetric encryption protocol" (SSH is, but it is not suitable for bypass GFW.) .

* User ID: UUID. If you write a non-uuid string, it will be generated as UUID v5 by [this](https://datatracker.ietf.org/doc/html/rfc4122#section-4.3) specification.

* The support of REALITY is limited. And we will not put many time to catch up with Xray-core's updates. So it is not recommaned to use VLESS or REALITY in this software.

* Because multiplex packs the traffic based on magic address, so when enabling multiplex the function of `xtls-rprx-vison` totally not work. So in the old version we prevent enable these two settings at the same time. However, there is an evil usage: use sing-box service and enable multiplex and set flow at the same time. In this situation, client can choose to make flow work or use multiplex easily.

## Hysteria 1/2

* Plugin since [v2.8.2](https://github.com/HyNetworks/hysteria/releases/tag/app%2Fv2.8.2) has omitted datagram in QUIC's handshake. This change disallowed new version to connect to legacy server (neither sing-box or official). Using core-implemented Hysteria2 or upgrade server to resolve this problem.

* Support origin or sing-box style port hopping syntax. When sharing, it will use origin style.

  Ports entry example:

  ```
  443,444-445,446:447,999
  ```

* Hysteria2 supports random port hopping interval. Syntax: `10s-20s`. Also, you can input a single duration.

* The speed of brutal should be set in the settings -> protocol settings.

* The official Hysteria 1 server default set ALPN as `hysteria`. If you set a different value, you may fail to connect.

## TUIC

In fact, UDP over Stream is used as a UDP relay mode and can't be set with UDP relay mode. Also, it requires sing-box server as a "hard fork protocol".

## Juicity

* The protocol specification declares that [the implementation MUST support BBR](https://github.com/juicity/juicity/blob/412dbe43e091788c5464eb2d6e9c169bdf39f19c/cmd/client/README.md?plain=1#L64). But [the configuration provides congestion control option](https://github.com/juicity/juicity/blob/412dbe43e091788c5464eb2d6e9c169bdf39f19c/config/config.go#L34) and the documentation [said that this field can write `cubic`, `bbr` or `new_reno`](https://github.com/juicity/juicity/blob/412dbe43e091788c5464eb2d6e9c169bdf39f19c/cmd/client/README.md?plain=1#L64). However, dramically in fact, it just implements BBR and [other congestion controls are linked to BBR](https://github.com/daeuniverse/outbound/blob/00c4fbb38759a34c2693030dfc5947794d97dd5b/protocol/tuic/common/congestion.go#L15-L22).

* [Juicity #140](https://github.com/juicity/juicity/issues/140) points out that Juicity has invalid DNS behavior. So when using FakeDNS, the core implemented Juicity will be forced enabled.

## WireGuard

* `Reserved` field originally is a WireGuard reserved field ( see [protocol specification](https://www.wireguard.com/protocol/) ), consisting of 3 uint8 (byte) and all should be 0. However, due to the fact that Cloudflare WARP use this field as an authentication method in some way, the usage of this filed was found and abused widely.

  Support write this filed as a list ( one line one value or split by comma ) or base64 encode the raw bytes.

## AnyTLS

* The original server implementation [only to use self-signed certificate](https://github.com/anytls/anytls-go/blob/4636d90462fa21a510420512d7706a9acf69c7b9/cmd/server/main.go#L63-L68), so if you are using it, you have to enable "Allow insecure", or you can use tools-get cert to pin the cert ( It is noticeable that if you restart your server, the cert will be generated again. ). Reference: [AnyTLS documentation](https://github.com/anytls/anytls-go/blob/main/docs/faq.md#为什么选项这么少--为什么是自签证书)

* Some network hit showcase the usage that combines AnyTLS and REALITY. Yes, sing-box can do this. But this may be the accident production of implementing the protocol with sing-box. Unless AnyTLS's author admit/suggest this usage, or we will never add it.

* This protocol is widely used in paid proxy providers and most of them tend to skip cert verification for it. And the protocol's client metadata can be used for discrimination. 

## HTTP

UDP is implemented based on [RFC 9298 Proxying UDP in HTTP](https://datatracker.ietf.org/doc/html/rfc9298)'s `CONNECT-UDP`.

## MASQUE

* The "WARP mode" uses Cloudflare WARP's so-called "MASQUE", which is a **private protocol** based on the design of standard MASQUE. If enabled, these config will be applied:

  ```json
  {
    "protocol": "cf-connect-ip",
    "path": "/",
    "http2_connect_mode": "plain",
    "capsule_include_context_id": false,
    "headers": {
      "Host": "cloudflareaccess.com",
      "cf-connect-proto": "cf-connect-ip",
      "pq-enabled": "false"
    }
  }
  ```

  If you set your own path or same name headers, your will override the defaults.

### Migrating from usque

If you already registered with [usque](https://github.com/Diniboy1123/usque), you can map its `config.json` fields and CLI flags 1-to-1 to Husi's MASQUE settings:

| usque config / flag | Husi MASQUE setting | Notes |
| --- | --- | --- |
| - | **WARP Mode** | Must be enabled; defaults SNI to `consumer-masque.cloudflareclient.com` when SNI is blank |
| `endpoint_v4` / `endpoint_v6` | **Server Address** | Used with HTTP/3 (default); use `endpoint_v6` if `-6` / `--ipv6` was used |
| `endpoint_h2_v4` / `endpoint_h2_v6` | **Server Address** | Used with HTTP/2 (`--http2`); if `endpoint_h2_v4` is empty, usque defaults to `162.159.198.2` |
| `-P` / `--connect-port` | **Server Port** | Default `443` |
| `--http2` | **HTTP Version** | Default `3` (HTTP/3); set to `2` (HTTP/2) if `--http2` was used |
| `ipv4`, `ipv6` | **Local Address** | Append CIDR prefixes (e.g. `172.16.0.2/32` and `2606:4700:110::2/128`), one per line; omit the corresponding address if `-F` or `-S` was used |
| `-m` / `--mtu` | **MTU** | Default `1280` |
| *(enable)* | **TLS** | Must be enabled (required by WARP mode) |
| `-s` / `--sni-address` | **SNI** | Defaults to `consumer-masque.cloudflareclient.com` in WARP mode when left blank; fill in if using a custom SNI (e.g. `zt-masque.cloudflareclient.com`) |
| `--insecure` | **Allow Insecure** | Enable only if `--insecure` was used in usque to skip endpoint public key pinning |
| `endpoint_pub_key` | **Certificate Public Key Sha256** | Convert the PEM public key to Base64-encoded SHA-256 of its PKIX DER bytes (see below) |
| `private_key` | **Client Key**, **Client Certificate** | Convert to a PEM private key and generate a self-signed PEM certificate (see below) |
| `id`, `access_token` | *Not needed* | Only used by usque for Cloudflare API registration/account management |

* **Converting `private_key` to Client Key and Client Certificate**

  `usque` stores `private_key` as a Base64-encoded ASN.1 DER ECDSA private key and generates a temporary self-signed certificate at runtime. Husi (sing-box) requires both **Client Key** and **Client Certificate** in PEM format (only the public key is checked by Cloudflare WARP, so the certificate subject and validity period do not matter):

  ```bash
  # Convert private_key from config.json to PEM (paste into "Client Key")
  printf '%s' '<private_key>' | base64 -d | openssl ec -inform DER -outform PEM -out client.key

  # Generate a self-signed PEM certificate from it (paste into "Client Certificate")
  openssl req -new -x509 -key client.key -out client.crt -days 3650 -subj "/CN=WARP"
  ```

* **Converting `endpoint_pub_key` to Certificate Public Key Sha256**

  `usque` pins the endpoint using `endpoint_pub_key` (a PEM-encoded PKIX public key), which maps to **Certificate Public Key Sha256** (Base64-encoded) in Husi's TLS settings:

  ```bash
  # Save endpoint_pub_key from config.json as pub.pem, then compute its SHA-256 Base64
  openssl pkey -pubin -in pub.pem -outform DER | openssl dgst -sha256 -binary | base64
  ```

  Paste the output into **Certificate Public Key Sha256** (alternatively, you can enable **Allow Insecure** to skip pinning, though pinning is recommended).

## NaïveProxy

Not support custom certificate. Refer: [Options against spirit of naiveproxy](https://github.com/SagerNet/SagerNet/issues/337).  But considersing some debug situation or others, we still support custom SNI.

Sing-box added some options that original implementation does not have:
- QUIC congestion control
- ECH
- UDP Over TCP

    When using official implementation, UDP Over TCP also can be enabled. Principle:

```mermaid
graph TD
    A[user] -- "UDP packet" --> B[sing-box client];
    B -- "Socks5<br/>(with UoT magic address sp.v2.udp-over-tcp.arpa)" --> C[naiveproxy client];
    C -- "forward connection as is<br/>" --> D[sing-box server];
```

## ShadowQUIC

Yet another QUIC based protocol based on [JLS](https://github.com/JimmyHuang454/JLS), implemented in rust.

Thanks to the rust implementation and some meticulous MTU settings, with Android VPN protection, although through socks forwarding, it still as fast as other QUIC based protocol provided by sing-box directly.

### SunnyQUIC

* Extra path format example:

  ```
  backport.example.com:8443
  [::1]:443
  wlan0 -> 1.1.1.1:443
  0.0.0.0:0 -> example.com:443
  ```

  One line one item. For each line: If it not includes "->", it is remote address; if it includes "->", the content before "->" is the bind target. which can be an IP or a network interface name, and the content after "->" is the remote address.

## Mieru

* Traffic pattern: Due to this field includes dozens of options and may have breaking changes in the future, you should input raw JSON or the base64 string expoted by `mieru export traffic-pattern` into it. Reference: <https://github.com/enfein/mieru/blob/main/docs/traffic-pattern.md>

## OpenConnect

* The interactive authentication has dialog and system notification. But if you miss them, you can also finish it in dashboard. Some information will be cached after authentication successed, you can clean them manually.

* Some paramaters does not be exposed as GUI preference. You can use custom configuration to configure them. Or if you think some of them is important to be exposed in GUI, welcome to submit feature request.

## OpenVPN

* Some paramaters does not be exposed as GUI preference. You can use custom configuration to configure them. Or if you think some of them is important to be exposed in GUI, welcome to submit feature request.

## Custom plugin

Custom plugin allows you run **any** executable file as plugin. It's design is inspired by [nekoray's custom core](https://matsuridayo.github.io/n-extra_core/).

The detailed usage refer to [document -- custom plugin](https://github.com/xchacha20-poly1305/husi/blob/dev/docs/custom-plugin.mod).

> [!CAUTION]
> Security alert ([GHSA-q6pm-rh93-9hr5](https://github.com/xchacha20-poly1305/husi/security/advisories/GHSA-q6pm-rh93-9hr5)):
> This mechanism runs **any** executable file, so the attacker can take use of it by sharing custom plugin with malicious script. Consider from the security angle, we have disabled sharing custom plugin via internal link (`husi://`) and export/import custom plugin from backup.
>
> If somebody share you a guidance to use their custom plugin, take care of it. If you are unsure, ask LLM for help.
>
> Extra alert: When running Hysteria 2 as server, it supports [verification via command](https://hysteria.network/docs/advanced/Full-Server-Config/#command-authentication), this feature may be used to attack. Other cores that writer does not known may have the similar mechanism, so you must review them carefully.

## Common

### Multiplex and TCP-Brutal

* Sing-mux is a **private protocol** invented by sing-box, using magic address `sp.mux.sing-box.arpa:444`. It is a different protocol with *ray's `mux.cool`, so they are incompatible.
* Sing-mux packs the data of each stream, with which can implement UDP over TCP or make the protocol that not supports UDP Fullcone due to the design flaw support fullcone.
* [TCP-Brutal](https://github.com/apernet/tcp-brutal) is a brute-force packet sending congestion control came from Hysteria. Because it's manual-set speed only work independently for each connection, so it requires multiplex to ensure their is only one connection exist. So in sing-box TCP-Brutal is forced couple with sing-mux and cann't be used with other protocols/transports that are able to multiplex.

### UDP Over TCP

* [UDP Over TCP](https://sing-box.sagernet.org/configuration/shared/udp-over-tcp/) is a **private protocol** invented in the area of SagerNet. It bumped to version 2 in the area of sing-box. The magic address of version 2 is `sp.v2udp-over-tcp.arpa`.
* Because sing-mux packs the requests again so it implement UDP over TCP, so it is meaningless to enable sing-mux and UDP Over TCP at the same time.

### V2Ray transport

These so-called "transports" are a set of **private protocols** invented by *ray, are not parts of original protocols and have invalid semantics. They lack of standard but are used widely, making long-term language corruption. So in sing-box, only *ray-related protocols support them.

Unsupported transports:
- mKCP: Brute-force packet sending but low-performance, and [its co-called "encryption" can be detected precisely](https://github.com/v2ray/v2ray-core/issues/2530).
- Meek: As a transport transplanted from Tor, it uses **massive** HTTP request to community. But it is very slow. It is designed to abuse CDN and to use in the extreme environments. ("The speed of this protocol is limited, not for using up the 10G bandwidth, but pray for the invaluable family latter to be sent successfully. ")
- XHTTP: Called "SplitHTTP" before. The master of abusing CDN. It's various mechanism are all for abusing CDN. It creatively use HTTP/3 to pass the CDN and has advanced design that split upload and download connections.
- mekya:: Combined with meek's HTTP ideas and mKCP's brute-force packet sending. ("Pray that the light to be reflected into the windy and snow.")

Below is supported transports:

#### HTTP

* If not enabled TLS, uses HTTP/1.1 and is similar to *ray's so-called "tcp" transports "http obfuscation". If enabled TLS, uses HTTP/2. This feature may cause incompatible.

#### WebSocket

* In most of the time it is used to abuse CDN.
- The early data is compatible with Xray-invented format that append `?ed=2048`. In this format, the effect is equal to set `max_early_data` to `2048` and set `early_data_header_name` to `Sec-WebSocket-Protocol`.
- If set `max_early_data` but without `early_data_header_name`, the early data will be appended after the path.

#### QUIC

* Not support *ray's "encryption".
* In *ray, it's default ALPN is `h2,http/1.1`, but in sing-box, it is `h3` due to a mistake Pull Request. So the interconnection between sing-box and *ray may fail due to this reason.
* Poor performance. It is recommended to use other QUIC-based protocol.

#### gRPC

* The original propose of this transport is to explore another way to abuse CDN instead of WebSocket. Originated from [gun](https://github.com/Qv2ray/gun).
* The build of husi didn't include full gRPC, but to use `grpclite`, which is only a gRPC emulator, aiming at abusing CDN. This is not real and full gRPC implementation, so it's compatibility may be poor.
* Not compatible with Xray's `multiMode` `authority` or strange usages like using emoji as service.

#### HTTPUpgrade

* Only "perform" WebSocket Upgrade handshake to cheat the CDN, then the rest requests will be forward directly without HTTP/WebSocket packing, which ensure it's performance is better than WebSocket. It is applied to abuse CDN with higher performance.
* Not support early data.

### TLS


### Implementations of Certificate Hash Pinning

| Type                          | Supporters    | Features                                                                                                                                                                                                                                                                                                             |
| ----------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pin cert sha256               | \*ay, Juicity | A method for calculating the hash of a certificate chain that was "re-invented" by V2Ray. It concatenates the entire certificate chain together before calculating the sha256's base64 value. It is less flexible and generally used for the long-term use of a single, self-signed certificate without replacement. |
| Fingerprint                   | Mihomo        | The sha256 hex value is used to match **any certificate in the certificate chain**. It is so flexible that it can be used to pin a Certificate Authority (CA) or a leaf certificate.                                                                                                                                 |
| pinSHA256                     | Hysteria2     | The lax behavior of fingerprint is [considered unsafe](https://github.com/apernet/hysteria/pull/1449), so Hysteria2 only match sha256 with end-entity certificate.                                                                                                                                                   |
| Certificate public key sha256 | sing-box      | Verifies only the certificate's **public key** and not other information, allowing the pin to remain valid even after the certificate is renewed.                                                                                                                                                                    |

#### uTLS

* Based on [The Parrot is Dead](https://people.cs.umass.edu/~amir/papers/parrot.pdf) and the lack of maintenance ( ~~Due to president Donald Trump limited the budget~~ ), using uTLS currently may be easier to be blocked than Go original fingerprint.
* Each option maps to the newest version of fingerprint.
* So-called `android` fingerprint is `android_11_okhttp`.
* In fact, `random` pick a fingerprint between Chrome, Firefox, Edge, Safari or IOS.
* `randomized` generates a unique fingerprint.
* `random` and `randomized` are picked and generated at random when application starting. So switching / reloading configuration not update them.

#### ECH

* If you not set ECH config, software will try to get ECH config from DNS record `HTTPS`.
* When using with uTLS, only a little part of fingerprint works.
* QUIC proxy provided by sing-box also support it.