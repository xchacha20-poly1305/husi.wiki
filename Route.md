# DNS

* Format: Old sing-box DNS URL. There are three variants:

  `local` Use the Android system interface to query DNS. Before Android 10, this option can't query the DNS type except `A` and `AAAA`.

  `{address}(:port)` Use UDP DNS. Default port is 53.

  `{schema}://{address}(:port)(path)` Use DNS based on `schema`. Optional `schema`:
    | schema | Default Port | Example                               |
    | ------ | ------------ | ------------------------------------- |
    | udp    | 53           | udp://dns.google:53                   |
    | tcp    | 53           | tcp://223.5.5.5                       |
    | tls    | 853          | tls://1.0.0.1                         |
    | https  | 443          | https://8.8.8.8                       |
    | quic   | 853          | quic://223.6.6.6                      |
    | http3  | 443          | http3://one.one.one.one:443/dns-query |
    | h3     | 443          | h3://dns.alidns.com:443               |

  For the schema based on HTTPS (`https`, `http3` and `h3`), if `path` is not set, default to use `/dns-query`. If you want to use root path, please use `/`.

# Rules

## Overview

* One line corresponds to one rule.

* Uses V2Ray style grammar. But what different from it is that we can use `+dns` ( Defaultly applied by domain rules ) or `-dns` ( Defaultly applied by IP rules ) tag.

    If use `+dns` tag, it will also build DNS rule; If use `-dns` tag, it will not build DNS rule.

Example：

```
set+dns:geosite-microsoft
domain:cloudflare.com
[2001:4860:4860::8888]
full-dns:api.github.com
```

## Domain

* When starts with `set:`, correspond to sing-box rule [rule-set](https://sing-box.sagernet.org/configuration/route/rule/#rule_set).

* When starts with `full:`, correspond to sing-box rule [domain](https://sing-box.sagernet.org/configuration/route/rule/#domain).

* When starts with `domain:`, correspond to sing-box rule [domain_suffix](https://sing-box.sagernet.org/configuration/route/rule/#domain_suffix).

* When starts with `regexp:`, correspnd to sing-box rule [domain_regexp](https://sing-box.sagernet.org/configuration/route/rule/#domain_regex).

* Others correspond to sing-box rule [domain_keyword](https://sing-box.sagernet.org/configuration/route/rule/#domain_keyword).

## IP

If value is `private`, [`ip_is_private`](https://sing-box.sagernet.org/configuration/route/rule/#ip_is_private) will be enabled.

If value is `any` and this is a DNS rule, [`ip_accept_any`](https://sing-box.sagernet.org/zh/configuration/dns/rule/#ip_accept_any) will be enabled.

Besides, all correspond to sing-box rule [`ip_cidr`](https://sing-box.sagernet.org/configuration/route/rule/#ip_cidr).

## Source IP

When value is `private`, enable [`source_ip_is_private`](https://sing-box.sagernet.org/configuration/route/rule/#source_ip_is_private)

Other case plus rule to [`source_ip_cidr`](https://sing-box.sagernet.org/configuration/route/rule/#source_ip_is_private)

# Resources

You can set basic resource provider and add **single** srs rule set in route -> "Manage route resource".

Only pre-defined resource providers could be checked version and decided whether to update or not. Custom provider cann't do it.

## Manage route resource

* You only can add **single** srs rule set.

* After setting URL, program will try to cut the rule set name in it.

* It's name must ends with `.srs`.

* After adding it and downloading, you can use with it's name in rules' `set:` field.