---
title: NGUU 技术支持 / Support
---

<a id="zh"></a>
**中文** · [English](#en)

# NGUU 技术支持

## 先看这些

- [使用指南](user-guide.md)：从安装到第一次连接，各个窗口的说明，以及"连不上怎么办"一节。
- [Viewer 使用指南](viewer-guide.md)：在 Mac 或 iPhone 上要填哪些信息，分别从哪里找到。
- [下载和系统要求](index.md#下载)。

## 常见问题

- **NGUU 需要什么？** 需要在被控的 Mac（macOS 14 及以上）或 Windows 电脑（64 位 Windows 10 / 11）上装 **NGUU Host**，[免费下载](index.md#下载)。iPhone 或 iPad 上的 NGUU 只能连接装了 NGUU Host 的电脑。
- **要注册账号吗？要付费吗？** 都不用。
- **在外面连不上家里的电脑？** 家里的路由器要把一个 UDP 端口转发到这台电脑，而且要有公网 IP，不能是运营商的共享 NAT。Host 窗口的设置指引会一步一步检查；详见使用指南的"路由器端口转发"和"连不上怎么办"两节。路由器转发不了的话，可以用 NGUU Jump 跳板机：装在一台 Viewer 能连到、它自己又能连到这台电脑的 Linux 机器上，例如一台有公网 IP、并经 Tailscale 之类能连回家里的服务器（家里的电脑不用主动连它）。详见使用指南的"跳板机"一节。
- **换了手机？** 在 Host 窗口点 **Add Viewer…** 重新生成一个 profile，在新手机的 NGUU 里粘贴即可。旧设备的 profile 可以用 **Remove Viewer…** 删除。
- **忘了 PIN？** 在锁屏上点 **Forgot PIN?**（Mac Viewer 里是 **Forgot PIN…**），清除这台设备上保存的 Host，然后重新粘贴 profile。原来的 profile 找不到了，就在 Host 窗口点 **Add Viewer…** 生成一个新的。

## 联系

在 [GitHub Issues](https://github.com/leesandao/nguu-app/issues) 提问题或建议，写清楚用的是哪个程序、版本号、在什么系统上、做了什么、看到了什么。

**Issue 是公开的**：不要贴 profile（`nguu-vpn:…`）、密钥、访问令牌、密码、你的 IP 地址或诊断文件。

---

<a id="en"></a>
[中文](#zh) · **English**

# NGUU Support

## Start here

- The [user guide](user-guide.md): from installing to the first connection, every window explained, and a section
  on what to do when a viewer can't connect.
- The [viewer guide](viewer-guide.md): what to enter on the Mac or iPhone, and where to find it.
- [Downloads and requirements](index.md#downloads).

## Common questions

- **What does NGUU need?** **NGUU Host** on the Mac (macOS 14 or later) or Windows PC (64-bit Windows 10 or 11) to
  control, a [free download](index.md#downloads). NGUU for iPhone and iPad connects only to computers running NGUU
  Host.
- **Is there an account? Does it cost anything?** No, and no.
- **Can't connect from outside your home?** The home router must forward a UDP port to the computer and have a
  public IP (not your provider's shared NAT). The host window's setup guide checks each step; see the user guide's
  sections on port forwarding and on a viewer that can't connect. If the router can't forward, use NGUU Jump: run it
  on a Linux machine your viewers can reach and that can itself reach the computer, such as a server with a public
  IP that reaches your home over Tailscale or the like (the computer never connects to it). See the user guide's
  jumphost section.
- **New phone?** In the host window, click **Add Viewer…** to make a new profile and paste it into NGUU on the new
  phone. **Remove Viewer…** removes the old device's profile.
- **Forgot the PIN?** On the lock screen, tap **Forgot PIN?** (**Forgot PIN…** in the Mac viewer) to clear the hosts
  saved on this device, then paste the profile again. If you no longer have it, click **Add Viewer…** in the host
  window to make a new one.

## Contact

Ask a question or make a suggestion in [GitHub Issues](https://github.com/leesandao/nguu-app/issues): say which
program and version, on which system, what you did and what you saw.

**Issues are public:** don't post a profile (`nguu-vpn:…`), keys, access tokens, passwords, your IP address or a
diagnostics file.
