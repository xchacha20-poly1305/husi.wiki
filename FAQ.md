# As a user, what can I do for Husi?

Although Husi has a strong aversion to end-users, you should know that "end-users" here refers to those who cannot report issues correctly and only demand features, having made no contribution but performs like a highly paid product manager who holds great power bossing the developer.

## Reporting Issues

Reporting issues is one of the best ways to support Husi. If you wish to report an issue, please follow these guidelines.

> [!IMPORTANT]
> 1. If you do not fill out the issue template, the developer may completely ignore your feedback and close your issue directly.
> 2. If you repeatedly fail to follow the issue template or use the issue section to harass the developer, you may be banned for an indefinite period.
> 3. Feedbacks without evidence equals to defamation.

1.  Read [How To Ask Questions The Smart Way](https://www.catb.org/~esr/faqs/smart-questions.html).
2.  Search previous issues and this FAQ to see if your problem has already been addressed.
3. Ensure that you are using the latest version. Husi respect, understand and not oppose using old versions. However, we never handle any problem that occurs in old versions.
4.  Create an issue. Please fill out the issue template carefully and confirm the points noted within it.
5.  Never let the LLM fabricate facts, pretend to have detailed issue content, or deceive the developers.
6. If you are abusing something ( like using Cloudflare CDN to proxy, edge tunnel ), your issue will be closed violently.

# Can not run on desktop

Please install Java runtime >= 21.

**Windows**:

<https://www.oracle.com/java/technologies/downloads/#jdk21-windows>

Or use winget:

```shell
winget install -e --id Azul.Zulu.21.JRE
```

**macOS**:

Use Homebrew to install JDK：

```shell
brew install --cask temurin@21
```

**Linux**:

Use your favorite package manager to install Java Runtime。

By the way, we will never bundle JRE into the install package to prevent users from reading documentation, which is a extremely lazy behavior and an appeasement.

# On Windows, Chinese characters in the tray appear as squares

Open `%AppData%\husi` (`C:\Users\<username>\AppData\Roaming\husi`)

Edit the `desktop-java-opts.conf` file and add the following line at the end:
```
-Dfile.encoding=GBK
```

# Why is feature X missing?

Every program includes novel features and omits someone's favorite feature. Your favorite feature might be missing because it doesn't fit, because it affects design clarity, because it's a bad idea, or even because the developer lacks the ability or doesn't have the need for it.

If Husi's lack of feature X bothers you, please forgive us and investigate the features that Husi does have. You might find they make up for the absence of X in interesting ways.

## Why is there no support for parsing Clash / mihomo configurations?

Previously, due to chaotic, missing, or insufficient sharing standards for proxy protocols, and laziness from some subscription providers' (so-called "airports") panels, configurations imported via share links often had missing information or escaping errors. The missing "Allow Insecure" parameter, in particular, made it impossible to connect to many configurations with self-signed certificates. At the same time, provider-specific Clash configurations recorded many parameters in detail, resulting in a better end-user experience. However, as sharing link standards have improved, protocol creators have become more willing to specify sharing standards, new provider panel forks have emerged, and providers have consciously improved the share link experience, importing from share links is no longer a difficult task.

Furthermore, Husi uses importing sing-box configurations instead of Clash configurations because we use sing-box internally. Also, the configuration fields in sing-box have consistent meanings, which helps avoid other compatibility issues.

## Why not parse more information from subscription's HTTP headers?

Beside `Subscription-Userinfo`, the airport subscription also includes but not limited to these headers:

- `Content-Disposition`
- `Profile-Update-Interval`
- `Profile-Web-Page-URL`

The purpose of these headers are clearly cross the line, more like "Controlling airport teaching user to do" and "expand advertisement feelers". As we provides manually options, how to configurate should respect user's free will.

## Why is XHTTP not supported?

It's too complex, and I lack the ability to implement it.

However, you can use other methods like Multiplex + padding, AnyTLS or NaïveProxy to achieve strong anti-censorship capabilities.

## Why is there no service to generate Cloudflare WARP configurations?

1. It relies on a non-free network service.
2. It can only generate WireGuard configurations that are not resistant to blocking. There have been several instances in the past where WARP's availability has significantly decreased. WARP is not an effective means of dealing with the GFW.
3. Do not assume that WireGuard is equal to WARP.

## Why there is no update subscription function in configuration fragment

This is a meaningless design of "One function, multiple entrances". Using automatically updating subscription is convenient, too.

# Why there is no profile in my subscription ? / Missing profile in subscription

Please refer [Group](./Group#user-agent).

If your proxy providing service is using V2Board, Xboard or other fork of V2Board, you also can try changing the parameters of subscription URL. See [V2Board | Node](https://v2board.com/use/advanced.html). The other forks may support other parameters.

# Nightly Build Version Lag

Nightly builds have debugging enabled, which includes many development-related overheads that are irrelevant to daily use.

Reference: [github#354](https://github.com/xchacha20-poly1305/husi/issues/354)

# The icon is ugly, the name is weird/pretentious/unpleasant

See [Culture](./Culture#Icon).

# After running on background for a while, plugin can't use / I have already installed plugins but meet "plugin not found"

See [Plugin](./Plugin#plugin-installed-but-it-shows-plugin-not-found)

# Can't use it / Profile won't connect! / Other software works but Husi doesn't

The stars are not aligned for us. Husi is not suitable for you.

# High Latency in URL Test

Why is your URL test latency low in other software, but several times higher in husi?

1.  **Deceptive Practices.** Many service providers, in an effort to mislead end-users, employ various strategies to make latency figures look better. These include, but are not limited to: hijacking common HTTP test connections; diverting speed test traffic through dedicated lines at relay points; and using specific test URLs provided with Clash configurations. This often results in latency figures that are unrealistically low but visually appealing in such software.

2.  **Self-Deception.** Some software, to cater to end-users, omits parts of the time taken during the HTTP connection establishment process, causing the URL test to display only the latency of a single Round-Trip Time (1 RTT).

Husi uses HTTPS for test connections by default and calculates the full duration. Therefore, the latency appears slightly higher, but it more accurately reflects the actual experienced latency.

<details>
  <summary>A Personal Note</summary>
  If you are fed up with fake latency figures, you can try deploying <a href="https://github.com/xchacha20-poly1305/airport2hell">airport2hell</a>. Please note that the public endpoints it provides are occasionally subject to attacks.
</details>

# Why There Are Frequent Breaking Changes

- Direct reason: Upstream dependencies such as sing-box and Compose often introduce breaking changes, and we have no choice but to adapt.
- Root reason: Continuous transformation is the only way to maintain a lightweight and advanced architecture. If we cling to a decaying codebase, it will inevitably wither away. Breaking changes are the necessary evil of progress.