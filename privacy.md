---
title: NGUU 隐私政策 / Privacy Policy
---

<a id="zh"></a>
**中文** · [English](#en)

# NGUU 隐私政策

生效日期：2026 年 12 月 19 日

NGUU 包括 iPhone 和 iPad 上的 NGUU、Mac 上的 NGUU Viewer 和 NGUU Host、Windows 上的 NGUU Host，以及跳板机程序 NGUU Jump。它们由一位个人开发者制作，下文称"开发者"。

## 简单地说

- NGUU **不收集、不保存、不出售也不分享**你的任何个人数据。
- 没有账号，没有广告，没有统计或追踪代码。
- 开发者**不运营任何会接收你数据的服务器**。你的画面、输入和剪贴板只在你自己的设备之间传输。

## 连接中传输的内容

屏幕画面、触控、键盘和鼠标输入、剪贴板、文件、终端，以及解锁远程 Mac 用的密码，都只在你的控制设备和你的电脑之间传输，走 NGUU 内置的 WireGuard 隧道，全程加密。如果你搭了自己的跳板机（NGUU Jump），数据会经过你的跳板机，跳板机只转发加密的数据包。

例外是 iPhone 和 iPad 的**网页版**：在 Safari 里打开 Host 提供的网页时，网页不经过隧道，用的是普通 HTTP 加访问令牌，所以只应在自己的网络里或经自己的 VPN 使用。

## 保存在你设备上的数据

- **连接信息**：profile（含 WireGuard 私钥和访问令牌）、保存的电脑、远程电脑的密码（只有你选了记住时才保存），都加密保存在你的设备上。打开它们的密钥在设备的钥匙串里，不同步到 iCloud，也不会从备份恢复到别的设备上。
- **面容 ID 和触控 ID** 由 Apple 的系统处理，NGUU 拿不到你的生物特征数据。
- **日志**：Host 和 Viewer 会在本机写日志，例如连接的地址、网络的变化和流量统计，从不记录剪贴板内容和密码。日志不会被发送给任何人。只有你在 Mac Viewer 里点 **Save Diagnostics**，并且自己把生成的文件发给别人时，别人才会看到。

在 iPhone 和 iPad 上，删除 App 会删除它保存的数据。钥匙串里的那把密钥可能还会被 iOS 留在设备上，但单独留下的密钥打不开任何东西。在 Mac 和 Windows 上，删除程序不会自动删掉设置和保存的数据，彻底删除的步骤见[使用指南](user-guide.md)的"更新与卸载"一节。

## NGUU 会访问的第三方服务

下面这些网络请求是程序运行需要的，不带你的个人数据，但对方能看到你的 IP 地址，适用对方自己的隐私政策：

- **GitHub**（api.github.com 和 GitHub 的下载地址）：Mac Viewer、Mac Host 和 Windows Host 检查更新和下载新版本时访问。自动检查默认打开，每 12 小时一次；可以关掉（Mac Viewer：App 菜单 › **Check for Updates Automatically**；Mac Host 和 Windows Host：窗口 **Updates** 一栏的 **Check automatically**），关掉后只在你点检查更新时访问。NGUU Jump 只在你运行 `--check-update` 或 `--update` 时访问。请求里带着程序的名字和版本号。iPhone 和 iPad 上的 NGUU 不访问 GitHub。
- **STUN 服务器**（Cloudflare 的 stun.cloudflare.com 和 Google 的 stun.l.google.com）：Host 每 10 分钟发一个很小的请求，用来查出你家里的公网 IP，视频通话软件也是这样做的。
- **公共 DNS**（阿里 DNS 223.5.5.5、DNSPod 119.29.29.29、Cloudflare 1.1.1.1、Google 8.8.8.8）：iPhone 和 iPad 上的 NGUU 连接时，如果设备上的另一个 VPN App 把你填的电脑或跳板机的域名解析成假地址，或者系统查不出能用的地址（域名不存在的情况除外），NGUU 会向它们查询这个域名。只查这一个域名，不查别的。
- **连通性检查**：只有在你点 **Save Diagnostics** 时，Mac Viewer 才会 ping 你的路由器和 1.1.1.1（Cloudflare），向系统的 DNS 查询 apple.com，并打开 https://www.apple.com。
- **Apple**：App Store 的下载和更新由 Apple 负责，适用 Apple 的隐私政策。

## 儿童

NGUU 不面向儿童，也不收集任何人的数据，包括儿童。

## 政策的变更

这份政策有变化时，会更新本页和上面的生效日期。

## 联系

关于隐私的问题，请在 [GitHub Issues](https://github.com/leesandao/nguu-app/issues) 提出。不要在 Issue 里贴 profile、密钥、IP 地址或诊断文件。

---

<a id="en"></a>
[中文](#zh) · **English**

# NGUU Privacy Policy

Effective: 19 December 2026

NGUU is NGUU for iPhone and iPad, NGUU Viewer and NGUU Host for Mac, NGUU Host for Windows, and the jumphost program
NGUU Jump. They're made by an individual developer ("the developer").

## In short

- NGUU **doesn't collect, keep, sell or share** any personal data about you.
- There's no account, no advertising, and no analytics or tracking code.
- The developer **runs no server that receives your data**. Your screen, input and clipboard travel only between
  your own devices.

## What travels during a connection

The screen picture, touch, keyboard and mouse input, the clipboard, files, terminals and the password for unlocking
a remote Mac travel only between your controlling device and your computer, inside NGUU's built-in WireGuard tunnel,
encrypted all the way. If you run your own jumphost (NGUU Jump), the data passes through it, and it only forwards
the encrypted packets.

The exception is the **web page** for iPhone and iPad: opened in Safari from the host, the page doesn't use the
tunnel (plain HTTP with an access token), so use it only on your own network or through your own VPN.

## What stays on your devices

- **Connection details**: profiles (with a WireGuard private key and an access token), saved computers, and remote
  computers' passwords (only if you choose to remember them) are kept encrypted on your device. The key that opens
  them is in the device's Keychain, isn't synced to iCloud and isn't restored onto another device from a backup.
- **Face ID and Touch ID** are handled by Apple's system: NGUU never gets your biometric data.
- **Logs**: the host and the viewer write logs on the device itself, such as connection addresses, network changes
  and traffic statistics, never clipboard contents or passwords. Logs aren't sent anywhere. Someone else sees them
  only if you click **Save Diagnostics** in the Mac viewer and send them the file yourself.

On iPhone and iPad, deleting the app deletes what it saved. iOS may keep the key in the Keychain on the device, but
that key alone opens nothing. On a Mac or a Windows PC, removing the programs doesn't remove their settings and saved
data by itself: see "Update and uninstall" in the [user guide](user-guide.md) for removing everything.

## Third-party services NGUU contacts

These requests are needed for the programs to work. They carry no personal data, but the other side sees your IP
address, and its own privacy policy applies:

- **GitHub** (api.github.com and GitHub's download addresses): the Mac viewer, the Mac host and the Windows host, to
  check for and download updates. Automatic checks are on by default, every 12 hours; you can turn them off (Mac
  viewer: app menu › **Check for Updates Automatically**; Mac host and Windows host: **Check automatically** under
  **Updates** in the window), and then they contact GitHub only when you check for updates. NGUU Jump only when you run
  `--check-update` or `--update`. The request carries the program's name and version. NGUU for iPhone and iPad
  doesn't contact GitHub.
- **STUN servers** (Cloudflare's stun.cloudflare.com and Google's stun.l.google.com): the host sends a tiny request
  every 10 minutes to learn your home's public IP, as video-call apps do.
- **Public DNS** (AliDNS 223.5.5.5, DNSPod 119.29.29.29, Cloudflare 1.1.1.1, Google 8.8.8.8): when NGUU for iPhone
  and iPad connects and another VPN app on your device answers the computer's or jumphost's name you entered with a
  fake address, or the system finds no usable address for it (other than "no such name"), NGUU asks them for that
  name. It asks for nothing else.
- **Connectivity checks**: only when you click **Save Diagnostics** does the Mac viewer ping your router and 1.1.1.1
  (Cloudflare), look up apple.com through the system's DNS and open https://www.apple.com.
- **Apple**: App Store downloads and updates are handled by Apple under Apple's privacy policy.

## Children

NGUU isn't directed at children and collects no data from anyone, children included.

## Changes

When this policy changes, this page and the effective date above are updated.

## Contact

Privacy questions: [GitHub Issues](https://github.com/leesandao/nguu-app/issues). Don't post profiles, keys, IP
addresses or diagnostics files in an issue.
