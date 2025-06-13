## General

* "Custom outbound settings" will be merged into the corresponding outbound.  However, the labels will be automatically generated.
* "Custom settings" will be merged with the final configuration.

## VMess

* [Global padding](https://sing-box.sagernet.org/configuration/outbound/vmess/#global_padding): This option is [force-enabled in V2Ray for all encryption methods except `aes-128-ctr`](https://github.com/v2fly/v2ray-core/blob/45e741bae00e2fda57dc8fb911c0ee16fe2e030b/proxy/vmess/outbound/outbound.go#L207).  For compatibility, Husi also forces this option on.  

* [Authenticated length](https://sing-box.sagernet.org/configuration/outbound/vmess/#authenticated_length): This option was added to V2Ray a long time ago to address some [VMess' flaws](https://github.com/v2fly/v2ray-core/pull/940), but it has never been enabled by default. It may cause compatibility problems. 


## Hysteria 1/2

Support origin or sing-box style port hopping syntax. When sharing, it will use origin style.

Ports entry example:

```
443,444-445,446:447,999
```

## Juicity

No "Advanced plugin" supports anymore. Please use common Juicity plugin.

## AnyTLS

The original server implementation [only to use self-signed certificate](https://github.com/anytls/anytls-go/blob/4636d90462fa21a510420512d7706a9acf69c7b9/cmd/server/main.go#L63-L68), so if you are using it, you have to enable "Allow insecure", or you can use tools-get cert to pin the cert ( It is noticeable that if you restart your server, the cert will be generated again. ). Reference: [AnyTLS documentation](https://github.com/anytls/anytls-go/blob/main/docs/faq.md#为什么选项这么少--为什么是自签证书)