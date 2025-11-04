# v0.14

## Settings

This version sets some options that you never change to zero value. Please reset the option if you meet this situation. [#618](https://github.com/xchacha20-poly1305/husi/issues/618)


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