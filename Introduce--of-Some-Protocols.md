## VMess

* [Global padding](https://sing-box.sagernet.org/configuration/outbound/vmess/#global_padding): This option is [force-enabled in V2Ray for all encryption methods except `aes-128-ctr`](https://github.com/v2fly/v2ray-core/blob/45e741bae00e2fda57dc8fb911c0ee16fe2e030b/proxy/vmess/outbound/outbound.go#L207).  For compatibility, Husi also forces this option on.  

* [Authenticated length](https://sing-box.sagernet.org/configuration/outbound/vmess/#authenticated_length): This option was added to V2Ray a long time ago to address some [VMess' flaws](https://github.com/v2fly/v2ray-core/pull/940), but it has never been enabled by default. It may cause compatibility problems. 


## Hysteria 1/2

Hysteria1 has stopped supporting internal port hopping since v0.7. Please use plugin instead.

Support origin or sing-box style port hopping syntax. When sharing, it will use origin style.

## Juicity

No "Advanced plugin" supports anymore. Please use common Juicity plugin.