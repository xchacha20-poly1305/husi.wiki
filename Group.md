# UI Usage

1. Create the group manually using the Add button on the Toolbar (top right corner).

2. Long press to sort groups.

3. Swipe left to delete the group (Or click the delete button in the edit page).

4. Click the "Update" button to update your subscription.

5. Use the three-dot button menu to:

    * Share subscriptions as links / QR codes.
    * Export all configurations to clipboard or file.
    * Clear profiles.

# Group Type

Basic: profiles can be dragged and sorted.

Subscription: can only update profiles from subscription.

# Subscription

* The subscription URL can include basic authentication information. For example, `https://user:pass@example.com`.
* You can set age identity to decrypt [age armor](https://github.com/C2SP/C2SP/blob/main/age.md#ascii-armor) format encrypted text. [age](https://age-encryption.org/) is a simple and modern encrypton format.

## Subscription Type

### Raw

Notmal format. First try decoding base64. Then parse text like sing-box json configuration or any text containing proxy links.

> [!NOTE]
> **Not support parsing Clash/Mihomo configurations.**

* If the returned HTTP head includes `Subscription-Userinfo`, the traffic usage and expiration information can be parsed. [Standard](https://github.com/crossutility/Quantumult/blob/master/extra-subscription-feature.md)

### OOCv1

Rarely used.

<https://github.com/Shadowsocks-NET/OpenOnlineConfig>

Features:

* Traffic usage.
* Force TLS 1.3 with pinned certificate support.

### SIP008

<https://shadowsocks.org/doc/sip008.html>

A rarely used shadowsocks subscription format.

## Force Resolve

Force resolve server address to IP address. If can, it will also sets HTTP host and SNI.

## Filter (Regex)

Exclude filter: matched nodes will be deleted. Match by node name. Leave it blank to disable filtering.

Example · Filter out useless notification messages:

```regex
(?i)remain|(?i)expir|(?i)website|(?i)announc
```

## Deduplication

Remove duplicate profiles.

## Update Only When Connected

The timer will check if the device is connected to any proxy, otherwise the update will be skipped.

When you update manually, a confirmation dialog will also be displayed.

## User Agent

The User-Agent HTTP request header is a characteristic string that lets servers and network peers identify the application, operating system, vendor, and/or version of the requesting user agent.

Learn more: [User-Agent | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent)

If you don't set it, it will use default value: `husi/${husi_version} (${husi_version_code}; sing-box ${sing-box_version})`

If you set it, it will replace these escapes to the corresponding value:

* `$version`：Husi version name.
* `$version_code`：Husi version code.
* `$box_version`：sing-box version name.

The proxy providers usually provide differentiated treatment and make relevant rules to reduce the pressure of CC attack based on user-agent. However, because of lots of reasons (such as outdated technique,  the proxy providers don't want user to use particular client or the rules are using allowlist instead of blacklist), using some particular user-agents may fail to receive some or all of the server configuration. You might try a different user-agent to get a complete server list. Here are some popular software user-agents:

- Exclave: `Exclave/${VERSION_NAME}`
- v2rayNG: `v2rayNG/${VERSION_NAME}`
- Mihomo (Clash.Meta) For Android: `ClashMetaForAndroid/${VERSION_NAME}`
- sing-box for Android: `SFA/${VERSION_NAME} (${VERSION_CODE}; sing-box ${VERSION_NAME})`
- curl: `curl/${VERSION_NAME}`
- [Popular browsers](https://www.whatismybrowser.com/guides/the-latest-user-agent/)

> [!IMPORTANT]
> When using the user-agment mentioned above, DO NOT USE the escapes that provided by husi! Please write them yourself! We use upcase to be different from the lowercase escapes!

## Auto Update

Literally. Due to Android API limitations, the minimum update interval is 15 minutes.
