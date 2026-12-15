<p align="center">
  <img src="https://getnimb.com/assets/icon.png" width="96" height="96" alt="Nimb icon">
</p>

<h1 align="center">Nimb</h1>

<p align="center">
  Free VPN client for iPhone, iPad, Android and Windows (preview).<br>
  Connect to your own server or use a subscription from your provider. No ads or in-app purchases.
</p>

<p align="center">
  <a href="https://getnimb.com">getnimb.com</a> ·
  <a href="https://getnimb.com/providers">For VPN services</a> ·
  <a href="https://t.me/nimbapp">Telegram channel</a> ·
  <a href="https://github.com/Dsavushkin/onetap/issues">Questions and bug reports</a> ·
  <a href="#nimb-по-русски">По-русски</a>
</p>

## Downloads

| Platform | Download | Setup |
| --- | --- | --- |
| iPhone and iPad · iOS/iPadOS 17+ | [App Store](https://apps.apple.com/app/nimb/id6835415042) | [iOS guide](https://getnimb.com/nimb-ios/en.html) |
| Android 8.0+ | [APK 1.1.2](https://getnimb.com/nimb-android/Nimb-1.1.2.apk) · [GitHub release](https://github.com/Dsavushkin/onetap/releases/tag/android-v1.1.2) | [Android guide and SHA-256](https://getnimb.com/nimb-android/en.html) |
| Windows 10/11 x64 | [EXE 0.1.0 preview](https://getnimb.com/nimb-windows/Nimb-Setup-0.1.0-x64.exe) | [Windows guide and SHA-256](https://getnimb.com/nimb-windows/en.html) |

**Windows is an unsigned preview.** Installation and the system VPN tunnel still need testing on Windows. Use a test PC and a temporary profile. Keep Windows security enabled.

## Nimb on iPhone and iPad

<p align="center">
  <img src="https://getnimb.com/assets/s1.webp" width="200" alt="One-tap connection">
  <img src="https://getnimb.com/assets/s2.webp" width="200" alt="Explains what is wrong">
  <img src="https://getnimb.com/assets/s3.webp" width="200" alt="Shows which services open">
  <img src="https://getnimb.com/assets/s4.webp" width="200" alt="Picks the server itself">
</p>

### Features

- **One tap to connect.** Add a server, a subscription link or a QR code, then use the big button, a widget, Control Center or Shortcuts.
- **Automatic server selection.** Nimb picks the fastest server and switches to a backup one if the server stops responding.
- **“Why isn't it working?”** A step-by-step check of the internet, the server, the secure handshake and the tunnel, with a report you can send to your provider's support. Contains no server addresses or links.
- **Local sites direct.** One switch sends local sites (banks, government services) around the VPN and everything else through the server. Custom per-site rules too.
- **Subscriptions.** Automatic updates, traffic and expiry from `subscription-userinfo`, the provider's message (`announce`), Support and Renew buttons, routing profiles.
- **Stable connection mode** for networks that interfere with VPN connections.
- **Widgets, Live Activity and Dynamic Island**, iCloud sync between your iPhone and iPad, speed test, traffic statistics.
- **Languages:** English and Russian. Persian and Simplified Chinese are coming in the next version.

### Supported protocols

| Protocol | Notes |
|---|---|
| VLESS | REALITY, TLS, WebSocket, gRPC, HTTPUpgrade, XHTTP |
| VMess | |
| Trojan | |
| Shadowsocks | |
| SOCKS | |
| Hysteria2 | |
| WireGuard | |

Links: `vless://`, `vmess://`, `trojan://`, `ss://`, `socks://`, `hy2://` / `hysteria2://`, `wireguard://`, WireGuard configs and `https://` subscription lists (base64 or plain list of links).

### For VPN services

Add a one-tap button to your bot or subscription page:

```
nimb://import/<subscription URL>
```

Nimb reads the standard subscription headers (`subscription-userinfo`, `profile-title`, `profile-update-interval`, `announce`, `support-url`, `profile-web-page-url`, `sub-expire-button-link`) and shows Remnawave status notes (expired, disabled, device limit) as readable text instead of fake servers.

See **https://getnimb.com/providers** for details and examples. Nimb is already in the default app lists of several panels. If your panel or bot shows a list of iOS clients, a PR adding Nimb is welcome.

## Privacy

- [iOS and iPadOS](https://dsavushkin.github.io/onetap/privacy.html) — servers and settings stay on your device and in your own iCloud if you turn on sync.
- [Android](https://getnimb.com/nimb-android/privacy-en.html) — optional connection diagnostics are off by default.

## Support

- Bug reports and questions: [Issues](https://github.com/Dsavushkin/onetap/issues)
- News and releases: [t.me/nimbapp](https://t.me/nimbapp)

Issues are public. Include the platform, app version and error message. Remove personal details, server addresses and keys. Never post profile links, QR codes or full logs.

---

## Nimb по-русски

Nimb — бесплатный VPN-клиент без рекламы и встроенных покупок. Для подключения понадобится свой сервер или ссылка от провайдера.

- [iPhone и iPad](https://getnimb.com/nimb-ios) — iOS и iPadOS 17 и новее. Приложение доступно в российском App Store.
- [Android](https://getnimb.com/nimb-android) — APK 1.1.2 для Android 8.0 и новее. Отправка диагностических данных отключена по умолчанию.
- [Windows](https://getnimb.com/nimb-windows) — тестовая версия 0.1.0 для Windows 10 и 11 x64. Установщик без цифровой подписи. Установку и работу VPN на Windows ещё предстоит проверить. Используйте тестовый ПК и временный профиль, оставьте защиту Windows включённой.

### Возможности на iPhone и iPad

- Подключение в одно касание: кнопка, виджет, Пункт управления, «Быстрые команды».
- Сам выбирает самый быстрый сервер и переключается на запасной, если сервер не отвечает.
- Помощник «Почему не работает?» проверяет подключение по шагам и готовит отчёт для поддержки сервиса.
- Российские сайты напрямую одним переключателем: банки и Госуслуги работают без отключения VPN.
- Подписки: автообновление, остаток трафика и срок, сообщение сервиса, кнопки «Продлить» и «Поддержка».

[Обратиться в поддержку](https://github.com/Dsavushkin/onetap/issues). Обсуждения открыты для всех. Укажите платформу, версию Nimb и текст ошибки без личных данных и адресов серверов. Не публикуйте ключи, QR-коды, ссылки на профили и полные журналы.

**App Store:** https://apps.apple.com/ru/app/nimb/id6835415042 · **Сайт:** https://getnimb.com · **Для VPN-сервисов:** https://getnimb.com/providers
