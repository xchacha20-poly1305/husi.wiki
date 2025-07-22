# Overview

Husi provides a hidden entry to developer mode, allowing access to some features not suitable for the general public, also known as "personal stuff". ~~[NSFW (Not Suitable For Worldwide)]~~

The method to enter / exit can be found in the relevant NaïveProxy source code.

# Features

## pprof

In the settings, a pprof listening address can be set for debugging at specific moments. Refer to [Go pprof](https://pkg.go.dev/net/http/pprof). It only listens when in developer mode and a listening address has been set.

Additionally, in developer mode, it also collects block information, which may increase power consumption.

## Anchor

[Anchor](https://github.com/xchacha20-poly1305/anchor) is a LAN shared proxy protocol based on [SagerConnect](https://github.com/SagerNet/SagerConnect). It can be enabled after setting a Wi-Fi SSID filter regular expression in the settings.

Because this protocol uses a fixed port and lacks authentication, it completely trades security for convenience, posing a significant risk of being scanned by malicious devices on public Wi-Fi or LANs, so it is not available to regular users.

## DNS

For TCP DNS, the parameter `reuse=1` can be added to the link to reuse TCP connections. Due to its crude implementation, it may cause memory or goroutine leaks.
