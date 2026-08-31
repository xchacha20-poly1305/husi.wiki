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

    _`h3` is the alias of `http3`. They are absolutely same._

  For the schema based on HTTPS (`https`, `http3` and `h3`), if `path` is not set, default to use `/dns-query`. If you want to use root path, please use `/` to hold the place.

## Fake DNS

* Chrome has added [local network access permission](https://developer.chrome.com/blog/local-network-access) since version 142. So under the situation of mix use Fake IP and Real IP leads to local network access permission request when visiting some websites. Here are 3 resolutions:

  1. Apply Fake IP for all domains.
  2. Use the IP ranges that [not considered as local address](https://wicg.github.io/local-network-access/#non-public-ip-address-blocks).
  3. Allow the permission. This is a terrible choice. Opening the gate of local address against the vision of this permission. So this is not recommended.

  Resolution 1 has been add to DNS settings as an option.

  For resolution 2, we has changed default Fake IP range to `198.51.100/24` and `2001:2::/48`. However, this makes new problem: the range of `198.51.100/24` is too narrow to use. Although the range of IPv6 is big enough, but some software requests IPv4 and IPv6 at the same time or requests IPv4 only may make the Fake IPv4 addresses used up. You can choose other address, such as UK Ministry of Defence `25.0.0.0/8` or U.S. Department of Defense's addresses. This is a well-worked workaround but not is unsuitable to become the hardcode default behavior of a software.

  Don't forget to clean your browser cache after changing Fake IP range.

* It's said that Fake DNS is a "intrusive" technique. But for a proxy-set-based situation, switching outbound is a frequent behavior, while the downstream application may not refresh DNS cache in time. This is also an important reason that proxy-groups-based proxy like Clash and Surge apply Fake DNS.

# Rules

## Overview

* One line corresponds to one rule.

* Uses V2Ray style grammar. But what different from it is that we can use `+dns` ( Defaultly applied by domain rules ) or `-dns` ( Defaultly applied by IP rules ) tag.

    If use `+dns` tag, it will also build DNS rule; If use `-dns` tag, it will not build DNS rule.

    The DNS matching stage is decided by the field instead of guessing from the rule-set tag prefix:

    * `+dns` / `-dns` in `domains`: matches at DNS request stage.
    * `+dns` / `-dns` in `ip`: matches at DNS response stage, and is converted automatically to `evaluate + match_response`.

Example：

```
set+dns:geosite-microsoft
domain:cloudflare.com
[2001:4860:4860::8888]
full-dns:api.github.com
```

## Process (Desktop Only)

* When starts with `user`, corresponds to the sing-box rule [user](https://sing-box.sagernet.org/configuration/route/rule/#user).

* When starts with `user_id`, corresponds to the sing-box rule [user_id](https://sing-box.sagernet.org/configuration/route/rule/#user_id).

* When starts with `name`, corresponds to the sing-box rule [process_name](https://sing-box.sagernet.org/configuration/route/rule/#process_name).

* When starts with `regexp`, corresponds to the sing-box rule [process_path_regexp](https://sing-box.sagernet.org/configuration/route/rule/#process_path_regexp).

* Default or when starts with `path`, corresponds to the sing-box rule [process_path](https://sing-box.sagernet.org/configuration/route/rule/#process_path).

## Domain

* When starts with `set:`, correspond to sing-box rule [rule-set](https://sing-box.sagernet.org/configuration/route/rule/#rule_set).

  If written as `set+dns:*`, it means DNS request-stage rule-set matching. A typical example is `set+dns:geosite-cn`.

* When starts with `full:`, correspond to sing-box rule [domain](https://sing-box.sagernet.org/configuration/route/rule/#domain).

* When starts with `domain:`, correspond to sing-box rule [domain_suffix](https://sing-box.sagernet.org/configuration/route/rule/#domain_suffix).

* When starts with `regexp:`, correspnd to sing-box rule [domain_regexp](https://sing-box.sagernet.org/configuration/route/rule/#domain_regex).

* Others correspond to sing-box rule [domain_keyword](https://sing-box.sagernet.org/configuration/route/rule/#domain_keyword).

### Clarify the rumors of rule set.

- `set` uses pre-downloaded rule sets ( You can customize the source ) and single rule set added in asset. Some **end users** said we download them from Internet each time or lazy and ugly way that build from legacy format dynamically.

- Totally different from Clash format, never paste any Clash rules into it.

## IP

If value is `private`, [`ip_is_private`](https://sing-box.sagernet.org/configuration/route/rule/#ip_is_private) will be enabled.

If value is `any` and this is a DNS rule, [`ip_accept_any`](https://sing-box.sagernet.org/zh/configuration/dns/rule/#ip_accept_any) will be enabled.

Besides, all correspond to sing-box rule [`ip_cidr`](https://sing-box.sagernet.org/configuration/route/rule/#ip_cidr).

If written as `set+dns:*`, it means DNS response-stage rule-set matching. A typical example is `set+dns:geoip-cn`.

If your custom rule-set actually matches IPs, put it in the `ip` field instead of relying on tag naming conventions such as `geoip-*`.

## Source IP

When value is `private`, enable [`source_ip_is_private`](https://sing-box.sagernet.org/configuration/route/rule/#source_ip_is_private)

Other case plus rule to [`source_ip_cidr`](https://sing-box.sagernet.org/configuration/route/rule/#source_ip_is_private)

# Resources

You can set basic resource provider and add **single** srs rule set in route -> "Manage route resource". (**Recommended**, most flexible)

Only pre-defined resource providers could be checked version and decided whether to update or not. Custom provider cann't do it.

## Manage route resource

* You only can add **single** srs rule set.

* After setting URL, program will try to cut the rule set name in it.

* It's name must ends with `.srs`.

* After adding it and downloading, you can use with it's name in rules' `set:` field.

### Practical examples

1. Use the original route resources, but want to add Telegram split rules:

Add a rule set, URL: `https://raw.githubusercontent.com/Loyalsoldier/geoip/release/srs/telegram.srs`. The name will be auto-filled as `telegram.srs`, then rename it to `geoip-telegram.srs`. After that you can create an IP rule reference in routing rules: `set-dns:geoip-telegram`.

2. Various IDC websites have weird mutual blocking among peers. Unify them to one working outbound:

Add a rule set, URL: `https://raw.githubusercontent.com/nekolsd/sing-geosite/refs/heads/rule-set/category-end-idc.srs`. The name will be auto-filled as `category-end-idc.srs`, then rename it manually to `geosite-end-idc.srs`. After that you can create a domain rule reference in routing rules: `set+dns:geosite-end-idc`.

