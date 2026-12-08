<p align="center">
  <img src="https://getnimb.com/assets/icon.png" width="96" height="96" alt="Nimb icon">
</p>

<h1 align="center">Nimb</h1>

<p align="center">
  Free Xray client for iPhone and iPad: VLESS (REALITY), VMess, Trojan, Shadowsocks, SOCKS, Hysteria2 and WireGuard.<br>
  No ads, no in-app purchases, no accounts, no data collection.
</p>

<p align="center">
  <a href="https://apps.apple.com/app/nimb/id6835415042"><b>App Store</b></a> ·
  <a href="https://getnimb.com">getnimb.com</a> ·
  <a href="https://getnimb.com/providers">For VPN services</a> ·
  <a href="https://t.me/nimbapp">Telegram channel</a> ·
  <a href="https://github.com/Dsavushkin/onetap/issues">Questions and bug reports</a>
</p>

<p align="center">
  <img src="https://getnimb.com/assets/s1.webp" width="200" alt="One-tap connection">
  <img src="https://getnimb.com/assets/s2.webp" width="200" alt="Explains what is wrong">
  <img src="https://getnimb.com/assets/s3.webp" width="200" alt="Shows which services open">
  <img src="https://getnimb.com/assets/s4.webp" width="200" alt="Picks the server itself">
</p>

## Features

- **One tap to connect.** Add a server, a subscription link or a QR code, then use the big button, a widget, Control Center or Shortcuts.
- **Automatic server selection.** Nimb picks the fastest server and switches to a backup one if the server stops responding.
- **“Why isn't it working?”** A step-by-step check of the internet, the server, the secure handshake and the tunnel, with a report you can send to your provider's support. Contains no server addresses or links.
- **Local sites direct.** One switch sends local sites (banks, government services) around the VPN and everything else through the server. Custom per-site rules too.
- **Subscriptions.** Automatic updates, traffic and expiry from `subscription-userinfo`, the provider's message (`announce`), Support and Renew buttons, routing profiles.
- **Stable connection mode** for networks that interfere with VPN connections.
- **Widgets, Live Activity and Dynamic Island**, iCloud sync between your iPhone and iPad, speed test, traffic statistics.
- **Languages:** English and Russian. Persian and Simplified Chinese are coming in the next version.

## Supported protocols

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

## For VPN services

Add a one-tap button to your bot or subscription page:

```
nimb://import/<subscription URL>
```

Nimb reads the standard subscription headers (`subscription-userinfo`, `profile-title`, `profile-update-interval`, `announce`, `support-url`, `profile-web-page-url`, `sub-expire-button-link`) and shows Remnawave status notes (expired, disabled, device limit) as readable text instead of fake servers.

Details and examples: **https://getnimb.com/providers**. Nimb is already in the default app lists of several panels; if your panel or bot shows a list of iOS clients, a PR adding Nimb is welcome.

## Privacy

Nimb has no accounts, no analytics and no ads. Servers and settings stay on your device (and in your own iCloud if you turn on sync). Privacy policy: https://dsavushkin.github.io/onetap/privacy.html

## Support

- Bug reports and questions: [Issues](https://github.com/Dsavushkin/onetap/issues)
- News and releases: [t.me/nimbapp](https://t.me/nimbapp)

---

## Nimb по-русски

Бесплатный клиент Xray для iPhone и iPad: VLESS (REALITY), VMess, Trojan, Shadowsocks, SOCKS, Hysteria2 и WireGuard. **Есть в российском App Store**: регион менять не нужно. Без рекламы, покупок, аккаунтов и сбора данных.

- Подключение в одно касание: кнопка, виджет, Пункт управления, «Быстрые команды».
- Сам выбирает самый быстрый сервер и переключается на запасной, если сервер не отвечает.
- Помощник «Почему не работает?» проверяет подключение по шагам и готовит отчёт для поддержки сервиса.
- Российские сайты напрямую одним переключателем: банки и Госуслуги работают без отключения VPN.
- Подписки: автообновление, остаток трафика и срок, сообщение сервиса, кнопки «Продлить» и «Поддержка».

**App Store:** https://apps.apple.com/ru/app/nimb/id6835415042 · **Сайт:** https://getnimb.com · **Для VPN-сервисов:** https://getnimb.com/providers
