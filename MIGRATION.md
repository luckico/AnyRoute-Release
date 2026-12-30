# Migration Guide

Switch to AnyRoute in under a minute without losing your servers or subscriptions.

## From V2Box

1. Copy your **subscription URL** (or export your share links / QR code) from V2Box.
2. Open AnyRoute → **Proxy** → **+** → **Import from clipboard** (or scan the QR code).
3. Select your server or policy group, go to **Dashboard**, and tap the connect button.

What you gain: no ads, free policy groups (auto-fastest, fallback, load-balance), scheduled rule-set updates, and native macOS support.

## From Happ

1. Copy your subscription URL from your provider panel or Telegram bot.
2. In AnyRoute, paste it via **Proxy** → **+** → **Import from clipboard**.
3. AnyRoute reads `subscription-userinfo`, `profile-title`, `profile-web-page-url`, and `support-url` automatically.
4. For Russia or Iran direct routing, enable the matching built-in region rule under **Routing**.

What you gain: AmneziaWG (1.0 / 2.0 / 3.1), Hysteria2, TUIC v5, AnyTLS, full policy groups, route simulation, trace diagnostics, and optional HTTPS inspection.

## From Hiddify

1. Copy your subscription URL (3x-ui, Clash/Mihomo, sing-box, Surge, Loon, or Quantumult X formats are all supported).
2. Import into AnyRoute via **Proxy** → **+** → **Import from clipboard**.
3. If your subscription includes Clash `proxy-groups`, AnyRoute imports them automatically. You can also enable the subscription's own routing rules from the subscription menu.
4. If your previous client used TLS fragmentation for carrier filtering, turn it on in **Settings**.

What you gain: consistent layout across iOS, iPadOS, macOS, and Android, automatic fallback/auto-fastest groups, and single-domain trace diagnostics.

## Importing WireGuard / AmneziaWG Configs

You can paste the raw `.conf` file text directly via **Proxy** → **+** → **Import from clipboard**, or scan its QR code.
