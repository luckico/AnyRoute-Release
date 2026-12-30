# AnyRoute

Cross-platform network toolkit and proxy client with multi-protocol tunneling, rule-based routing, policy groups, encrypted DNS, and on-device HTTP/HTTPS inspection.

> **Note:** AnyRoute does not include servers or sell a VPN service. Bring your own server or a subscription from your provider. No account, no ads, no analytics.

[Documentation](https://anyroute.dev/docs/) · [Panel Integration](INTEGRATION.md) · [One-Click Import](https://anyroute.dev/open/)

## Download

| Platform | Source | Notes |
| --- | --- | --- |
| **iOS / iPadOS** | App Store *(link TBD)* | Universal with macOS |
| **macOS** | App Store *(link TBD)* | Apple Silicon, menu bar speed & quick switching |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.luckico.anyroute) | Standard store build |
| **Android (Direct APK)** | [GitHub Releases](https://github.com/luckico/AnyRoute-Release/releases/latest) | Free direct APK edition (`arm64-v8a`, `armeabi-v7a`, `x86_64`) |

Verify downloaded APKs against `SHA256SUMS.txt` attached to each release.

## Supported Protocols & Formats

- **Protocols:** VLESS (Vision, Reality, XHTTP), VMess, Trojan, Shadowsocks (including SS2022), Hysteria2 (salamander, port hopping, brutal), WireGuard, AmneziaWG (1.0 / 2.0 / 3.1), TUIC v5, AnyTLS, Tailscale / Headscale, NaiveProxy, SSH tunnel, SOCKS5, HTTP.
- **Transports & TLS:** Raw/TCP, WebSocket, gRPC, HTTPUpgrade, XHTTP, mKCP, TLS Fragment, Mux, ECH, custom Xray JSON.
- **Subscriptions & Imports:** 3x-ui (base64 & JSON), Clash / Mihomo YAML, sing-box JSON, Surge, Loon, Quantumult X, share links, QR codes (camera & image), WireGuard / AmneziaWG `.conf` files.
- **Chaining:** Per-node or policy-group dialer proxy chains.

## Key Features

- **Free core features (no ads):** All protocols, system proxy & TUN, policy groups (manual, auto-fastest, fallback, load-balance, nested), built-in region rules and ad blocking, scheduled rule-set updates, encrypted DNS (DoH, DoT, DoQ, DoH3), live connections, DNS lookup log, iOS Home/Lock Screen widgets, Control Center switch, Shortcuts.
- **Optional Pro (one-time purchase, no subscription):** HTTPS decryption & request body viewer, Surge-syntax rewrite rules & JS scripting, HAR export, advanced routing conditions (port, source IP, combined logic, per-app on Android), local DNS mapping, proxy chaining, iOS Connect on Demand, single-domain trace, streaming/AI unlock check, cloud backup (iCloud, WebDAV, Dropbox, OneDrive, Google Drive).

## Privacy

Traffic goes only to the servers you configure or directly to its destination. HTTPS decryption is disabled by default, requires installing and trusting a certificate generated on your device, and stores captured requests only in memory until you disconnect.

Read the full policy at [PRIVACY.md](PRIVACY.md) or https://anyroute.dev/privacy.

## Community & Issues

- **Bug reports & compatibility:** [GitHub Issues](https://github.com/luckico/AnyRoute-Release/issues)
- **Email:** support@anyroute.dev
- **Security reports:** See [SECURITY.md](SECURITY.md)

## Documentation

- [Documentation](https://anyroute.dev/docs/) (11 languages)
- [Panel & Bot Integration](INTEGRATION.md)
- [Changelog](CHANGELOG.md)
- [Privacy Policy](PRIVACY.md)
- [Third-Party Notices](THIRD_PARTY_NOTICES.md)

## Source Policy

AnyRoute is a closed-source application built on open-source networking components including Xray-core. This repository hosts official releases, checksums, documentation, and issue tracking. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for license details.
