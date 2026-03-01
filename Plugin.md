Plugins for husi is used to provide binaries, which cannot be included in the main application due to their size.

Usage: Install the plugin for the protocol you need. ( On Android, it is the apk that release independently. On desktop, it is the protocol's binary executable file. )

Expect ShadowQUIC and Mieru, all protocols are implemented by core. You are not needed to use plugins unless you meet compatible problems.

# Special situation

Not update Naiveproxy plugin any more, please use the build of [upstream](https://github.com/klzgrad/naiveproxy/releases).

# Providers (Android Only)

Internal supported providers:

* [husi](https://github.com/xchacha20-poly1305/husi)
* [Exclave](https://github.com/dyhkwong/Exclave)
* [SagerNet](https://github.com/SagerNet/SagerNet)
* [MatsuriDayo](https://github.com/MatsuriDayo/plugins)

Besides, in the developer mode, you can set custom plugin provider's prefix in setting. Because plugins are using external binaries, please make sure you **TOTALLY trust** the provider.

Due to the universal nature of the plugin, you don't have to install the same plugin from different providers.

When initiating a plugin, husi will try to use the one published by husi first. If not, it will pick a random one.

# FAQ

## Plugin installed, but it shows "Plugin not found" (Android Only)

You may encounter this situation after husi running in background for a while.

Some rogue software provides a poor user experience and countless malicious features, including background auto-start, mutual wake-up, and **push advertisements**. As a result, some manufacturers, while restricting these applications, also limit normal functions.

The standard Android OS does not have permissions named "Autostart" or similar, as this is just a normal cross-application call through one of the four major components of Android, and the plugin does not run continuously in the background.

These ways may solve your problem:

1. Give husi / the plugin "Autostart" promission. Raise the priority of "Power saving" for husi / plugin.
2. Give husi the promission of reading the App list. If you want to start service from tile / shortcut, please select "Always allow" instead of "Only when using".

## Failed with "... exits too fast"

This is a generic message without any information, basically due to problems in your profile.