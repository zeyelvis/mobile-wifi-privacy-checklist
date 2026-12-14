# Mobile Public Wi-Fi & Browser Privacy Checklist

A practical, vendor-neutral checklist for verifying how iPhone, iPad, and Android browsers expose network metadata on public Wi-Fi — and how to test whether a mobile VPN tunnel is actually protecting your traffic.

## Quick Verification Tool

Run a zero-tracker, browser-local check before and after enabling your VPN:

- **English**: [Free IP, TLS 1.3 & WebRTC Privacy Check](https://9fvpn.com/ip-check/?utm_source=github&utm_medium=readme&utm_campaign=mobile-privacy-checklist)
- **简体中文**: [免费 IP 与 WebRTC 隐私自检](https://9fvpn.com/zh-hans/ip-check/?utm_source=github&utm_medium=readme&utm_campaign=mobile-privacy-checklist)
- **繁體中文**: [免費 IP 與 WebRTC 隱私檢測](https://9fvpn.com/zh-hant/ip-check/?utm_source=github&utm_medium=readme&utm_campaign=mobile-privacy-checklist)
- **ภาษาไทย**: [เช็ค IP และ WebRTC ฟรี](https://9fvpn.com/th/ip-check/?utm_source=github&utm_medium=readme&utm_campaign=mobile-privacy-checklist)

Everything runs via same-origin `/cdn-cgi/trace` plus local browser APIs (`RTCPeerConnection` ICE discovery & `Intl.DateTimeFormat`) — no ad SDKs, no third-party analytics, and no stored logs.

---

## 1. Public Wi-Fi Baseline Checklist (iOS & Android)

- [ ] **Complete captive portals first**: On airport, hotel, or café Wi-Fi, sign in to the login splash screen *before* enabling any VPN tunnel.
- [ ] **Verify TLS 1.3 & modern key exchange**: Confirm websites negotiate `TLSv1.3` with `X25519` (or post-quantum hybrid).
- [ ] **Check WebRTC candidate handling**: Confirm Safari/Chrome masks local LAN addresses with `.local` mDNS hostnames and does not expose an unexpected secondary public IP.
- [ ] **Understand browser-layer signals**: A VPN changes your network IP and encrypts traffic in transit, while system timezone, cookies, and signed-in accounts remain controlled by the browser.
- [ ] **Avoid mobile "proxy browser" APKs and modded apps**: Mobile Chrome does not support desktop extensions; use an OS-level VPN (`NEPacketTunnelProvider` on iOS/iPadOS, `VpnService` on Android) from official sources only, and verify APK SHA-256 checksums when installing outside Google Play.

## 2. Mobile Networking Deep-Dives

- [Why Mobile Chrome Doesn't Support Extensions & How System Tunnels Work](https://9fvpn.com/guides/vpn-for-chrome-on-phone/?utm_source=github&utm_medium=readme&utm_campaign=mobile-privacy-checklist)
- [How a VPN Changes Your Visible IP Location (and What It Doesn't Change)](https://9fvpn.com/learn/vpn-change-location/?utm_source=github&utm_medium=readme&utm_campaign=mobile-privacy-checklist)
- [Troubleshooting Mobile VPN Drops Between Wi-Fi and 5G](https://9fvpn.com/guides/vpn-not-connecting/?utm_source=github&utm_medium=readme&utm_campaign=mobile-privacy-checklist)

## 3. Maintained By

Maintained by the engineering team behind [9F VPN](https://9fvpn.com/?utm_source=github&utm_medium=readme&utm_campaign=mobile-privacy-checklist) (mobile-only VPN for iPhone, native iPad, and Android built on `sing-box`).

License: CC0-1.0 (free to share, adapt, and reference).
