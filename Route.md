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