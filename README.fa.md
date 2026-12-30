<div dir="rtl">

# AnyRoute

ابزار شبکه و کلاینت پراکسی چندپلتفرمی با پشتیبانی از پروتکل‌های متنوع، مسیریابی مبتنی بر قوانین، گروه‌های سیاست، DNS رمزگذاری‌شده و بررسی HTTP/HTTPS روی دستگاه.

> **توجه:** AnyRoute هیچ سروری ارائه نمی‌دهد و سرویس VPN نمی‌فروشد. سرور خود یا اشتراک ارائه‌دهنده خود را وارد کنید. بدون حساب کاربری، بدون تبلیغات و بدون آمارگیری.

[English](README.md) · [Русский](README.ru.md) · [راهنمای ادغام پنل](INTEGRATION.md) · [راهنمای مهاجرت](MIGRATION.md)

## دانلود

| پلتفرم | منبع | توضیحات |
| --- | --- | --- |
| **iOS / iPadOS** | App Store *(لینک به‌زودی)* | خرید یکپارچه با macOS |
| **macOS** | App Store *(لینک به‌زودی)* | Apple Silicon، نمایش سرعت و جابه‌جایی سریع در نوار منو |
| **Android** | Google Play *(لینک به‌زودی)* | نسخه استاندارد فروشگاه |
| **Android (APK مستقیم)** | [GitHub Releases](https://github.com/luckico/AnyRoute-Release/releases) | نسخه رایگان برای دستگاه‌های بدون Google Play (`arm64-v8a`، `armeabi-v7a`، `universal`) |

فایل‌های APK دانلودشده را با `SHA256SUMS.txt` موجود در هر انتشار بررسی کنید.

## پروتکل‌ها و قالب‌های پشتیبانی‌شده

- **پروتکل‌ها:** VLESS (Vision، Reality، XHTTP)، VMess، Trojan، Shadowsocks (از جمله SS2022)، Hysteria2 (salamander، port hopping، brutal)، WireGuard، AmneziaWG (1.0 / 2.0 / 3.1)، TUIC v5، AnyTLS، Tailscale / Headscale، NaiveProxy، SSH tunnel، SOCKS5، HTTP.
- **انتقال و TLS:** Raw/TCP، WebSocket، gRPC، HTTPUpgrade، XHTTP، mKCP، TLS Fragment، Mux، ECH، Xray JSON سفارشی.
- **اشتراک و درون‌ریزی:** 3x-ui (base64 و JSON)، Clash / Mihomo YAML، sing-box JSON، Surge، Loon، Quantumult X، لینک‌های اشتراک‌گذاری، کد QR (دوربین و تصویر)، فایل `.conf` برای WireGuard / AmneziaWG.
- **زنجیره‌سازی:** زنجیره پراکسی (dialer proxy) برای سرورها یا گروه‌های سیاست.

## ویژگی‌های کلیدی

- **نسخه رایگان (بدون تبلیغات):** تمام پروتکل‌ها، پراکسی سیستم و TUN، گروه‌های سیاست (دستی، سریع‌ترین، جایگزین، توزیع بار، تودرتو)، قوانین منطقه‌ای داخلی، به‌روزرسانی زمان‌بندی‌شده قوانین، DNS رمزگذاری‌شده (DoH، DoT، DoQ، DoH3)، اتصالات زنده، گزارش DNS، ویجت‌های iOS، کنترل سنتر و Shortcuts.
- **نسخه Pro اختیاری (خرید یک‌باره، بدون اشتراک):** رمزگشایی HTTPS و مشاهده بدنه درخواست‌ها، قوانین بازنویسی با سینتکس Surge و اسکریپت‌نویسی، خروجی HAR، شرایط مسیریابی پیشرفته (پورت، IP مبدا، منطق ترکیبی، تفکیک برنامه‌ها در اندروید)، نگاشت محلی DNS، زنجیره پراکسی، اتصال درخواستی در iOS، ردیابی تک‌دامنه، بررسی وضعیت سرویس‌ها، پشتیبان‌گیری ابری (iCloud، WebDAV، Dropbox، OneDrive، Google Drive).

## حریم خصوصی

ترافیک فقط به سرورهایی که تنظیم کرده‌اید یا مستقیماً به مقصد ارسال می‌شود. رمزگشایی HTTPS به‌صورت پیش‌فرض خاموش است، نیاز به نصب و اعتماد به گواهی ساخته‌شده روی دستگاه شما دارد و درخواست‌های ضبط‌شده فقط تا زمان قطع اتصال در حافظه نگه داشته می‌شوند.

سیاست کامل: [PRIVACY.md](PRIVACY.md) یا https://anyroute.dev/privacy.

## گزارش مشکل و ارتباط

- **گزارش باگ و سازگاری:** [GitHub Issues](https://github.com/luckico/AnyRoute-Release/issues)
- **ایمیل:** support@anyroute.dev
- **گزارش امنیتی:** به [SECURITY.md](SECURITY.md) مراجعه کنید.

## سیاست منبع

AnyRoute یک برنامه متن‌بسته است که بر پایه مؤلفه‌های شبکه متن‌باز از جمله Xray-core ساخته شده است. این مخزن برای انتشارهای رسمی، هش‌های بررسی، مستندات و پیگیری مسائل استفاده می‌شود. جزئیات مجوزها: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

</div>
