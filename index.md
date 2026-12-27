---
title: NGUU
---

<a id="zh"></a>
**中文** · [English](#en)

# NGUU：远程控制你自己的电脑

NGUU 让你从 iPhone、iPad 或另一台 Mac 远程查看和控制自己的 Mac 或 Windows 电脑：看屏幕、用触控或键盘鼠标操作、同步剪贴板，远程的 Mac 锁屏了也能输入密码解锁。

- **直接连到你自己的电脑**：经内置的 WireGuard 加密隧道，不经过任何第三方服务器，在 5G 或别处的 Wi-Fi 上也能安全使用。
- **不用注册账号**，没有广告，不收集任何数据（见[隐私政策](privacy.md)）。
- **保存的连接加密存放**，用 PIN、面容 ID 或触控 ID 打开。
- 可以同时保存多台电脑；直连不通时可以经你自己搭的跳板机（NGUU Jump）连接。

当前版本 **1.9.1**（[更新内容](https://github.com/leesandao/nguu-app/releases/tag/v1.9.1)）。

## 下载

| 装在哪里 | 下载 | 系统要求 |
|---|---|---|
| **iPhone / iPad**（控制端） | [App Store 上的 NGUU](https://apps.apple.com/app/id6843910880)（中国大陆以外的地区） | iOS 17 及以上 |
| **被控的 Mac**：NGUU Host | [NGUU-Host-1.9.1.pkg](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Host-1.9.1.pkg) | macOS 14 及以上 |
| **被控的 Windows 电脑**：NGUU Host for Windows | [x64](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Host-1.9.1-Windows-x64.exe) · [ARM64](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Host-1.9.1-Windows-arm64.exe) | 64 位 Windows 10 / 11 |
| **控制用的 Mac**：NGUU Viewer | [NGUU-Viewer-1.9.1.dmg](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Viewer-1.9.1.dmg) | macOS 14 及以上 |
| **跳板机（可选）**：NGUU Jump | [Linux x64](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Jump-1.9.1-Linux-x64.tar.gz) · [Linux ARM64](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Jump-1.9.1-Linux-arm64.tar.gz) | Linux |

Mac 的安装包经过 Apple 公证。Windows 版没有代码签名，Windows 可能提示"已保护你的电脑"，点**更多信息 › 仍要运行**。装好以后，各程序会自己检查更新。1.8.0 起的各个版本都在 [Releases](https://github.com/leesandao/nguu-app/releases)。

## 开始使用

1. 在要被控制的电脑上安装 **NGUU Host**，按窗口里的设置指引给权限、设置网络。从外面连回家，需要家里的路由器能做 UDP 端口转发，而且有公网 IP。
2. 在 Host 窗口点 **Add Viewer…**，给每台控制设备生成一个 profile，私下传过去（例如 AirDrop）。profile 相当于密码。
3. 在 iPhone 或 iPad 上打开 NGUU，点 **Paste** 粘贴 profile，再点 **Connect**。第一次会让你设一个 4 位数的 PIN。

详细步骤见[使用指南](user-guide.md)；控制端要填哪些信息，见 [Viewer 使用指南](viewer-guide.md)。遇到问题见[技术支持](support.md)。

---

<a id="en"></a>
[中文](#zh) · **English**

# NGUU: remote control for your own computers

NGUU lets you see and control your own Mac or Windows PC from an iPhone, an iPad or another Mac: watch the screen,
work it by touch or with a keyboard and mouse, share the clipboard, and type the password when the remote Mac is
locked.

- **Straight to your own computer** through a built-in, encrypted WireGuard tunnel, never through a third-party
  server, so it's safe on 5G or someone else's Wi-Fi.
- **No account**, no ads, and no data collected (see the [privacy policy](privacy.md)).
- **Saved connections are encrypted**, opened with a PIN, Face ID or Touch ID.
- Keep several computers; when the direct way is blocked, connect through a jumphost you run yourself (NGUU Jump).

Current version **1.9.1** ([what's new](https://github.com/leesandao/nguu-app/releases/tag/v1.9.1)).

## Downloads

| Where it goes | Download | Requires |
|---|---|---|
| **iPhone / iPad** (to control from) | [NGUU on the App Store](https://apps.apple.com/app/id6843910880) (everywhere except China mainland) | iOS 17 or later |
| **The Mac to control**: NGUU Host | [NGUU-Host-1.9.1.pkg](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Host-1.9.1.pkg) | macOS 14 or later |
| **The Windows PC to control**: NGUU Host for Windows | [x64](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Host-1.9.1-Windows-x64.exe) · [ARM64](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Host-1.9.1-Windows-arm64.exe) | 64-bit Windows 10 / 11 |
| **The Mac to control from**: NGUU Viewer | [NGUU-Viewer-1.9.1.dmg](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Viewer-1.9.1.dmg) | macOS 14 or later |
| **A jumphost (optional)**: NGUU Jump | [Linux x64](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Jump-1.9.1-Linux-x64.tar.gz) · [Linux ARM64](https://github.com/leesandao/nguu-app/releases/download/v1.9.1/NGUU-Jump-1.9.1-Linux-arm64.tar.gz) | Linux |

The Mac installers are notarized by Apple. The Windows installers aren't code-signed: if Windows says it protected
your PC, click **More info › Run anyway**. Once installed, the programs check for updates themselves. Every version
from 1.8.0 is on [Releases](https://github.com/leesandao/nguu-app/releases).

## Getting started

1. Install **NGUU Host** on the computer you want to control and follow the setup guide in its window (permissions
   and network). To connect from outside your home, the home router must forward a UDP port and have a public IP.
2. In the host window, click **Add Viewer…** to make a profile for each device you control it from, and send it
   privately (for example, AirDrop). Treat a profile like a password.
3. On the iPhone or iPad, open NGUU, tap **Paste** to paste the profile, then **Connect**. The first time, it asks
   you to choose a 4-digit PIN.

Step by step: the [user guide](user-guide.md). What to enter on the controlling device: the
[viewer guide](viewer-guide.md). Something not working: [support](support.md).
