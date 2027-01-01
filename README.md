<div align="center">

# Kid Control

**Block apps and cap screen time per device from one Chinese parent panel. No app to install on the child's device.**

Runs on a Linux box on your home LAN. AdGuard Home blocks domains, netguard counts minutes, the panel is pure Python standard library.

[![License: MIT](https://img.shields.io/badge/license-MIT-144a8a)](LICENSE) ![Python](https://img.shields.io/badge/Python-stdlib_only-3776AB) ![AdGuard Home](https://img.shields.io/badge/AdGuard_Home-required-68BC71)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

Running at home since December 2026, currently v2.12.8. Deployment test record: [docs/VERIFICATION.md](docs/VERIFICATION.md).
More from Ecoik: [ecoik.com](https://ecoik.com) · [payout calculators & teardowns](https://ecoik.com/archive)

![Parent panel: per-device remaining minutes, grant and cut buttons](docs/screenshot.png)

## How it works

Three layers, all on your LAN, no cloud service involved:

```mermaid
flowchart LR
  A[Child device, DNS points to AdGuard] --> B[AdGuard Home: domain blocking]
  C[netguard: per-device minute counting] --> B
  D[Parent panel :8898] --> B
  D --> C
```

1. AdGuard Home is the child's DNS. Its blocked-services list plus custom rules (`||domain^$client=IP`, for apps AdGuard has no service entry for, like 快手 or 4399) do the blocking.
2. netguard, a patched [kriskomp/adguard-time-limits](https://github.com/kriskomp/adguard-time-limits), counts minutes per device and cuts access at the daily cap. Time only ticks while the device is actually making DNS queries, so a powered-off device does not burn its allowance.
3. The panel aggregates both: app switches, grant or deduct minutes, cut now, restore with the remaining time kept.

## Features

| Feature | Detail |
|---|---|
| App switches | 52 apps in 4 groups: video/live 12, games 26, app stores 2, AI assistants 12, each group with a master switch |
| Per-device rules | Each device (one name, can bind several IPs) has its own block list, daily cap and weekly schedule |
| Weekly schedule | Per device, per weekday, default 07:00–21:30, whole-day-off and overnight windows supported |
| Grant time | +15 / +30 / +60 buttons, custom 5–480 minutes, −15 deduction, cut now, restore keeping remaining time |
| Custom domains | Block any domain per device from the panel, up to 50, no code edit or restart |
| Device discovery | Recent LAN IPs from AdGuard query log plus the neighbor table, pick from a dropdown or type |
| Startup self-check | Panel checks AdGuard's blocked-services list at boot and flags apps your AdGuard version does not know, instead of pretending they are blocked |
| Recent events | Last 12 netguard events as one Chinese line each, collapsed by default |
| Dark mode | Auto / light / dark, remembered in the browser |

## Quick start

All IPs below are examples (`192.168.1.x`); use your own.

1. Install AdGuard Home on the LAN and point the child's device DNS at it (router DHCP hands out the AdGuard IP). Create one persistent client per device in AdGuard.
2. Install the timer and patch it:

```bash
git clone https://github.com/kriskomp/adguard-time-limits.git /opt/netguard
cd /opt/netguard
python3 -m venv venv && venv/bin/pip install -r requirements.txt
cp .env.example /etc/netguard/netguard.env   # real AdGuard address and password, never commit
python3 netguard-v23-patch.py                # from this repo's netguard/
cp netguard/netguard.service /etc/systemd/system/netguard.service
systemctl daemon-reload && systemctl enable --now netguard
```

The patch adds `/pause` and `/resume` (cut and restore without losing remaining time) and makes counting activity-based. The example unit uses port 8089 because 8088 was taken on the author's network; change it if you like.

3. Install the panel:

```bash
mkdir -p /opt/kid-control && cp panel/app.py /opt/kid-control/app.py
cp panel/devices.example.json /opt/kid-control/devices.json
cp panel/window.example.json /opt/kid-control/window.json
cp panel/kid-control.service /etc/systemd/system/kid-control.service
systemctl daemon-reload && systemctl enable --now kid-control
```

Open `http://<panel host IP>:8898/`. To update later, `git pull` in your clone, copy `panel/app.py` over, restart the service, and check the startup self-check in `journalctl -u kid-control -n 20`.

## Configuration

Panel settings are environment variables with defaults; no code edit needed to move it:

| Variable | Default | Meaning |
|---|---|---|
| `ADGUARD_URL` | `http://192.168.1.10:80` | AdGuard Home address |
| `NETGUARD_URL` | `http://127.0.0.1:8089` | Timer service address |
| `PANEL_PORT` | `8898` | Panel port |
| `LAN_PREFIX` | empty | LAN prefix for IP discovery; empty means no filtering |
| `KID_KNOWN_INFRA` | empty | JSON like `{"192.168.1.1": "router"}`, labels infrastructure IPs in the discovery list |
| `KID_PROFILE` | empty | Profile name prefix; empty means the device name alone |
| `NETGUARD_ENV_PATH` | `/etc/netguard/netguard.env` | File holding AdGuard credentials, mode 600, server only |

## Limits

- **The panel has no login.** LAN only. Do not forward ports 8898 or 8089 to the internet, and do not reverse-proxy them without authentication.
- DNS blocking is soft control. It cannot stop hard-coded IPs, DoH/DoT, VPNs, mobile data, or connections already established.
- A second DNS from DHCP (for example the ISP's) lets devices bypass AdGuard. Hand out AdGuard as the only DNS.
- Long video playback with no new DNS query for over 5 minutes does not tick the clock; DNS activity is only a proxy for use.
- Devices are matched by IP, not MAC. Give the child's devices fixed IPs on the router.

## FAQ

**Does it cost anything?** No. AdGuard Home, the timer and the panel are all free and self-hosted; you need one always-on Linux box on the LAN.

**Where does data go?** Nowhere. Everything runs on your network; credentials live in `/etc/netguard/netguard.env` on the server and never enter this repo.

**How is this different from parental-control apps?** Nothing is installed on the child's device, so there is nothing to uninstall or kill, and it covers any device that uses your DNS. The trade-off is DNS-level control only, as listed under Limits.

**My AdGuard is an older version. Will switches silently fail?** No. The startup self-check compares the 52-app list against your AdGuard's supported services and marks unsupported ones in the panel.

## Feedback

Open an [issue](https://github.com/ecoik/kid-control/issues) or write to hello@ecoik.com. We reply within 48 hours on weekdays.

## License

[MIT](LICENSE). The timer layer is [kriskomp/adguard-time-limits](https://github.com/kriskomp/adguard-time-limits) (MIT, Copyright (c) 2026 kriskomp) with this repo's patch applied; see `netguard/README.md`. AdGuard Home is a product of AdGuard and is not affiliated with this project.
