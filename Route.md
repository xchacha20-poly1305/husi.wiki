# Overview

* One line corresponds to one rule.

* Uses V2Ray style grammar.

## Domain

* When starts with `full:`, correspond to sing-box rule [domain](https://sing-box.sagernet.org/configuration/route/rule/#domain).

* When starts with `domain:`, correspond to sing-box rule [domain_suffix](https://sing-box.sagernet.org/configuration/route/rule/#domain_suffix).

* When starts with `regexp:`, correspnd to sing-box rule [domain_regexp](https://sing-box.sagernet.org/configuration/route/rule/#domain_regex).

* Others correspend to sing-box rule [domain_keyword](https://sing-box.sagernet.org/configuration/route/rule/#domain_keyword).

## IP

When enabling DNS leak mode or precise mode, if rule starts with `dns:`, this rule will **JUST** apply for DNS rule.

If value is `private`, [`ip_is_private`](https://sing-box.sagernet.org/configuration/route/rule/#ip_is_private) will be enabled.

Besides, all correspend to sing-box rule [`ip_cidr`](https://sing-box.sagernet.org/configuration/route/rule/#ip_cidr).

## Source IP

When value is `private`, enable [`source_ip_is_private`](https://sing-box.sagernet.org/configuration/route/rule/#source_ip_is_private)

Other case plus rule to [`source_ip_cidr`](https://sing-box.sagernet.org/configuration/route/rule/#source_ip_is_private)

## Rule Set

When enabling DNS leak mode or precise mode, if rule starts with `dns:`, this rule will **JUST** apply for DNS rule. Or just the rule starts with `geosite-` will apply the DNS settings.