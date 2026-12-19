<div align="center">

# 上网管控 kid-control

**一个中文家长面板，按设备开关 App、限上网时长，不用给小孩设备装任何东西。**

跑在家里局域网一台 Linux 上。AdGuard Home 拦域名，netguard 计分钟，面板纯 Python 标准库。

[![License: MIT](https://img.shields.io/badge/license-MIT-144a8a)](LICENSE) ![Python](https://img.shields.io/badge/Python-stdlib_only-3776AB) ![AdGuard Home](https://img.shields.io/badge/AdGuard_Home-required-68BC71)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

2026 年 12 月起在家里真用，当前 v2.12.8。部署实测记录见 [docs/VERIFICATION.md](docs/VERIFICATION.md)。
More from Ecoik: [ecoik.com](https://ecoik.com) · [到手计算器与工具拆解](https://tools.ecoik.com)

![家长面板：按设备剩余分钟、给时间和断网按钮](docs/screenshot.png)

## 怎么跑

三层都在局域网里，不依赖任何云服务：

```mermaid
flowchart LR
  A[小孩设备，DNS 指向 AdGuard] --> B[AdGuard Home 域名屏蔽]
  C[netguard 按设备计分钟] --> B
  D[家长面板 :8898] --> B
  D --> C
```

1. AdGuard Home 当小孩设备的 DNS。屏蔽靠它的 blocked services，加上自定义规则（`||域名^$client=IP`，管快手、4399 这类 AdGuard 没有对应服务的 App）。
2. netguard 是打过补丁的 [kriskomp/adguard-time-limits](https://github.com/kriskomp/adguard-time-limits)，按设备计分钟，到每日上限就断。只有设备真在发 DNS 查询时才扣时间，关机不烧额度。
3. 面板聚合两边：App 开关、给时间扣时间、立即断网、按剩余时间恢复。

## 功能

| 功能 | 说明 |
|---|---|
| App 开关 | 52 个 App 分四组：视频/直播 12、游戏 26、应用市场 2、AI 助手 12，每组有总开关 |
| 按设备管 | 每台设备（一个名字，可绑多个 IP）自己的屏蔽清单、每日上限、周表 |
| 周表 | 按设备按星期几分别设，默认 07:00–21:30，可设全天不开放，支持跨夜 |
| 给时间 | +15 / +30 / +60 快捷按钮，自定义 5–480 分钟，−15 扣时间，立即断网，恢复保留剩余 |
| 自定义域名 | 面板上按设备填任意域名整站拦，最多 50 个，不用改代码不用重启 |
| 设备发现 | 从 AdGuard 查询日志和本机邻居表列最近出现的局域网 IP，下拉选或手输 |
| 启动自检 | 启动时拿 AdGuard 的服务清单对账，当前版本不认识的 App 在面板上标出来，不假装管住了 |
| 最近记录 | netguard 最近 12 条事件压成一行中文，默认折叠 |
| 深浅色 | 自动 / 浅色 / 深色，选择记在浏览器里 |

## 快速上手

下面 IP 都是示例（`192.168.1.x`），按自己家里的改。

1. 局域网里装 AdGuard Home，小孩设备 DNS 指向它（路由器 DHCP 下发 AdGuard 的 IP）。在 AdGuard 里按设备建 persistent client。
2. 装计时服务并打补丁：

```bash
git clone https://github.com/kriskomp/adguard-time-limits.git /opt/netguard
cd /opt/netguard
python3 -m venv venv && venv/bin/pip install -r requirements.txt
cp .env.example /etc/netguard/netguard.env   # 填真实 AdGuard 地址和密码，不要提交
python3 netguard-v23-patch.py                # 本仓库 netguard/ 里的补丁脚本
cp netguard/netguard.service /etc/systemd/system/netguard.service
systemctl daemon-reload && systemctl enable --now netguard
```

补丁加了 `/pause` 和 `/resume` 两个接口，断网恢复都不丢剩余时间，并改成只在有 DNS 活动时扣时间。示例 unit 用 8089 端口，因为作者家里 8088 被占了，按自己情况改。

3. 装家长面板：

```bash
mkdir -p /opt/kid-control && cp panel/app.py /opt/kid-control/app.py
cp panel/devices.example.json /opt/kid-control/devices.json
cp panel/window.example.json /opt/kid-control/window.json
cp panel/kid-control.service /etc/systemd/system/kid-control.service
systemctl daemon-reload && systemctl enable --now kid-control
```

打开 `http://<装面板的机器 IP>:8898/`。以后更新：在克隆目录 `git pull`，把 `panel/app.py` 拷过去，重启服务，看 `journalctl -u kid-control -n 20` 的启动自检。

## 配置

面板全部走环境变量，带默认值，换地址不用改代码：

| 变量 | 默认值 | 说明 |
|---|---|---|
| `ADGUARD_URL` | `http://192.168.1.10:80` | AdGuard Home 地址 |
| `NETGUARD_URL` | `http://127.0.0.1:8089` | 计时服务地址 |
| `PANEL_PORT` | `8898` | 面板端口 |
| `LAN_PREFIX` | 空 | 局域网前缀，IP 发现只认这个前缀；留空不过滤 |
| `KID_KNOWN_INFRA` | 空 | JSON，如 `{"192.168.1.1": "路由器"}`，发现列表里给基础设施 IP 加标注 |
| `KID_PROFILE` | 空 | 档案名前缀；留空就是设备名本身 |
| `NETGUARD_ENV_PATH` | `/etc/netguard/netguard.env` | 存 AdGuard 账号的文件，600 权限，只放服务器 |

## 已知边界

- **面板无登录**。仅限局域网，不要把 8898 / 8089 转发到公网，也不要不加认证就反代出去。
- DNS 层是软管控：拦不住硬编码 IP、DoH/DoT、VPN、流量卡和已经建立的连接。
- 路由器 DHCP 还下发第二个 DNS，设备就可能绕过 AdGuard。想管住，DHCP 只下发 AdGuard 一个。
- 长时间看视频、5 分钟以上没新 DNS 查询时不扣时间，DNS 活动只是使用时长的代理指标。
- 只认 IP 不认 MAC，设备 IP 变了要重新加。建议路由器上给小孩设备绑固定 IP。

## 常见问题

**收费吗？** 不收。AdGuard Home、计时服务、面板都免费自托管，需要局域网里一台常开的 Linux。

**数据存哪？** 不出你家网络。账号只在服务器的 `/etc/netguard/netguard.env`，不进仓库。

**和家长管控 App 比差在哪？** 小孩设备上什么都不装，没东西可卸载可杀，用你家 DNS 的设备都管得到。代价是只有 DNS 层管控，边界见上面。

**AdGuard 版本旧，开关会不会假生效？** 不会。启动自检拿 52 个 App 和你 AdGuard 支持的服务对账，不认识的在面板上标出来。

## 反馈

提 [issue](https://github.com/ecoik/kid-control/issues) 或写 hello@ecoik.com，工作日 48 小时内回复。

## 协议

[MIT](LICENSE)。计时层是 [kriskomp/adguard-time-limits](https://github.com/kriskomp/adguard-time-limits)（MIT，Copyright (c) 2026 kriskomp）加本仓库补丁，见 `netguard/README.md`。AdGuard Home 是 AdGuard 的产品，与本项目无关。
