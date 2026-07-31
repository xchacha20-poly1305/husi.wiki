# Configuration

What you see is what you get, with some exceptions:

* Click on the selected group tag to scroll to the first proxy or the selected proxy. Long click the search bar to scroll to the selected proxy though you are in other groups.

* Proxy list can be dragged by holding the progress bar.

* The Chinese apps scanner will only scan system apps if "Show system apps" is checked.

* If the VPN does not remain running after swiping away the recent tasks card, please try enable "Acquire Wakelock" and granting the app "auto-start" permission.

* Ping Status: If unavailable, click to view detailed error reasons.

* Append HTTP Proxy: Simultaneously with VPN creation, [set a recommended HTTP proxy](https://developer.android.com/reference/kotlin/android/net/VpnService.Builder#setHttpProxy(android.net.ProxyInfo)).  Using an HTTP proxy is generally more efficient than handling through Tun.

    You can also set an [HTTP proxy bypass list](https://developer.android.com/reference/kotlin/android/net/ProxyInfo#buildDirectProxy(kotlin.String,%20kotlin.Int,%20kotlin.collections.MutableList)). This might resolve issues with some Chinese apps (e.g., Zhihu, JD.com, iFlytek) becoming unusable after setting an HTTP proxy.  If left empty, a built-in list will be used. If you don't want to set any values, you can just set a single "#".

# Per-app proxy

* Scan Chinese apps only scans system apps when enabling "Show System Application".

* Applications without the "have full network access" permission (`android.permission.internet`) are not shown. e.g. Gemini (`com.google.android.apps.bar`d) does not have Internet permission and it connects to the Internet through the app named "Google" (`com.google.android.googlequicksearchbox`). You should search for "Google" rather than "Gemini".

# Certificate Authority

* You can choose one of them:
  - System trusted
  - Mozilla trusted
  - Both system trusted and user added
  - Chrome trusted

* Trust the CA list provided by Mozilla can allow the old devices to use the latest certificates

* [Due to the suspicions towards CA is increasing in the anti-censorship community](https://github.com/net4people/bbs/issues/526), to prevent MITM attacking from CA , we have removed the CA from China in the Mozilla and Chrome CA list.

* If `/sdcard/Android/data/fr.husi/files/ca.pem` exist, husi will try to read certificate from it and load it into trusted roots.

* Just in effect for husi, not for plugins.

# Network Interface

Learn <https://sing-box.sagernet.org/configuration/shared/dial/#network_strategy>

Network Preferred Interface always set for [network_type](https://sing-box.sagernet.org/configuration/shared/dial/#network_type).

It is worth noting that this settings may not work on some devices.(Error: `operation not permitted` )

# Hide launcher icon

* Only available on Android.

* The way to recover: Open dialer keyboard and input `*#*#231230#*#*`.