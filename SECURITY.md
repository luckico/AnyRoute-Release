# Security Policy

## Reporting a Vulnerability

If you discover a security issue in AnyRoute, please do not open a public GitHub issue.

Email **support@anyroute.dev** with:

- A description of the issue and potential impact
- Steps to reproduce or a proof of concept
- AnyRoute version, platform (iOS / macOS / Android), and OS version

We aim to acknowledge reports within 72 hours and will keep you updated as a fix is prepared and released.

## Verifying Downloads

Always verify APK downloads against `SHA256SUMS.txt` attached to the corresponding GitHub Release:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

Do not install AnyRoute builds distributed outside the official App Store, Google Play, or [luckico/AnyRoute-Release](https://github.com/luckico/AnyRoute-Release/releases).
