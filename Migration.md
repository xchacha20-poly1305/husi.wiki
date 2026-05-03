# v1.2

## Desktop startup args files

 When the startup args files are not existed, not copy template to hold the place any more. Instead, husi read the template directly. If you don't set any startup args and want to use default, please delete:

- Linux: `$XDG_CONFIG_HOME/husi`
- macOS: `~/Library/Application Support/husi`
- Windows: `%APPDATA%\husi`

## Route / DNS

After adapting to sing-box 1.14, legacy DNS address filtering is now migrated explicitly to the response matching model.

`+dns` / `-dns` no longer depends on rule-set tag names such as `geoip-*` or `geosite-*`. The meaning is now decided by the field you put it in:

* `+dns` / `-dns` in `domains`: matches at DNS request stage.
* `+dns` / `-dns` in `ip`: matches at DNS response stage, and will be converted automatically to the `evaluate + match_response` model required by sing-box 1.14.

This means:

If your DNS IP matching rules were already written in the `ip` field, you usually do not need to change anything. The behavior is now more accurate.
If you previously relied on the `geoip-*` prefix to make a custom rule-set behave like DNS IP matching, you should now put that rule in the `ip` field instead of relying on tag naming.
If you put `set+dns:*` in the `domains` field, it now only means domain request matching. It is no longer treated as DNS response IP matching.

Example:

In old behavior, the following rule could be misinterpreted because of tag-name heuristics:

```text
// domain
set+dns:custom-set
```

If `custom-set` is actually an IP rule-set, write it as:

```text
// IP
set+dns:custom-set
```

Built-in rules keep the same intended meaning:

```text
// domain
set+dns:geosite-cn

// IP
set+dns:geoip-cn
```

Also, when a single rule contains both request-side DNS rule-sets and response-side DNS rule-sets, they are now combined correctly instead of one side overwriting the other.

# v1.0.8

The data directory migration: from `~/.husi` to `~/.config/husi`. You can move the directory to migrate the data.

# v0.11

## Settings / Route

Remove the sniffing option in settings. You now need to add a high-priority `sniff `action in the route (preferably set as the first one). If you are using the default rules, please reset the rules to apply the latest changes.

Remove "Force resolve". You can use route action `resolve` instead of it.

Remove "DNS Routine". Now we build DNS rules based on `+dns` or `-dns`. At the same time, we removed the internal DNS hijack rule, so you'd better add a `hijack-dns` action for DNS protocol or 53 port. See [Route](./Route).

# v0.10

## Protocol

### Hysteria2

1. Supports both sing-box and Hysteria2's port hopping syntax. (`443`, `444-445`, `446:450` are all supported)
2. Changed the port hopping interval format: Uses Go-style Duration syntax.

# v0.9.0

## Rules

1. Remove single `rule-set` settings. Now if you want to use rule-set, please use `domain` and `ip` settings instead.

Old：

```
// rule-set
geosite-cn
geoip-cn
```

New：

```
// domain
set:geosite-cn
```

```
// IP
set:geoip:cn
```

2. Remove automatic DNS modes. If you prefer to special DNS settings, please see [Route](./Route).

## Protocol

Remove support of [Trojan-go](https://github.com/p4gefau1t/trojan-go). **Since then your Trojan-go configuration will be removed.**

Some alternatives of its features:

* smux: sing-box has already adapted it.

* shadowsocks crypto: Few existing use cases.

## Plugin

Not update Naiveproxy plugin any more, please use the build of [upstream](https://github.com/klzgrad/naiveproxy/releases).
