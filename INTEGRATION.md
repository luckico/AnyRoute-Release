# Provider & Panel Integration Guide

Integrate AnyRoute into subscription pages, panels (Remnawave, Marzban, PasarGuard, 3x-ui, Sub-Store), and Telegram bots.

All everyday connection features — every protocol, policy groups, and rule sets — are free with no ads, so recommending AnyRoute does not gate your users behind a paywall.

## 1. Deep Links (`anyroute://`)

### Add a subscription

Preferred format:

```text
anyroute://install-config?url=<URL_ENCODED_SUB_URL>&name=<OPTIONAL_NAME>
```

Accepted aliases:

- `anyroute://subscribe?url=<URL_ENCODED_SUB_URL>&name=<OPTIONAL_NAME>`
- `anyroute://add-subscription?url=<URL_ENCODED_SUB_URL>&name=<OPTIONAL_NAME>`

Requirements:

- Only `http://` and `https://` URLs with a non-empty host are accepted.
- AnyRoute always asks the user to confirm before adding a subscription and warns on duplicates.

### Import individual nodes

```text
anyroute://import?text=<URL_ENCODED_LINKS>
```

Aliases for the query key: `link`, `url`. Raw share links after the path (`anyroute://import/<links>`) are also accepted.

### Control links

```text
anyroute://connect
anyroute://disconnect
anyroute://toggle
anyroute://mode?value=rule|global|direct
anyroute://select?server=<NAME_OR_ID>
anyroute://group?name=<GROUP_NAME>&select=<MEMBER_NAME>
```

## 2. Recommended Web Redirect (for Telegram & HTML buttons)

Custom URI schemes do not open store fallbacks directly inside Telegram or most browsers. Point your "Open in AnyRoute" button at the web redirector once live:

```text
https://anyroute.dev/open?url=<URL_ENCODED_SUB_URL>&name=<OPTIONAL_NAME>
```

The redirect page attempts to open `anyroute://install-config?...` on installed devices, falls back to App Store / Google Play / GitHub Releases APK download buttons, and provides a one-click copy button.

## 3. Supported Subscription Response Headers

Case-insensitive HTTP headers:

| Header | Example | Behavior |
| --- | --- | --- |
| `subscription-userinfo` | `upload=0; download=2153701362; total=107374182400; expire=1790951622` | Shows traffic bar and expiry date in the subscription card and Dashboard |
| `profile-title` | `base64:TXkgU2VydmljZQ==` or plain/URL-encoded text | Sets the display name of the subscription |
| `profile-update-interval` | `12` | Sets auto-update interval (hours) |
| `profile-web-page-url` | `https://example.com` | Links to your user dashboard |
| `support-url` | `https://t.me/your_support` | Links to your support channel or bot |
| `announce` | `base64:TWFpbnRlbmFuY2UgdG9uaWdodA==` or plain/URL-encoded text | Shows an announcement banner inside the subscription card |
| `announce-url` | `https://example.com/status` | Optional `http://` / `https://` link opened when tapping the announcement banner |

## 4. Client User-Agent & Auto-Detection

By default, each subscription fetches in **Auto** mode: AnyRoute queries the URL with both of these User-Agents and keeps the response with more nodes (while preserving `subscription-userinfo` from whichever response includes it):

- `v2rayN/7.26.0` (standard URI list / base64 / Xray JSON, including newer REALITY key exchange)
- `mihomo/1.19.40` (Clash YAML, used to import `proxy-groups` and optional `rules:`)

Users can also pin a per-subscription client profile: `v2rayN`, `Clash`, `Shadowrocket/2.2.65`, `sing-box/1.12.0`, or a custom User-Agent.

## 5. Supported Formats

- Base64-encoded URI lists (`vless://`, `vmess://`, `trojan://`, `ss://`, `hy2://`, `hysteria2://`, `wireguard://`, `wg://`, `tuic://`, `anytls://`, `ssh://`, `socks://`, `http://`)
- Xray / 3x-ui JSON configuration arrays
- Clash / Mihomo YAML (`proxies:`, `proxy-groups:`, optional `rules:` + remote `rule-providers:`)
- sing-box JSON, Surge, Loon, Quantumult X (node extraction)

## 6. Brand Assets

Official icons and badges for your panel template live in `assets/` *(SVG/PNG, light & dark variants)*.

If you are adding AnyRoute to an open-source panel or bot, open a GitHub Issue or PR reference so we can list your project as compatible.
