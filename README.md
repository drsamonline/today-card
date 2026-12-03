# Today Card

<!-- visual:start -->
<p align="center">
  <img src="assets/readme/card.svg" alt="today-card — Today Card — one card for the day: your date, one intention, one task and a streak. Offline, no accounts." width="100%">
</p>
<!-- visual:end -->

<!-- shot:start -->

![Screenshot](docs/shot.png)

<!-- shot:end -->

[![live](https://img.shields.io/badge/live-online-22c55e)](https://drsamonline.github.io/today-card/)
[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)](LICENSE)
[![download](https://img.shields.io/github/v/release/drsamonline/today-card

**One card for the day.** Your date, one intention, one task, and a streak — and every card you
have written, listed underneath so you can open it again. Write on Monday, read it on Tuesday.
Offline, no accounts, no telemetry.

Built with **web-kit** and **Forge**.

## What it does

- Shows today's date.
- Lets you write **one intention** and **one task** for the day.
- Keeps a **streak** of consecutive days you filled it in.
- Remembers everything on your device; **Export** writes a CSV of every day.

## Run it

Open `docs/index.html` in a browser. That's the whole app — it works from
`file://`, offline.

## Build the EXE and APK

On every push, GitHub Actions builds a portable Windows EXE and a signed Android
APK (via the shared `app-builder` kit) and attaches them to the `app-latest`
release. See `.github/workflows/build-apps.yml`.

## Structure

```
docs/index.html      the app
docs/web-kit.js      the shared runtime (from drsamonline/web-kit)
```

<!-- support:sweep -->
## Support

| | |
|---|---|
| UPI (India) | `drsohilboi@ybl` — payee Dr Sohil Momin, open amount, or scan [the QR](docs/assets/upi-qr.svg) |
| GitHub Sponsors | [github.com/sponsors/drsamonline](https://github.com/sponsors/drsamonline) |
| Ko-fi | [ko-fi.com/matneo](https://ko-fi.com/matneo) |
| PayPal | [paypal.me/drsohilmomin](https://paypal.me/drsohilmomin?locale.x=en_GB&country.x=IN) |
| My books | [Amazon author store](https://www.amazon.com/stores/author/B08ZT331LY/allbooks?ccs_id=aed72b9f-71d9-41dc-adee-e9368a317acc) |
| More apps | [drsamonline.github.io](https://drsamonline.github.io/) |
| Email | [sohilmomin2000@gmail.com](mailto:sohilmomin2000@gmail.com) |

## Licence

MIT. (c) 2026 Dr Sohil Momin.