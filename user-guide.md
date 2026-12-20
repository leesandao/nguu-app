---
title: NGUU 使用指南 / User Guide
---

# NGUU 使用指南

**中文** · [English](#nguu-user-guide)

本指南面向使用者：从安装到第一次连接，再到排查连不上的问题。适用于 **0.4.1** 及以后的版本。只想知道 Viewer 端（Mac、iPhone）要输入哪些信息，见 [Viewer 使用指南](viewer-guide.md)。

## 1. 准备

| 需要 | 说明 |
|---|---|
| 被控的 Mac（例如家里的 Mac mini） | macOS 14 及以上，安装 **NGUU Host** |
| 控制用的 Mac（例如办公室的 Mac） | macOS 14 及以上，Apple 芯片或 Intel，安装 **NGUU Viewer** |
| 家里的路由器 | 能设置 **UDP 端口转发**，而且 WAN 口拿到的是**真实公网 IP**（不是运营商 NAT） |
| iPhone / iPad（可选） | NGUU Viewer for iPhone（从 App Store 安装，通过内置 VPN 连接），或用 Safari 打开 Host 提供的网页 |

安装包在 [NGUU 下载页](https://leesandao.github.io/nguu-app/)（文件放在 [Releases](https://github.com/leesandao/nguu-app/releases/latest)）：`NGUU-Host-<版本>.pkg` 和 `NGUU-Viewer-<版本>.dmg`。iPhone 和 iPad 的 App 在 [App Store](https://apps.apple.com/app/id6843910880)。

## 2. 安装 NGUU Host（被控 Mac）

1. 打开 `NGUU-Host-<版本>.pkg`，按提示安装（需要管理员密码）。它会安装 `/Applications/NGUUHost.app`，并在登录时自动启动。1.0.0 起安装包用 Developer ID 签名并经过 Apple 公证，macOS 不再拦截（更早的版本要在"系统设置 › 隐私与安全性"点**仍要打开**）。
2. NGUU Host 的窗口会自动打开。窗口最上面是**设置指引（Setup guide）**，列出 6 个步骤，每一步都标出当前状态：

   | 标记 | 含义 |
   |---|---|
   | ✓ | 已完成 |
   | → | 下一步要做的（加粗显示） |
   | □ | 还没做 |
   | ⚠ | 有问题，需要处理（说明写在这一行） |

   全部设好、而且有 Viewer 连上过之后，步骤会自动收起，只留一行摘要：从互联网连上过时是"Set up: viewers can connect."；只有局域网或 VPN 里的 Viewer 连过时，摘要会提醒还需要路由器端口转发（第 5 步）。随时可以点 **Show Steps** 再展开，或用菜单 **Help › Show Setup Guide**。Host 重启（例如重新登录、更新）后，要等 Viewer 再次连上，步骤才会再次收起。
3. **第 1 步：屏幕权限**。在"系统设置 › 隐私与安全性"里为 NGUU Host 打开**屏幕录制**和**辅助功能**。窗口 Status 区的 **Open Settings** 按钮会直接打开对应页面。打开屏幕录制之后，要点 **Restart NGUU Host**。

> 1.0.0 起 Host 用 Developer ID 签名，以后的更新会保留这两项授权。从 0.10.0 或更早的版本更新到 1.0.0 时要再授权一次（旧版本是临时签名的）。

4. **让主机一直可以连接**。主机睡眠或退出登录时，Viewer 会显示连不上。在"系统设置 › 能耗"里打开"显示器关闭时防止自动进入睡眠"和"断电后自动启动"。如果希望停电或重启之后不用手动登录，可以在"系统设置 › 用户与群组"里打开自动登录（需要关闭 FileVault）。NGUU Host 在登录后自动启动。

## 3. 设置网络（设置指引第 2、3 步）

窗口的 **Network (built-in VPN)** 区。标题旁的 **?** 按钮有简短说明。

| 设置项 | 填什么 |
|---|---|
| **Interface**（网卡） | 路由器端口转发要指向的那块网卡。新设置会自动选中 macOS 上网用的那块，一般保留即可（不一定是列表第一个），例如"Ethernet (en0) — 192.168.1.20"。选 **All interfaces** 也可以 |
| **UDP port**（端口） | WireGuard 用的端口，默认 **51821**。一般不用改（路由器自带的 WireGuard 通常占用 51820） |
| **Public address**（公网地址） | Viewer 从外面找到这台 Mac 的地址。下拉菜单里是 Host **自动检测**到的公网 IP，按网卡分别列出，例如"203.0.113.25 — via en0 (192.168.1.20)"。选中它，网卡也会跟着切换到检测到它的那块（选的是 All interfaces 时保持不变）。如果运营商会更换你的 IP，选 **Other** 后在下面输入 DDNS 域名 |

填好后点 **Apply**，约 1 秒生效，不需要重启。

几点说明：
- **公网地址不限制 Viewer 从哪里连接**。Viewer 在办公室、酒店、5G 都可以连接；这里填的是"去哪里找这台 Mac"，不是"允许谁连"。
- Host 通过 STUN（视频通话软件同样使用的协议）向 Cloudflare 和 Google 的服务器询问本机的公网 IP，每 10 分钟一次；网卡地址变化时、打开窗口时（距上次检测超过 1 分钟），或点 **Detect Again** 时也会询问。
- 保存的公网 IP 不再是本机的公网 IP 时（例如运营商换了 IP），设置指引第 3 步会变成 ⚠，状态栏也会提示。从下拉菜单选新检测到的 IP，点 Apply，然后让每个 Viewer 在 Connection Settings 里改成新地址。
- WireGuard 监听的网卡连不上互联网时，第 2 步会变成 ⚠。

## 4. 路由器端口转发（设置指引第 5 步）

在家里的路由器管理页面添加一条端口转发（也叫"虚拟服务器"或"NAT 转发"）：

| 项目 | 值 |
|---|---|
| 协议 | **UDP** |
| 外部端口 | 51821（与 Host 的 UDP port 相同） |
| 内部 IP | Host 所选网卡的地址，例如 192.168.1.20（设置指引第 5 步里写着；选 All interfaces 时，用连接路由器的那块网卡的地址） |
| 内部端口 | 51821 |

Host 自己无法确认端口转发是否生效：等第一个 Viewer 从互联网连上之后，第 5 步才会变成 ✓。如果只有局域网或 VPN 里的 Viewer 连过，设置指引的摘要会提示从互联网连接还需要端口转发（"…not confirmed yet"）。在同一局域网，或经 Tailscale 等 VPN 连接的 Viewer 不需要端口转发。

**路由器用了别的外部端口**：如果路由器只能把另一个外部端口（例如 40000）转发到本机的 51821，就在 Host 的 Public address 里写成 `IP:40000`（例如 `203.0.113.25:40000`）再 Apply。设置指引会显示"forward outside UDP 40000 to …, UDP 51821"，Viewer 的 UDP port 填 40000。

**WAN 口 IP 和检测到的公网 IP 不一样怎么办**：先对比路由器 WAN 口的 IP 和 Host 检测到的公网 IP。两者相同就没问题。不同的话，有两种可能：
- **光猫也在做路由（双重 NAT）**：WAN 口 IP 通常是 192.168.x.x 这类内网地址。在光猫上也做一次同样的 UDP 端口转发（转发到你路由器的 WAN 口 IP），或者把光猫改成桥接模式。
- **运营商 NAT**：WAN 口 IP 常在 100.64.0.0 – 100.127.255.255 之间，你和其他用户共用一个公网 IP，端口转发无法生效。这种情况需要向运营商申请公网 IP。

## 5. 添加 Viewer（设置指引第 4 步）

1. 在 Host 窗口的 **Viewers** 区点 **Add Viewer…**。
2. **Name**：给这台 Viewer 起个名字，例如 office-mac。
3. **This Mac's public address**：Viewer 默认连接的地址，已填好检测到的公网 IP 或你保存的 DDNS。Viewer 之后可以改。
4. 点 **Create Profile**，再点 **Copy Profile**。
5. 用 **AirDrop 或 U 盘**把这段 `nguu-vpn:…` 文本交给 Viewer 所在的 Mac，用完删除副本。**不要用邮件或聊天软件发送**：它包含这台 Viewer 的私钥和访问令牌。

每台控制用的 Mac 用一个独立的 profile。**Remove Viewer…** 会立即让对应的 profile 失效。

## 6. 安装并连接 NGUU Viewer（控制端 Mac，设置指引第 6 步）

1. 打开 `NGUU-Viewer-<版本>.dmg`，把 NGUU Viewer 拖进"应用程序"。
2. 打开 NGUU Viewer（1.0.0 起经过 Apple 公证：macOS 只会确认一次是否打开从互联网下载的 App；更早的版本要在"系统设置 › 隐私与安全性"点**仍要打开（Open Anyway）**）。如果询问"本地网络"权限，选允许。
3. 出现 **Connect to NGUU Host** 对话框，上面列出了步骤：
   - **VPN profile**：粘贴 `nguu-vpn:…`。
   - **Host address**：Host 的公网 IP 或 DDNS，也就是 Host 窗口 Public address 里的地址，只填地址，不要带 `:端口`。留空就用 profile 里的地址。
   - **UDP port**：路由器对外的端口，默认 51821（路由器映射了别的外部端口时，填那个端口，Host 设置指引第 6 步里写着）。留空就用 profile 里的端口。
   - **Name**（1.4.0 起，可选）：这台 Host 的名字；**Jumphost** 和 **Jumphost UDP port**（可选）：也能经 NGUU Jump 连到它时填跳板机，见第 11 节。
4. 点 **Connect**，接着出现 **Choose a PIN**（1.3.0 起）：输入两次自己选的 4 位数字 PIN；这台 Mac 能用 Touch ID 时可以勾选 **Also unlock with Touch ID**，然后点 **Save**。连上后，Host 设置指引的第 6 步变成 ✓（显示 Viewer 的名字和来源地址），步骤自动收起，摘要变成"Set up: …"。

对话框（以及断开时的对话框）左下角的 **?** 按钮会打开本指南。

**多台 Host（1.4.0 起）**：App 菜单 › **Add Host…** 再加一台（一样粘贴它的 profile；每台 Host 各自生成 profile）。保存了多台时，解锁后出现 **Hosts** 窗口：选中一台点 **Connect**（或双击），每台在自己的窗口里，可以同时连接、同时操作多台；**Edit…** 修改、**Remove…** 删除。菜单 **Window › Hosts** 随时打开这个窗口，**Window** 菜单里列出所有打开的窗口。只保存了一台时解锁后直接连接（按住 ⌥ 打开时显示 Hosts 窗口）。File 菜单、Terminal 菜单和 **Connection Settings…** 作用于最前面窗口的那台 Host。同一台 Host 同时只能在一个窗口里连接（Host 一次只接受一个 Viewer，两个连接会互相挤掉）：直连地址和跳板机写在同一个 Host 里，不要存成两个。退回 1.3.0 时它只看得到第一台 Host，在 1.3.0 里保存任何改动（例如记住密码）会丢掉其余的 Host。

**保存的连接和 PIN（1.3.0 起）**：所有 Host 的 profile、地址和端口加密保存在这台 Mac 上。打开 NGUU Viewer 时先出现 **Unlock NGUU Viewer**，输入 PIN（输满 4 位自动解锁）或用 Touch ID，解锁之后才连接；解锁之前不显示任何已保存的信息。
- 每次打开 App 都要解锁一次，之后不再询问：1.4.0 起断开后点 **Reconnect** 不用再解锁；1.6.0 起打开一台 Host 的 **Connection Settings…**（或 Hosts 窗口的 **Edit…**）也不再要求 PIN 或 Touch ID，关掉所有窗口后 App 也不退出（见下面"使用中要注意"）。App 开着时不会再锁上，离开时请锁好这台 Mac，或者退出 App（App 菜单 › **Quit NGUU Viewer**）；什么窗口都没开满 15 分钟时它自己退出。
- 只有 **Change PIN…** 和开关 **Use Touch ID to Unlock** 还要先输入当前 PIN 或用 Touch ID（另一个 NGUU Viewer 改过 PIN 时，下次打开设置或 Hosts 窗口会再问一次）。
- 因为设置不用再验证就能打开，1.6.0 起 **Connection Settings…** 里不再显示保存的 profile（其中有私钥和令牌）：VPN profile 一栏是空的，留空就沿用原来的，要换就粘贴新的。
- Touch ID 要这台 Mac 有 Touch ID：MacBook 合上盖子时、Mac mini 等的妙控键盘（带 Touch ID）没有连接时用不了，这时输入 PIN。增加或删除指纹后 Touch ID 不再能解锁：用 PIN 解锁后，NGUU 会问要不要按现在录入的指纹重新设置 Touch ID（**Set Up Again** / **Turn Off** / **Not Now**）；指纹不是你改的，就选关掉。
- 解锁后如果之前有人输错过 PIN，会提示输错了几次；不是你输的，就换一个 PIN。
- PIN 连续输错 5 次后，每次都要先等待（1、5、15、60 分钟）；连续输错 10 次，所有保存的 Host 会被清除，需要重新粘贴 profile。忘了 PIN：点 **Forgot PIN…**，清除后重新粘贴 profile（找不到 profile 时在 Host 上用 Add Viewer… 生成新的）。
- App 菜单：**Hosts…**、**Add Host…**、**Connection Settings…**、**Change PIN…**（先输入当前 PIN 或用 Touch ID）、**Use Touch ID to Unlock**（打开或关闭）、**Forget Saved Passwords**（所有 Host 的）、**Forget All Saved Hosts…**。
- 1.3.0 之前的版本把连接以明文保存在 `~/Library/Application Support/NGUU/viewer.json`。第一次打开新版本时会出现 **Lock the saved connection**：点 **Keep It…**，用 Touch ID 或这台 Mac 的登录密码确认是你本人，再设置 PIN；或者点 **Set Up Again** 重新粘贴 profile。两种方式都会删除旧的明文文件。不过 Time Machine 备份里可能还留着旧的明文副本：想彻底一些，就在 Host 上用 **Add Viewer…** 给这台 Mac 生成新的 profile（Connection Settings… 里粘贴），再用 **Remove Viewer…** 删掉旧的那条。
- 没有安全隔区的老款 Intel Mac（没有 T2 芯片）不能用 Touch ID，PIN 那一路也只有钥匙串里的密钥和 PIN 两部分。
- PIN 只有 4 位，输错次数的限制由 NGUU 执行：如果有人已经同时拿到了加密文件和钥匙串里的那个密钥（这需要你的 Mac 登录密码，或者你允许以你的身份运行的程序），并能在这台 Mac 上运行程序，就能在几分钟内试完全部 10000 个 PIN。这是 4 位 PIN 本身的限度；只拷走文件（备份、磁盘镜像），什么都打不开。
- 钥匙串里的那个密钥在 Mac 上属于登录钥匙串，会随 Time Machine 备份（由登录密码保护）；有安全隔区的那部分在，备份拿到别的 Mac 上也打不开。
- 把旧的副本放回去（例如从备份恢复这个文件）会被拒绝：改过的 PIN、删掉的密码都不会因此回来。只恢复了文件、没有一起恢复钥匙串时，要点 **Forgot PIN…** 重新设置。
- 遇到暂时的问题（解锁过程中屏幕锁了、带 Touch ID 的键盘断开）只会提示改用 PIN，不会关掉 Touch ID。
- 加密方式：内容用 AES-256-GCM 加密。打开它的密钥由三部分合成：这台 Mac 钥匙串里的一个随机密钥（只有 NGUU Viewer 能直接读取）、这台 Mac 安全隔区（Secure Enclave）里的一个密钥（macOS 26 起是抗量子的 ML-KEM-768），以及 PIN 经 PBKDF2-HMAC-SHA256 600000 轮推导出的密钥；Touch ID 那一路则由安全隔区在指纹验证通过后才放行。所以只拷走文件（备份、磁盘镜像）打不开，换一台设备也打不开。整个存储只靠对称加密和硬件，没有哪一层只靠 RSA 或椭圆曲线，所以量子计算机上的 Shor 算法无从下手；Grover 算法最多把 AES-256 的强度减半到 128 位，仍然够用。

使用中要注意：
- **所有快捷键（包括 ⌘Q）都会发给远程的 Mac**。要退出，请用鼠标点 App 菜单里的 **Quit NGUU Viewer**。
- 修改一台 Host 的设置：在它的窗口里用 App 菜单 › **Connection Settings…**，或在 Hosts 窗口点 **Edit…**（1.6.0 起不用再解锁）。保存后那台 Host 的窗口按新设置重新连接，其他 Host 不受影响。
- 断开时，那台 Host 的窗口上会出现面板：**Reconnect**（重连）、**Connection Settings…**（修改设置）、**Close**（关闭这个窗口）或 **Save Diagnostics**。其他 Host 照常运行。1.6.0 起，所有 Host 的窗口和 Hosts 窗口都关掉后 App 不退出，保存的 Host 保持解锁：点程序坞里的 NGUU Viewer 图标，Hosts 窗口（或最小化的 Host 窗口）就回来，不用再输入 PIN 或用 Touch ID。什么窗口都没开满 15 分钟，App 自动退出、重新锁上（Mac 睡眠时它没法退出：醒来后马上退出，或者点程序坞图标时先要求 PIN 或 Touch ID）；退出 App 也会锁上。
- 窗口标题是 Host 的名字和这次走的路：设置了跳板机时是 `direct,`（直连）或 `via the jumphost`（经跳板机）；只有一个地址时只显示这个地址。
- 窗口上叠加显示每秒统计（帧率、码率、往返时延等），也会保存到 `~/Library/Logs/NGUU/`。
- 菜单 **Help › NGUU User Guide** 会在浏览器里打开本指南（1.8.0 起是公开网站上的页面，不用登录 GitHub）。

**远端 Mac 锁屏时（Host 和 Viewer 都需要 0.7.0 或更新版本）**：macOS 不允许录屏类软件显示锁屏界面，所以锁屏时画面是黑的。Viewer 会在画面上显示 **The remote Mac is locked** 面板：输入远端 Mac 的登录密码，点 **Unlock**（或按回车），Host 会唤醒屏幕，把密码输入锁屏界面并按回车。
- 解锁成功后面板自动消失；密码不对时面板上会说明，可以再试一次。
- 只在 macOS 报告远端处于锁屏状态时才输入密码：每输入一个字符前都会重新确认，一旦远端已经解锁（例如有人在 Mac 前用 Touch ID 解锁）就立即停止，不会按回车，以免密码被输入到桌面上的 App 里（macOS 报告的锁屏状态可能比在 Mac 前解锁晚一点点，那一刻仍可能有个别字符，或 NGUU 清空密码框用的全选 + 删除，进入桌面）。Viewer 断开或网络中断时也会停止：等待结果期间 Viewer 每 0.25 秒告诉 Host 自己还在，Host 要在请求之后收到过它才开始输入，3 秒没收到就停止，输完后还要再收到一次才按回车（已经按了回车的除外），并清除已经输入的部分（能识别密码框焦点时）。输入期间 Viewer 发来的其他按键和点击会被挡住；连续 3 次密码错误后，下一次要等 30 秒（每多错一次加倍，最多 5 分钟；成功解锁后清零）。远端锁屏期间在本机复制的内容不会同步到远端（解锁后也不会），所以先复制密码再粘贴到密码框时，密码不会进入远端 Mac 的剪贴板；解锁后再复制的内容照常同步。
- 密码经内置 VPN 加密传给 Host，只用来输入一次，Host 不保存、不写入日志。Viewer 默认也不保存。
- **记住密码**：输入密码时勾选 **Remember on this Mac (unlocks by itself next time)**，解锁成功后密码和这台 Host 一起存进上面的加密存储（每台 Host 各自保存）。1.4.0 起，以后这台远端 Mac 锁屏时，Viewer 直接用保存的密码解锁（面板显示 **Unlocking with the saved password…**），不用点按钮，也不用再输入 PIN（打开 App 时已经验证过）。只有这台 Host 的窗口在最前面、而且这台 Mac 没有锁屏、显示器没睡眠、没在运行屏幕保护程序、最近一分钟内用过它的鼠标或键盘时才会自动发送：否则面板写着 **The saved password unlocks it when this window is in front.**（窗口在最前面但没人碰这台 Mac 时显示 **The saved password unlocks it once you're back at this Mac (move the mouse, or press Return to unlock it now).**），免得你没在看的时候远端 Mac 被解锁、坐在它旁边的人看到桌面。保存的密码没能解锁时才出现密码框（Remember 已勾选，输入新密码就会替换旧的），本次运行中（重连后也一样）不再自动发送它；保存的密码不会因此被删除（锁屏偶尔也会漏掉正确的密码）。你自己在这个窗口里锁上远端 Mac 时（⌃⌘Q，或苹果菜单 › 锁定屏幕），不会被自动解锁（重连后也一样，直到它被解锁过）：按回车（或点 **Unlock**）才用保存的密码解锁。App 菜单 › **Forget Saved Passwords** 删除全部保存的密码；一台 Host 换成另一台 Mac 的 profile 时，它的密码也会一并删除。
- 面板上的 **Hide** 可以先把面板收起来，之后用菜单 **File › Unlock Remote Mac…** 重新打开。
- 远端 Mac 显示的是登录窗口或另一个用户的桌面（快速用户切换、注销）时无法从这里登录；NGUU Host 没有"辅助功能"权限时也无法输入。面板会说明原因。
- 重启后（尤其开了 FileVault 时）NGUU Host 要等有人在 Mac 上登录后才会运行，这时 Viewer 连不上。
- iPhone / iPad 网页版也会显示同样的解锁卡片（点 **Hide** 收起后，点工具栏上方的"The Mac is locked. Tap to unlock."重新打开）。**注意**：网页版的连接不经过内置 VPN（用 HTTP 建立），密码虽然加密传输，但如果有人能主动拦截你的网络，就可能截获，所以只应在自己的网络或自己的 VPN 里使用。Safari 可能提示存储这个密码，选"不存储"（或"此网站永不"）即可，NGUU 本身不保存它。
- Windows 版 Host 暂不支持解锁（Windows 只允许系统服务操作锁屏界面）。

## 7. 剪贴板和文件（需要 Host 和 Viewer 都是 0.5.0 或更新版本）

**剪贴板同步**：在一台 Mac 上复制的文字（包括带格式的文字）和图片，可以在另一台上直接 ⌘V 粘贴，双向自动同步。
- 这台 Mac 上复制的内容，**只在 Viewer 窗口位于最前面时**才发给远端。切到别的 App 时复制的内容（也包括从密码管理器复制的密码），等你回到 Viewer 窗口时才发过去；刚连上时剪贴板里已有的内容也一样。从密码管理器复制的内容到了另一台 Mac 后，90 秒后会自动从那边的剪贴板清除（期间复制了别的内容则不清除）。
- 在远端复制的内容会马上到这台 Mac。如果当时 Viewer 窗口不在最前面，要等你回到 Viewer 窗口时才放进本机剪贴板（期间你在本机又复制了别的内容，就以本机的为准）。
- 在 Finder 里复制的**文件**不会同步，请用下面的拖放发送。超过 32 MB 的内容不同步（图片按转换成 PNG 后的大小算）。很大的图片需要一点时间才能传到，切换窗口后稍等再粘贴。
- 两台 Mac 登录同一个 Apple ID、开着"通用剪贴板"时也能正常使用：刚同步过去的内容不会再被传回来。
- 不想同步时，取消勾选菜单 **File › Sync Clipboard**（会记住这个选择），远端也不再发送剪贴板内容。
- 同时连着几台 Host 时（1.4.0 起），它们共用这台 Mac 的剪贴板：在一台远端复制的内容，切到另一台的窗口时也会发过去。在一台锁屏的 Host 窗口在最前面时（之后切到别的应用复制也算），或者刚在别的应用里复制完就切到那台锁屏 Host 的窗口，在本机复制的内容不发给任何一台（可能是那台的密码），它解锁或切到另一台的窗口后也不补发（连接后、锁屏前就在剪贴板里的内容，由保存的密码自动解锁后照常发送）；那台窗口会提示 **Your clipboard wasn't sent here**，再复制一次即可。在后台自己锁屏的 Host 不影响其他 Host 的剪贴板。
- 以后的 macOS 版本可能会在程序读取剪贴板时询问是否允许（Apple 已经预告了这项隐私保护）。如果哪台 Mac 上出现"NGUU Host / NGUU Viewer 想粘贴来自其他 App 的内容"的提示，请选择始终允许，否则同步会一直弹窗或不工作。

**把文件发到远端**：把文件或文件夹从 Finder 拖到 Viewer 窗口的画面上，或用菜单 **File › Send Files to Remote…** 选择。它们会保存到远端 Mac 的"下载"文件夹（`~/Downloads`）。同名时自动改名为"名称 2"，不会覆盖已有文件。传输中，画面顶部那行统计（以 `[VideoToolbox]` 结尾）后面显示进度条：↑ 发送、↓ 接收，文件名、已完成的百分比和总大小、当前速率（例如 `↑ report.pdf (+3) 45% of 100 MB · 12.3 MB/s`，`+3` 是后面还排着的文件数；进度条按这一批的总量计算，从 1.4.0 之前的 Mac Host 或 Windows Host 下载时按单个文件）。窗口太窄时进度条放在统计行下面。完成后左下角显示结果。

**从远端下载文件**：菜单 **File › Download from Remote…** 打开远端 Mac 的文件列表。用上方的 Home、Desktop、Documents、Downloads 按钮或输入路径（例如 `~/Documents`）浏览，选中文件或文件夹后点 **Download**，或双击文件。双击文件夹（或选中后按回车、⌘↓）会打开它，⌘↑ 回到上一层，⌘W 关闭窗口。它们会保存到这台 Mac 的"下载"文件夹，完成后可以点 **Show in Finder**。

**说明：**
- 菜单 **File › Cancel Transfers** 可以取消所有正在进行的传输，会立即停止。未传完的文件会被删除，已经传完的保留（已经全部发出、只等对方确认的上传会照常完成）。
- 传输时会自动降速，以保证画面流畅；所以大文件不一定能用满带宽。
- 文件夹（包括 App）里指向文件夹内部的符号链接会照样建立，所以 App 可以直接收发；路径会走出文件夹的链接（例如绝对路径，或用 `..` 退到文件夹外面）不传输，结果里会列出。空文件夹会照样建立。传输中断后需要重新开始，不支持断点续传。一次最多 10 万个文件；远端文件夹超过 2 万项时，列表只显示按名称排序的前 2 万项。
- 接收端的磁盘剩余空间不够（还要保留 64 MB）时，文件在传输前就会被拒绝，并说明原因。
- 从远端下载的文件和文件夹会像浏览器下载的一样被标记，第一次打开其中的 App 或脚本时 macOS 会先检查。
- 第一次往远端的"下载"文件夹写入，或浏览远端的"桌面"、"文稿"、"下载"时，远端 Mac 上可能弹出"NGUU Host 想访问……文件夹"的提示，在画面里点**允许**即可。（这台 Mac 上的 NGUU Viewer 第一次保存下载时也可能问一次。）Host 更新后可能需要再允许一次。
- 从"照片"或"邮件"直接拖出的项目不能发送，请先存成文件再拖。Finder 标签和其他扩展属性不会传过去。
- Viewer 的"从远端下载"窗口在最前面时也算 Viewer 窗口在前面（可以把在远端复制的路径粘贴进去）。
- iPhone / iPad 的 App 同步剪贴板（文字和图片），但不传文件；网页版两者都不支持。

## 8. 终端（Host 和 Viewer 都要 0.10.0 或更新版本，Mac 被控端）

菜单 **Terminal › New Terminal Window** 打开一个终端窗口，里面是远端 Mac 上的 shell：远端登录用户的登录 shell（例如 zsh），从主目录开始，和在远端打开"终端"App 一样。终端窗口在最前面时，⌘N 再开一个。
- 在这个窗口里打的字直接进入远端的 shell，不经过画面：没有视频的延迟和模糊。中文输入法、复制（⌘C）、粘贴（⌘V）、全选（⌘A）都和"终端"一样，⌘W 关闭窗口。
- 可以同时开多个终端窗口（每次连接最多 8 个）。改变窗口大小时，vim、top 之类的程序会跟着调整。
- 输入 `exit` 正常退出时窗口自动关闭；shell 以错误状态结束时窗口保留，并显示结果。关闭窗口会结束这个 shell 和从它启动的后台任务（和"终端"一样，用 `nohup` 或 `disown` 脱离的程序、以及自己忽略挂断信号的程序会继续运行）。连接断开时所有终端都会结束：窗口里显示 [Disconnected from the remote Mac]，Viewer 随即提示重新连接，重新连接或退出时终端窗口随之关闭。关闭画面窗口时终端窗口一起关闭。
- 命令输出很多时（例如 `cat` 一个大文件）会按 Viewer 显示的速度传输，所以画面不会被拖慢，⌃C 也能马上停下。粘贴很长的内容时按程序读取的速度输入，不会丢；中途按 ⌃C 会中断程序，并丢弃还没输入的部分（vim 这类自己处理 ⌃C 的程序收到的是一个按键，粘贴会完整输入）。
- 和"终端"的默认设置一样，⌥ 键用来输入特殊字符（例如 ⌥e 输入重音），不作为 Meta 键。
- 终端以远端 Mac 登录用户的身份运行，权限和他在"终端"里一样。在终端里第一次访问"桌面"、"文稿"、"下载"等文件夹时，远端 Mac 上可能弹出"NGUU Host 想访问……"的提示，在画面里点**允许**即可。终端里的程序控制其他 App（例如 `osascript`）、使用摄像头或麦克风时也会这样询问；通讯录、照片等其他权限的请求可能直接被拒绝。
- 远端 Host 窗口 Session 区的 Terminal 一栏显示当前开着几个终端。Host 的日志只记录终端的打开和结束，不记录输入或输出的内容。
- 远端 Mac 锁屏时不能打开新的终端（菜单会提示先解锁：**File › Unlock Remote Mac…**，见第 6 节），解锁后即可打开。已经开着的终端在远端锁屏后照常运行。
- 不想让 Viewer 打开终端：用命令行启动 Host 时加 `--no-terminal`。
- 按住 ⌘ 点击输出里的网址（http、https、mailto）会在本机打开；文件路径指的是远端 Mac 上的文件，不会在本机打开。
- iPhone / iPad（App 和网页版）没有终端。连接 NGUU Host for Windows 或 0.10.0 以前的 Host 时，Mac Viewer 的菜单会说明不能打开终端的原因。

## 9. Windows 电脑作为被控端（NGUU Host for Windows，0.6.0 起）

NGUU Host 也有 Windows 10 / 11 版，用法和 Mac 版一样：同样的内置 VPN、profile、端口，Mac 上的 NGUU Viewer 和 iPhone 网页版都能连接，剪贴板和文件传输也一样。

1. 从 Release 页面下载 `NGUU-Host-<版本>-Windows-x64.exe`（Windows on ARM 的电脑可以用 `-arm64.exe`），双击打开，按提示安装。它安装在当前用户的目录里，不需要管理员密码；只有添加防火墙规则时 Windows 会弹一次"是否允许更改"，请点**是**。Windows 可能提示"已保护你的电脑"（程序没有签名），点**更多信息 › 仍要运行**。
2. 安装后它会在登录时自动启动，任务栏右下角有图标。双击图标（或右键 › Open NGUU Host）会在浏览器里打开它的窗口。窗口只能从这台电脑打开，地址里带一个每次启动都会更换的密钥。
3. 窗口里的内容和 Mac 版对应：顶部是设置向导；Network 选路由器转发到的网卡（例如"以太网"）和 UDP 端口，点 **Apply**；在 Public address 选择检测到的公网地址（或填写 DDNS），点 **Save**；然后 **Add Viewer…**，把 profile 粘贴到 Mac 上的 NGUU Viewer。路由器端口转发同第 4 节。
4. 键盘：Mac 的 ⌘ 默认当作 Ctrl（⌘C 复制、⌘V 粘贴），⌥ 当作 Alt。想把 ⌘ 当作 Windows 键，在窗口的 **This PC** 里改；有多个显示器时也在那里选择传哪一个。
5. 收到的文件保存在 Windows 的"下载"文件夹，会被标记为"来自网络"（Office 会用受保护的视图打开）。Windows 不允许的字符（`\ : * ? " < > |`）会换成 `_`。
6. 更新：打开新版本的 exe 并确认即可，设置、profile 和"登录时启动"的选择都会保留。可以通过 NGUU 远程更新（把 exe 拖到 Viewer 画面上传到 PC 的"下载"文件夹再打开；上传的文件带有"来自网络"标记，Windows 可能提示"已保护你的电脑"，点**更多信息 › 仍要运行**）：NGUU Host 重启时连接会断开几秒，之后重新连接即可；更新不会弹出管理员确认。如果首次安装时没有添加防火墙规则，更新完成后会询问是否现在添加——远程操作时请点**否**（管理员确认会出现在远程看不到的安全桌面上）。需要 64 位的 Windows 10 或 11。
7. 卸载：设置 › 应用 › NGUU Host › 卸载。删除防火墙规则时 Windows 会请求一次管理员确认，所以请在电脑前操作。可以选择保留设置，重新安装后原来的 profile 仍然可用。

**Windows 的限制：**
- UAC 弹窗（"是否允许此应用更改你的设备"）、锁屏和登录界面属于安全桌面，普通程序看不到也点不了；这时画面会停在上一帧，窗口里会说明。以管理员身份运行的程序也不能被远程操作，除非 NGUU Host 也以管理员身份运行。
- 一次只传一个显示器（在窗口的 This PC 里选择）。大于 4096×2304 的显示器（例如 5K、5120×1440）超出 Windows H.264 编码器的范围，会使用备用编码方式。
- 视频用 Windows 自带的 H.264 编码器；如果它不可用（例如没有安装媒体功能包的 Windows N 版），会改用一种需要较快网络的备用编码方式（无压缩；画面大于约 130 万像素时会缩小发送，例如 1920×1080 变成 1520×854）。
- 同一时间只给一个 Windows 用户使用（快速切换用户时，第二个用户的 NGUU Host 会发现端口已被占用）。
- NGUU Host 在登录后运行：电脑睡眠时连不上（在"设置 › 系统 › 电源"里把睡眠设为"从不"），Windows 更新重启后要有人登录才能再次连接（或者设置自动登录）。

## 10. iPhone / iPad

有两种方式：**NGUU Viewer for iPhone**（App，0.9.0 起，推荐）和**网页版**（不用装 App）。

**NGUU Viewer for iPhone（App）**：1.8.0 起在 App Store 上（1.0.0 到 1.7.0 只能经 TestFlight 内部测试安装）。和 Mac Viewer 一样通过内置 VPN 连接，在外网（5G、别处的 Wi-Fi）也能安全使用，不需要 iPhone 和被控端在同一个网络。适用于 iPhone 和 iPad（iOS 17 或以后）。
1. **安装**：在 iPhone 或 iPad 上打开 [App Store 里的 NGUU](https://apps.apple.com/app/id6843910880)，点"获取"。新版本由 App Store 更新。以前经 TestFlight 装过的，直接从 App Store 安装就会替换掉 TestFlight 版，App 里保存的 Host 和 PIN 都保留。
2. **Profile**：在 Host 窗口点 **Add Viewer…**，为这台 iPhone 单独生成一个 profile。不要和 Mac Viewer 共用同一个 profile：两台设备同时用同一个会互相顶掉。私下传到 iPhone，例如 AirDrop，或在登录同一 Apple ID 的 Mac 上拷贝、在 iPhone 上粘贴（通用剪贴板）。
3. **连接**：打开 NGUU，在 **Add a Host** 页面点 **Paste**（粘贴）。地址和端口会按 profile 自动填好；也能经跳板机连到它时，在 **Jumphost (optional)** 里填跳板机的地址和端口（直连总是先试）。可以在 **Name** 里起个名字。然后点 **Connect**，第一次再在 **Choose a PIN** 页面输入两次 4 位 PIN（可以打开 **Also unlock with Face ID**）。保存的 Host 加密存在这台 iPhone 上，密钥只在这台设备的钥匙串里，不会进 iCloud，也不会随备份恢复到别的设备。打开 App 先显示 **NGUU is locked**：自动请求面容 ID，或者在数字键盘上输入 PIN，解锁后才连接；App 在后台满 15 分钟后回来，也要重新解锁（1.6.0 之前是 1 分钟；在后台时，App 切换器里显示的是锁的图标，不是远端画面）。1.4.0 起可以保存多台 Host：只有一台时解锁后直接连接，多台时显示 **Hosts** 列表，点一台连接（一次连一台），点 ⓘ 改它的设置，点 **+** 添加。正在连接时，或断开后（工具栏最右边的 ⏻），点 **Hosts** 回到列表；列表的 **Lock** 区可以开关 **Unlock with Face ID**（先输入 PIN 或用面容 ID）、**Change PIN…**、**Forget Saved Passwords**，**Forget All Saved Hosts** 会删除所有保存的 Host。锁屏卡片里打开 **Remember on this iPhone (unlocks by itself next time)** 可以记住远端 Mac 的密码，以后锁屏时 App 在前台就自动用它解锁，没能解锁时才显示密码框；你自己在 App 里锁上时不会自动解锁（切到别的 App 再回来也一样），点 **Unlock** 才用保存的密码。PIN 的规则（输错 5 次后等待、10 次清除，**Forgot PIN?**）和 Mac 一样，见第 6 节。1.3.0 之前保存的连接：第一次打开时点 **Keep It**（用面容 ID 或 iPhone 密码确认）或 **Set Up Again**。
4. 第一次连接局域网里的 Host 时，iOS 可能询问 NGUU 是否可以查找本地网络上的设备，请允许。
5. **画面（1.1.0 起）**：默认铺满整个屏幕（工具栏的 **Fill**）：远端桌面的整个高度占满屏幕高度，竖着拿 iPhone 时不再上下留黑边，桌面左右超出屏幕的部分用两指左右滑动查看（松手后会顺势再滑一段；手指按一下就停，这一下不会点到 Mac）。
   - 触控板模式下把指针移到屏幕边缘，画面也会跟过去。
   - 触摸模式下拖动东西到屏幕边缘停住，画面会继续往那边滚动，可以拖到桌面上看不到的地方。
   - 竖屏时屏幕顶部的灵动岛（或刘海）和圆角会挡住画面最上面的一小条（远端的菜单栏）。触控板模式下把指针移到菜单栏（放大时也一样），画面会下移到灵动岛下面；指针往下移开，画面再移回去。触摸模式下画面不会下移：要点被挡住的菜单，先切到触控板模式或 **Fit**。
   - 打开键盘时画面会缩小，仍然显示桌面的整个高度；收起键盘后恢复。
   - 想一眼看到整个桌面，点工具栏的 **Fill** 切换成 **Fit**（再点一次切回）；App 会记住这个选择。放大之后点它，先恢复成没放大的样子。
   - 横屏时 Fill 同样是整个高度占满，iPhone 屏幕比桌面更宽，所以左右两边仍有黑边。
6. **操作**：和网页版相同（见下），只是画面明显比屏幕宽时，两指左右滑动用来移动画面，不再左右滚动 Mac。要左右滚动，先切到 **Fit**（并且不要放大）。铺满后画面只比屏幕宽一点（不超过 10%，例如 16:10 的桌面在 11 英寸 iPad 横屏上）时，Fill 直接显示整个桌面（上下留很窄的边），两指左右滑动仍是左右滚动。此外：
   - 外接键盘（iPad 妙控键盘、蓝牙键盘）的按键原样发给 Mac，⌘ 快捷键也一样（⌘Tab、⌘空格等 iOS 自己保留的除外），按住会连发。
   - iPad 的触控板和鼠标可以直接指向、点击、右键和滚动；画面比屏幕宽时，指针移到屏幕边缘画面会跟着移动，画面明显更宽时触控板左右滚动也会移动画面。
7. **锁屏**：远端 Mac 锁屏时，App 会显示密码卡片，输入密码即可解锁。密码经内置 VPN 发送，和 Mac Viewer 一样。
8. **剪贴板**：Mac 上复制的文字和图片会自动到 iPhone。在 iPhone 上复制后回到 NGUU，内容会发给 Mac。
   - 第二个方向 iOS 每次会先问"是否允许粘贴"；在"设置 › NGUU › 从其他 App 粘贴"里选"允许"后就不再问。
   - 远端锁屏期间在 iPhone 上复制的内容不会发过去，因为那可能是锁屏密码。
   - 不想同步时，在连接设置里关掉 **Sync Clipboard**。
   - App 暂不支持传文件，请用 Mac Viewer。
9. **切换 App**：连接时 iPhone 不会自动锁屏。切到别的 App 或手动锁屏后，iOS 会暂停 NGUU，连接随之断开；回到 NGUU 时会自动重连。在 Wi-Fi 和蜂窝网络之间切换时，连接会尽量保持不断。

**网页版**：
1. 在 Host 窗口点 iPhone / iPad 一行的 **Copy Link**，把链接发到 iPhone，用 Safari 打开。**链接里包含访问令牌**，和 profile 一样要私下传（例如 AirDrop），不要用邮件或聊天软件发送。
2. 1.3.0 起网页版不保存令牌：每次都要用带令牌的链接打开，或者在页面上粘贴令牌（刷新页面后也要重新粘贴）；打开后地址栏里的令牌会去掉。可以用"分享 › 添加到主屏幕"，但从主屏幕打开时同样要粘贴令牌。想要记住连接又有 PIN / 面容 ID 保护，请用上面的 App。
3. 操作方式：默认是触控板模式。单指滑动移动指针，轻点是点击，双指轻点是右键，双指滑动是滚动，双指捏合是缩放。工具栏里有键盘（可以直接输入中文）、粘滞的 ⌘ ⌥ ⌃ ⇧、esc、tab、方向键，以及切换模式等按钮。

**限制**：Safari 用不了 NGUU 的内置 VPN。Host 的 Interface 选的是某块网卡时，网页只在那块网卡的地址上提供，iPhone 必须连在那块网卡所在的网络。选 **All interfaces** 时，iPhone 也可以经自己的 VPN（例如 Tailscale）访问。

## 11. 跳板机（NGUU Jump，0.8.0 起）

被控端不能直接从外网访问时（没有公网地址、路由器不能给它做端口转发，或它所在的网络不能上网），可以在一台控制端能访问、并且它自己能访问到被控端的机器上运行 NGUU Jump，由它转发。被控端不会主动连接跳板机，只要跳板机能访问到它（例如在同一个局域网里）。

- NGUU Jump 运行在 64 位 Linux 上（x86-64 或 ARM64，例如 64 位系统的树莓派；发布页的 `NGUU-Jump-<版本>-Linux-x64.tar.gz` / `-Linux-arm64.tar.gz`），不需要安装，用一个配置文件设置；它不共享自己的屏幕。1.7.0 起不再提供 macOS 和 Windows 版（最后一版是 1.6.0）：已经装着的还能用，但不会再更新。
- 从 macOS 或 Windows 上的跳板机换到 Linux 上时 `nguu-jump.json` 可以拷过去，但设了 `"listen"` 的要改成新机器的地址，`"target"` 用了 `.local` 名称或只有 Windows 认得的电脑名的要改成 IP 地址（Linux 上不解析这些名称），然后 `--check` 看一遍；旧机器上的开机自动运行要删掉：macOS 上 `launchctl unload ~/Library/LaunchAgents/com.nguu.jump.plist` 再删掉这个文件，Windows 上以管理员身份运行 1.6.0 压缩包里的 `uninstall-task.cmd`。路由器上 `vpnPort` 的端口转发改到新机器（下面第 3 步）；跳板机的地址变了的话，每台被控端的 **Public address** 和每个 Viewer 里的跳板机地址也要改（第 4 步）。
- Mac Viewer 的连接（内置 VPN）经跳板机**原样转发**：加密在 Viewer 和 Host 之间端到端进行，跳板机没有任何密钥，看不到也改不了画面、按键和密码。
- iPhone / iPad 网页版也可以经跳板机访问（可选）：跳板机转发网页，并让视频经它的一个 UDP 端口转发。网页和不经跳板机时一样是普通 HTTP 加令牌、不走 VPN，这条路上跳板机能看到令牌，所以只用可信的跳板机、只在可信网络中使用；默认只允许局域网和跳板机本机打开（跳板机在 Tailscale 上时还有 Tailscale；见 `webAllowFrom`）。

设置：

1. 把对应架构的压缩包（x64：一般的 PC 和服务器；arm64：64 位系统的树莓派等）解压到跳板机上的一个文件夹（`nguu-jump.service` 用的是 `/opt/nguu-jump`：`sudo mkdir -p /opt/nguu-jump && sudo tar -xzf NGUU-Jump-<版本>-Linux-<x64 或 arm64>.tar.gz -C /opt/nguu-jump --strip-components=1`），然后 `cd /opt/nguu-jump && sudo cp nguu-jump.example.json nguu-jump.json`，再编辑 `nguu-jump.json`（例如 `sudo nano nguu-jump.json`）：每台被控端一项，`"target"` 填跳板机访问它用的地址（局域网 IP），`"vpnPort"` 填跳板机上给它用的 UDP 端口（每台不同）；要用 iPhone 网页再加 `"webPort"`（TCP）和 `"mediaPort"`（UDP）。
2. `./nguu-jump --check` 检查配置、显示每项转发，并测试能否访问各被控端的网页端口；然后运行 `./nguu-jump`。开机自动运行用压缩包里的 systemd 模板 `nguu-jump.service`，步骤见压缩包里的 README.txt。
3. 如果 Mac Viewer 从外网连入，在跳板机所在网络的路由器上把每个 `vpnPort`（UDP）转发到跳板机。跳板机本身开着防火墙（ufw、firewalld 等）时，也要放行这些端口（例如 `sudo ufw allow 51831/udp`；用 iPhone 网页时还有 `webPort`（TCP）和 `mediaPort`（UDP））。iPhone 网页的端口（`webPort`、`mediaPort`）一般不要开放到外网：默认只有局域网（和 Tailscale）和跳板机本机能打开。跳板机有多个地址时，在配置里用 `"listen"` 指定 Viewer 连接的那个地址。
4. 每台被控端的 NGUU Host：**Network** 中选择跳板机能访问到的网卡（或 All），**Public address** 填"跳板机地址:vpnPort"（例如 `203.0.113.7:51831`），勾选 **Viewers come through a jumphost (NGUU Jump)**（这样 Host 不会再提示这个地址不是本机的公网 IP，设置指引也不会要求本机的路由器转发端口），保存后再 **Add Viewer…**，新的 profile 就指向跳板机。已经在用的 Viewer 不用换 profile：在 Viewer 里这台 Host 的设置中填跳板机即可（见下）。

**直连和跳板机都设置（1.4.0 起）**：Host 既能直连、又能经跳板机连接时（例如在家直连，路由器或网络不通时再经跳板机），在 Viewer 里这台 Host 的设置中 **Host address** / **UDP port** 填直连地址，**Jumphost** / **Jumphost UDP port**（iPhone App：**Jumphost (optional)**）填跳板机的地址和它给这台 Host 的 `vpnPort`。Viewer 总是先试直连（约 5 秒），连不上才走跳板机，之后两者轮流试，直到连上（一共约 25 秒，都不通就报连接失败）；每次 Reconnect 都重新先试直连。Mac 窗口标题写着这次走的是 `direct,` 还是 `via the jumphost`。这时 Host 上保留直连的 **Public address**、不要勾选 **Viewers come through a jumphost**（这个选项只影响 Host 的提示，经跳板机的连接照样能连上）；路由器照常把 UDP 端口转发给 Host，跳板机按上面配置。只能经跳板机时，把跳板机的地址和端口填在 Host address / UDP port、跳板机一栏留空（像 1.3.0 那样）；Host 设置了经跳板机时，profile 里的地址就是跳板机，都留空即可。
5. iPhone：在 Host 窗口点 **Copy Link**，把链接里的"Host 地址:47801"换成"跳板机地址:webPort"。

`"target"` 最好填 IP 地址（NGUU Jump 不解析 `.local` 名称）。修改配置后重新启动 NGUU Jump；重启会断开正在使用的 iPhone 网页（点 Retry 重连），Mac Viewer 的连接不受影响。开机自动运行的 systemd 模板带 `--keep-trying`：配置有误或端口被占用时每 10 秒重试，改好配置文件即可。

跳板机的日志会记下每个新的来源（`new sender`）和每个网页会话，可以用来确认 Viewer 是否到达了跳板机；Host 窗口里 Viewer 的来源地址会显示为跳板机的地址。

## 12. Host 窗口各区说明

| 区域 | 内容 |
|---|---|
| Setup guide | 设置步骤和当前状态（见第 2 节） |
| Status | VPN 状态（网卡、端口、Viewer 数量、警告）、屏幕录制、远程输入、iPhone 链接 |
| Network | 网卡、端口、公网地址（见第 3 节） |
| Session | 当前连接的 Viewer、来源、时长、视频统计，剪贴板和文件传输的状态（Transfers），以及开着几个终端（Terminal） |
| Viewers | 每个 Viewer 的最近握手、来源地址、流量；**被拒绝的握手**及原因；Add / Remove Viewer |
| Log | 最近的日志（完整日志在 `~/Library/Logs/NGUU/host.log`） |

关闭窗口后，Host 仍在菜单栏里继续服务。退出（Quit）后，Viewer 就连不上了，直到再次打开 NGUU Host 或下次登录。

## 13. 连不上怎么办

先看 Viewer 的提示，再到 Host 窗口看 **Setup guide** 和 **Viewers** 区。

**Viewer 提示"The VPN couldn't reach the host (tried 地址:端口)"**

依次检查：
1. **Host 有没有在运行、有没有睡眠、有没有登录**。菜单栏应该有 NGUU Host 的图标（见第 2 节第 4 步）。
2. **Host 的 Viewers 区有没有"Refused …"（被拒绝的握手）**。有的话，说明网络是通的，是 profile 的问题，见下表。
3. **Host 显示 0 viewers**（状态里写着"none can connect yet"）：说明 profile 已被删除，或者是为另一台 Host 生成的。用 Add Viewer… 生成新的 profile。
4. **地址对不对**。Viewer 里的 Host address 应该等于 Host 窗口 Public address 里检测到的 IP（或者你的 DDNS）。设置指引第 3 步出现 ⚠，说明公网 IP 变了。
5. **端口转发**。路由器上的 UDP 端口要转发到设置指引第 5 步写的内部 IP，端口和 Host 的 UDP port 一致。
6. **运营商 NAT 或双重 NAT**：见第 4 节。
7. **控制端所在的网络是否屏蔽 UDP**（有些公司网络只允许经代理上网）。可以用手机 5G 热点试一下。

**Host 窗口 Viewers 区"Refused …"的原因**

| 显示 | 含义 | 处理 |
|---|---|---|
| no viewer has this key | 这个 profile 已被删除，或者从未添加 | 用 Add Viewer… 生成新的 profile |
| refused as a replay | 这个 Viewer 的握手比已经接受过的还旧：通常是同一个 profile 用在两台 Mac 上，而这一台的时钟慢；也可能是重复或过于频繁的握手 | 每台 Mac 用自己的 profile；校准时间 |
| Also refused: … for other WireGuard keys | 为另一台 Host（或 Host 更换密钥之前）生成的 profile，或者互联网上的扫描器在试探端口 | 括号里的地址是你 Viewer 的地址时，给它生成新的 profile；否则是扫描器，可以忽略 |

除了上面"时钟慢"的情况，两台 Mac 共用一个 profile 时只会互相把对方挤掉，Viewers 区不会显示被拒绝。所以每台 Mac 请用自己的 profile。

**其他问题**

| 现象 | 处理 |
|---|---|
| Viewer 提示 "couldn't be resolved" | DDNS 域名解析不了：检查 DDNS 是否在更新，或者改填公网 IP |
| 画面黑屏，或 Status 显示 "Screen Recording permission missing" | 打开屏幕录制权限，然后点 Restart NGUU Host |
| 鼠标键盘没反应，显示 "Accessibility permission missing" | 打开辅助功能权限（不需要重启） |
| 状态显示 "UDP … is in use by another program" | 换一个端口并 Apply，记得同时改路由器转发和每个 Viewer 的端口 |
| 更新 Host 之后不能用（第一次更新到 1.0.0，或更早的版本） | 重新授权屏幕录制和辅助功能，然后点 Restart NGUU Host |
| Viewer 打开时，这台 Mac 上网变慢或断开 | 见下面的说明（1.2.0 起可以一键打包诊断信息） |
| 设备丢了 | 在 Host 用 Remove Viewer… 删除它的 profile。要彻底锁住，还要更换令牌：删除令牌文件（Mac：`~/Library/Application Support/NGUU/token`；Windows：`%APPDATA%\NGUU\token`），重启 Host（Mac：Host 窗口的 Restart NGUU Host；Windows：退出后重新打开），它会生成新的令牌；然后给其他设备重新生成 profile |

**Viewer 打开时，这台 Mac 上网变慢或断开（1.2.0 起）**

NGUU Viewer 的 VPN 只在 App 内部运行：不创建虚拟网卡，也不改这台 Mac 的路由和 DNS。常见的原因有两种：视频和文件传输占满了办公室网络的带宽（视频最多约 8 Mbit/s，传文件时会更多）；或者这台 Mac 上的其他 VPN、代理（公司 VPN、Shadowrocket、Tailscale 等）和 NGUU 的连接互相影响。

出问题时，趁 NGUU Viewer 还开着：

1. 点菜单 **Help › Save Diagnostics**（连接已经断开、正显示断开对话框时，点对话框里的 **Save Diagnostics**）。大约 15 到 35 秒后（网络越差越久），"下载"文件夹里会出现 `NGUU-Viewer-Diagnostics-日期时间.zip`，Finder 会选中它。第一次可能会弹出"允许 NGUU Viewer 查找本地网络上的设备"：请允许，然后再点一次 **Save Diagnostics**（第一次对路由器的检查会失败）。NGUU Viewer 没有反应时，用下面第 3 步的命令在"终端"里保存。
2. 自己可以先试：有文件在传就点 **File › Cancel Transfers**，看网络是否好转；再把其他 VPN 或代理 App 逐个关掉一会儿（NGUU Viewer 保持开着），看是哪一个和 NGUU 一起时出问题。
3. 退出 NGUU Viewer，看网络是否恢复。恢复后，在"终端"里运行下面这行，再存一份作对比：

   ```sh
   "/Applications/NGUU Viewer.app/Contents/MacOS/nguu-viewer" --save-diagnostics ~/Downloads
   ```
4. 把这些 zip 私下发给维护 NGUU 的人，说明当时具体哪里不正常（网页打不开、所有东西都慢，还是局域网里的设备连不上），以及当时开着哪些 VPN 或代理 App、第 2 步试出了什么。

zip 里有 Viewer 的日志（记录了连接的地址）、连接设置（去掉私钥、令牌和密码；在终端里保存、保险箱没有解锁时只写它怎样保存，不写内容）、当时的连接状态、这台 Mac 的网卡、路由、DNS、代理、VPN 配置、此刻各程序和各网卡的流量，以及几项连通性检查：路由器、按 IP 访问互联网（也绕过其他 VPN App 的隧道直接从网卡出去试一次）、DNS、网页。它不含密码、密钥或令牌，但有这台 Mac 的网络设置和 IP 地址，所以要私下发送。

Viewer 的日志平时就在 `~/Library/Logs/NGUU/viewer.log`（在 Finder 里用 **前往 › 前往文件夹…** 输入 `~/Library/Logs/NGUU` 打开；超过 5 MB 时较早的部分移到 `viewer.1.log`）。每次打开 Viewer 和每到新的一天会记一行日期，之后每行开头是当天的时间；`network:` 开头的行是这台 Mac 网络的每次变化，`session:` 开头的行是连接期间每分钟经隧道收发了多少数据（看画面时一般在几 Mbit/s 以内）。自己先看一眼：活动监视器 › 网络，按"已接收字节"排序，看 NGUU Viewer 是不是占了大部分流量。

## 14. 更新与卸载

- **自动更新（1.5.0 起）**：Mac Viewer（App 菜单 › **Check for Updates…**）、Mac Host（窗口的 **Updates** 一行）、Windows Host（窗口的 **Updates** 一节）和 NGUU Jump（`--update`）从公开的 GitHub Releases（[leesandao/nguu-app](https://github.com/leesandao/nguu-app/releases)）检查新版本，提示后自己下载、校验签名、安装。1.8.0 起不再需要 GitHub 令牌；1.5.0 到 1.7.0 仍用各自的令牌检查，照样能更新到 1.8.0。1.5.0 本身要手动装一次。
- **手动更新**：安装新版本的 pkg / dmg 覆盖即可。1.0.0 起更新会保留 Host 的两项权限（从 0.10.0 或更早的版本更新到 1.0.0 时要再授权一次）。Viewer 的设置会保留。
- **卸载 Host**：在终端执行：
  ```sh
  launchctl bootout gui/$(id -u)/com.nguu.host
  rm ~/Library/LaunchAgents/com.nguu.host.plist
  sudo rm -rf /Applications/NGUUHost.app
  sudo pkgutil --forget com.nguu.host.pkg
  ```
  设置保存在 `~/Library/Application Support/NGUU/`，日志在 `~/Library/Logs/NGUU/`，不需要的话可以一并删除。
- **卸载 Viewer**：先在 App 菜单点 **Forget All Saved Hosts…**（删除加密保存的 Host 和钥匙串里的密钥），再把 NGUU Viewer 从"应用程序"移到废纸篓。加密的连接在 `~/Library/Application Support/NGUU/viewer-vault.json`（1.3.0 之前是明文的 `viewer.json`），日志和统计在 `~/Library/Logs/NGUU/`。
- **iPhone / iPad App**：由 App Store 更新（打开 iPhone 设置 › App Store › App 更新，就会自动更新）。删除 App 会删除加密保存的 Host；钥匙串里剩下的密钥单独打不开任何东西（想一并删除，先在 Hosts 列表里点 **Forget All Saved Hosts**）。

## 15. 隐私与安全

- Mac Viewer 的画面、鼠标键盘、剪贴板、文件和终端都通过内置的 WireGuard 隧道传输，不经过任何第三方服务器。Host 的日志只记录剪贴板内容的类型和大小，不记录内容本身；终端只记录打开和结束，远端锁屏时不能打开新的终端。在 Mac Viewer 里输入的解锁密码同样经隧道传输，不记入日志；只有勾选了记住时才保存，而且加密保存（网页版输入的密码不经隧道，见第 6 节）。1.3.0 起两个 Viewer 保存的连接和密码都加密存放，用 PIN、Touch ID 或面容 ID 打开，加密方式见第 6 节。iPhone / iPad 的 App 和 Mac Viewer 一样全部经过隧道。网页版（1.3.0 起）不保存令牌，每次打开都要用链接或粘贴。iPhone / iPad 网页版不经过隧道（HTTP 加访问令牌），只应在自己的网络或自己的 VPN 里使用。
- 如果另一个 VPN App 的 DNS 把 Host 或跳板机的域名解析成假地址（Shadowrocket 之类），或者系统查不出能用的地址（域名不存在的情况除外），iPhone App 会经 Wi-Fi 或蜂窝网络向公共 DNS（阿里 DNS、DNSPod、Cloudflare、Google）查询这个域名。
- 为了检测公网 IP，Host 每 10 分钟会向 Cloudflare 和 Google 的 STUN 服务器发送一个很小的请求，这和视频通话软件的做法一样。
- 检查更新时会访问 GitHub（api.github.com 和 GitHub 的下载地址），GitHub 能看到你的 IP 地址：Mac Viewer、Mac Host 和 Windows Host 在打开自动检查时每 12 小时一次，或者你手动检查时；NGUU Jump 只在运行 `--check-update` 或 `--update` 时。1.8.0 起检查更新不带任何令牌或账号信息。iPhone App 不自己检查更新，由 App Store 负责。
- 完整的隐私政策见 [NGUU 隐私政策](https://leesandao.github.io/nguu-app/privacy.html)。
- 只有在点 **Save Diagnostics** 时，Mac Viewer 才会做几项连通性检查：ping 路由器，ping 1.1.1.1（Cloudflare），向系统 DNS 查询 apple.com，访问 https://www.apple.com；其中 ping 1.1.1.1 和访问网页，还会从每块连着路由器的网卡直接各再做一次。
- profile 相当于密码，请妥善保管。

---

# NGUU User Guide

[中文](#nguu-使用指南) · **English**

This guide is for people using NGUU: from installing it, to the first connection, to fixing a connection that
fails. It covers version **0.4.1** and later. For just what to enter on the viewer side (Mac, iPhone), see the [viewer guide](viewer-guide.md#nguu-viewer-guide-what-to-enter).

## 1. What you need

| You need | Notes |
|---|---|
| The Mac to control (for example, a Mac mini at home) | macOS 14 or later, with **NGUU Host** installed |
| The Mac you control it from (for example, at the office) | macOS 14 or later, Apple silicon or Intel, with **NGUU Viewer** installed |
| The home router | It must be able to set up **UDP port forwarding**, and its WAN must get a **real public IP** (not your provider's shared NAT) |
| An iPhone or iPad (optional) | NGUU Viewer for iPhone (from the App Store, connects through the built-in VPN), or the host's web page in Safari |

The installers are on the [NGUU download page](https://leesandao.github.io/nguu-app/) (the files are on [Releases](https://github.com/leesandao/nguu-app/releases/latest)):
`NGUU-Host-<version>.pkg` and `NGUU-Viewer-<version>.dmg`. The iPhone and iPad app is on the
[App Store](https://apps.apple.com/app/id6843910880).

## 2. Install NGUU Host (on the Mac to control)

1. Open `NGUU-Host-<version>.pkg` and follow the steps. This needs an admin password. It installs
   `/Applications/NGUUHost.app`, which starts at every login. From 1.0.0 the package is signed with Developer ID
   and notarized by Apple, so macOS no longer blocks it (for earlier versions, click **Open Anyway** in System
   Settings › Privacy & Security).
2. The NGUU Host window opens. At the top is the **Setup guide**: six steps, each marked with its current state.

   | Mark | Means |
   |---|---|
   | ✓ | done |
   | → | the next thing to do (in bold) |
   | □ | not done yet |
   | ⚠ | a problem to fix (explained on that line) |

   Once everything is set up and a viewer has connected, the steps fold away, leaving a summary: "Set up: viewers
   can connect." after a connection from the internet, or a reminder about the router's port forward (step 5)
   while only viewers on the LAN or a VPN have connected. To bring the steps back at any time, click **Show
   Steps** or choose **Help › Show Setup Guide**. After the host restarts (a new login, an update), they fold
   away again once a viewer connects.
3. **Step 1: screen access.** In System Settings › Privacy & Security, turn on **Screen Recording** and
   **Accessibility** for NGUU Host. The **Open Settings** buttons under Status open the right page. After
   turning on Screen Recording, click **Restart NGUU Host**.

> From 1.0.0 the host is signed with Developer ID, so later updates keep these two permissions. Updating from
> 0.10.0 or earlier to 1.0.0 asks for them once more (earlier versions were ad-hoc signed).

4. **Keep the host reachable.** While the host Mac sleeps or nobody is logged in, viewers can't connect. In System
   Settings › Energy, turn on "Prevent automatic sleeping when the display is off" and "Start up automatically
   after a power failure". To avoid logging in by hand after a power cut or restart, turn on automatic login in
   System Settings › Users & Groups (it needs FileVault off). NGUU Host starts at login.

## 3. Set up the network (Setup guide steps 2 and 3)

These settings are under **Network (built-in VPN)** in the window. The **?** button next to the heading gives a
short explanation.

| Setting | What to enter |
|---|---|
| **Interface** | The network adapter your router's port forward points to. A new setup selects the one macOS uses for the internet; usually keep it (it isn't always the first in the list). For example "Ethernet (en0) — 192.168.1.20". **All interfaces** also works |
| **UDP port** | WireGuard's port, **51821** by default. Usually leave it (a router's own WireGuard often uses 51820) |
| **Public address** | Where viewers find this Mac from outside. The menu lists the public IPs NGUU Host **detected**, one per adapter, for example "203.0.113.25 — via en0 (192.168.1.20)". Choosing one also switches Interface to the adapter it was detected through (unless All interfaces is selected). If your provider changes your IP, choose **Other** and type a DDNS name in the field below |

Click **Apply**. The change takes effect in about a second, with no restart.

Some notes:
- **The public address doesn't limit where viewers connect from.** A viewer can connect from the office, a
  hotel or 5G. It tells viewers where to find this Mac; it doesn't decide who may connect.
- To detect the public IP, NGUU Host asks Cloudflare's and Google's servers using STUN, the protocol video-call
  apps use. It asks every 10 minutes, when an adapter's address changes, when the window opens (if the last
  check is over a minute old), and when you click **Detect Again**.
- If the saved public IP stops being this Mac's public IP (for example, your provider changed it), step 3 turns
  ⚠ and the status line warns too. Choose the newly detected IP from the menu, click Apply, and have each
  viewer enter the new address in Connection Settings.
- If the adapter WireGuard listens on has no internet, step 2 turns ⚠.

## 4. Forward the port on your router (Setup guide step 5)

In your home router's admin page, add a port forward (also called a "virtual server" or "NAT rule"):

| Field | Value |
|---|---|
| Protocol | **UDP** |
| External port | 51821 (the host's UDP port) |
| Internal IP | the address of the host's chosen adapter, for example 192.168.1.20 (step 5 shows it; with All interfaces, use the address of the adapter connected to the router) |
| Internal port | 51821 |

NGUU Host can't check the port forward itself. Step 5 turns ✓ once a viewer connects from the internet. While
only viewers on the LAN or a VPN have connected, the Setup guide's summary says the internet path isn't confirmed
yet.
Viewers on the same network, or connecting through a VPN such as Tailscale, don't need it.

**If the router uses another outside port:** if the router can only forward another outside port (for example
40000) to this Mac's 51821, write the public address as `IP:40000` (for example `203.0.113.25:40000`) and Apply.
The Setup guide then says "forward outside UDP 40000 to …, UDP 51821", and viewers enter 40000 as the UDP port.

**If the router's WAN IP differs from the detected public IP:** compare your router's WAN IP with the public IP
NGUU Host detected. If they're the same, all is well. If they differ, there are two possibilities:
- **The provider's modem is a router too (double NAT):** the WAN IP is then usually a private address such as
  192.168.x.x. Forward the same UDP port on the modem as well (to your router's WAN IP), or set the modem to
  bridge mode.
- **Provider NAT (carrier-grade NAT):** the WAN IP is often between 100.64.0.0 and 100.127.255.255. You share
  a public IP with other customers and port forwarding can't work. Ask your provider for a public IP.

## 5. Add a viewer (Setup guide step 4)

1. Under **Viewers** in the host window, click **Add Viewer…**.
2. **Name:** a name for this viewer, for example office-mac.
3. **This Mac's public address:** the address the viewer uses by default. The detected public IP, or the DDNS
   name you saved, is already filled in. The viewer can change it later.
4. Click **Create Profile**, then **Copy Profile**.
5. Get the `nguu-vpn:…` text to the viewer Mac by **AirDrop or a USB stick**, then delete the copies. **Don't
   send it by email or chat:** it holds that viewer's private key and the access token.

Give each controlling Mac its own profile. **Remove Viewer…** stops a profile working at once.

## 6. Install and connect NGUU Viewer (on the controlling Mac, Setup guide step 6)

1. Open `NGUU-Viewer-<version>.dmg` and drag NGUU Viewer to Applications.
2. Open NGUU Viewer (notarized by Apple from 1.0.0: macOS only asks once whether to open an app downloaded from
   the internet; for earlier versions, click **Open Anyway** in System Settings › Privacy & Security). If it asks for Local Network access, allow it.
3. The **Connect to NGUU Host** dialog appears, with the steps listed:
   - **VPN profile:** paste the `nguu-vpn:…` text.
   - **Host address:** the host's public IP or DDNS name, as shown under Public address in the host window: the
     address only, without a `:port`. Leave it empty to use the profile's.
   - **UDP port:** the router's outside port, 51821 by default (if the router maps another outside port, that
     one; step 6 of the host's Setup guide shows it). Leave it empty to use the profile's.
   - **Name** (1.4.0 and later, optional): the host's name; **Jumphost** and **Jumphost UDP port** (optional): a
     jumphost, when NGUU Jump can reach it too (see section 11).
4. Click **Connect**. Next comes **Choose a PIN** (1.3.0 and later): type a 4-digit PIN of your choice twice; if
   this Mac can use Touch ID, you can tick **Also unlock with Touch ID**. Then click **Save**. Once connected, step 6
   in the host's Setup guide turns ✓ (with the viewer's name and where it connected from), the steps fold away and
   the summary reads "Set up: …".

The **?** button of this dialog (and of the Disconnected dialog) opens this guide.

**Several hosts (1.4.0 and later):** app menu › **Add Host…** adds another (paste its profile; each host makes its
own). With several saved, the **Hosts** window shows once it's unlocked: select one and click **Connect** (or
double-click it); each host connects in a window of its own, so several can be connected and used at once. **Edit…**
changes a host, **Remove…** removes it. **Window › Hosts** brings the window back at any time, and the **Window** menu
lists every open window. With one host saved it connects once unlocked (hold ⌥ while opening the app for the Hosts
window). The File and Terminal menus and **Connection Settings…** act on the host whose window is in front. One Mac connects
in one window at a time (its host serves one viewer, so two connections would cut each other off): keep its direct
address and jumphost in one saved host, not two. Going back to
1.3.0, it sees only the first host, and saving any change there (a remembered password, say) drops the others.

**The saved connection and the PIN (1.3.0 and later):** every host's profile, address and port are saved encrypted
on this Mac. Opening NGUU Viewer first shows **Unlock NGUU Viewer**: enter the PIN (it unlocks as soon as the 4th
digit is typed) or use Touch ID, and only then does it connect. Nothing saved is shown before it's unlocked.
- Each launch asks for it once, and then nothing asks again: from 1.4.0 **Reconnect** after a disconnect doesn't;
  from 1.6.0 a host's **Connection Settings…** (or **Edit…** in the Hosts window) doesn't either, and the app no
  longer quits when its last window closes (see "While using it"). While the app is open it doesn't lock again:
  lock this Mac when you leave it, or quit the app (app menu › **Quit NGUU Viewer**); with no window open for 15
  minutes it quits by itself.
- Only **Change PIN…** and turning **Use Touch ID to Unlock** on or off ask for the current PIN or Touch ID first
  (and, once, a host's settings or the Hosts window after another NGUU Viewer changed the PIN).
- As the settings now open without that, from 1.6.0 **Connection Settings…** no longer shows the saved profile (it
  holds the private key and token): its VPN profile field is empty, left empty it keeps the saved one, and a pasted
  one replaces it.
- Touch ID needs this Mac to have it: not with a MacBook's lid closed, or a Mac mini's Magic Keyboard with Touch ID
  disconnected; then enter the PIN. After fingerprints are added or removed, Touch ID no longer unlocks it: once you
  unlock with the PIN, NGUU asks whether to set Touch ID up again for the fingerprints enrolled now (**Set Up Again**,
  **Turn Off** or **Not Now**); if you didn't change them, turn it off.
- If someone typed a wrong PIN since the last unlock, it says how many times once it's unlocked; if it wasn't you,
  change the PIN.
- After 5 wrong PINs in a row, each try waits first (1, 5, 15, 60 minutes); 10 in a row erase every saved host,
  and you paste the profile again. Forgot the PIN? Click **Forgot PIN…**: it erases the saved connection, then paste
  the profile again (no copy left? make a new one with Add Viewer… on the host).
- The app menu has **Hosts…**, **Add Host…**, **Connection Settings…**, **Change PIN…** (after the current PIN or
  Touch ID), **Use Touch ID to Unlock** (on or off), **Forget Saved Passwords** (every host's) and **Forget All Saved
  Hosts…**.
- Versions before 1.3.0 kept the connection in plain text in `~/Library/Application Support/NGUU/viewer.json`. The
  first launch of the new version shows **Lock the saved connection**: click **Keep It…**, confirm it's you with
  Touch ID or this Mac's login password, and choose a PIN; or click **Set Up Again** and paste the profile again.
  Either way the old plain-text file is deleted. A Time Machine backup may still hold an old plain-text copy, though:
  to be thorough, make a new profile for this Mac with **Add Viewer…** on the host (paste it in Connection
  Settings…), then remove the old entry with **Remove Viewer…**.
- An older Intel Mac without a Secure Enclave (no T2 chip) can't use Touch ID, and its PIN way in has two parts only:
  the Keychain key and the PIN.
- The PIN is 4 digits, and NGUU keeps the limit on wrong tries. Someone who already has both the encrypted file and
  the key in the Keychain (that takes your Mac login password, or a program you let run as you), and can run a
  program on this Mac, could try all 10,000 PINs within minutes. That's the limit of a 4-digit PIN; a copy of the file
  alone (a backup, a disk image) opens nothing.
- On the Mac that Keychain key is in the login keychain, which Time Machine backs up (under the login password); with
  the Secure Enclave part next to it, a backup still opens nothing on another Mac.
- Putting back an older copy (restoring the file from a backup, say) is refused: a changed PIN or a forgotten
  password doesn't come back that way. If only the file was restored and not the Keychain with it, click **Forgot
  PIN…** and set it up again.
- A passing problem (the screen locked during the prompt, the Touch ID keyboard dropped out) only asks for the PIN; it
  doesn't turn Touch ID off.
- How it's encrypted: the contents with AES-256-GCM, under a key made from three parts: a random key in this Mac's
  Keychain (only NGUU Viewer may read it without asking), a key in this Mac's Secure Enclave (ML-KEM-768, which is
  quantum-resistant, from macOS 26), and a key derived from the PIN with PBKDF2-HMAC-SHA256 (600,000 rounds). The
  Touch ID way in is released by the Secure Enclave only after a fingerprint matches. So a copy of the file (a backup,
  a disk image) opens nothing, and neither does another device. Only symmetric cryptography and the hardware
  protect what's stored, never RSA or elliptic curves alone, so Shor's algorithm on a quantum computer has nothing to
  attack; Grover's algorithm at most halves AES-256 to 128 bits, which is still plenty.

While using it:
- **Every keyboard shortcut, ⌘Q included, goes to the remote Mac.** To quit, choose **Quit NGUU Viewer** from the
  app menu with the mouse.
- To change a host's settings, choose **Connection Settings…** from the app menu in its window, or **Edit…** in the
  Hosts window (from 1.6.0 without unlocking again). Once saved, that host's window reconnects with them; the other hosts carry on.
- When a connection drops, a panel on that host's window offers **Reconnect**, **Connection Settings…**, **Close**
  (closes that window) or **Save Diagnostics**. The other hosts carry on. From 1.6.0, with every host's window and
  the Hosts window closed, the app stays open with the saved hosts unlocked: click NGUU Viewer's Dock icon and the
  Hosts window (or a minimized host window) comes back, without the PIN or Touch ID. With no window open for 15
  minutes the app quits by itself, which locks them (while the Mac sleeps it can't: it quits on waking, or a Dock click
  asks for the PIN or Touch ID first); quitting it does too.
- The window's title is the host's name and the way it went this time: with a jumphost set, `direct,` or `via the
  jumphost`; with only one address, just that address.
- The window shows stats once a second (fps, bitrate, round trip and more). They're also saved to
  `~/Library/Logs/NGUU/`.
- **Help › NGUU User Guide** opens this guide in the browser (from 1.8.0 a page of the public site, with no GitHub
  sign-in).

**When the remote Mac is locked (NGUU Host and NGUU Viewer 0.7.0 or later):** macOS doesn't let screen-sharing apps
show its lock screen, so the picture is black while it's locked. The viewer shows a **The remote Mac is locked**
panel over it: type the remote Mac's login password and click **Unlock** (or press Return). NGUU Host wakes the
display, types the password into the lock screen and presses Return.
- When it unlocks, the panel goes away; a wrong password is reported in the panel, and you can try again.
- The password is typed only while macOS reports the remote Mac as locked: that's checked again before every
  character, and typing stops at once (without Return) if it gets unlocked meanwhile, for example with Touch ID at
  the Mac, so that the password doesn't end up in an app on the desktop (the lock state macOS reports can lag a moment
  behind an unlock at the Mac, so a character, or the select-all + delete NGUU uses to empty the
  field, could still get through at that very moment). Typing also stops if the viewer
  disconnects or its connection drops: while waiting, the viewer tells the host every quarter second that it's
  still there. The host starts typing only after hearing from it since the request, stops after 3 s without
  word, and presses Return only after hearing from it once the last character is typed; stopped this way, it
  clears what it had typed (when it can tell the password field has focus). Other keys and clicks from the viewer
  are held back while it types. After 3 wrong passwords in a row the next try waits 30 s (doubling, up to 5
  minutes; a successful unlock resets it). While the remote Mac is locked, what you copy on this Mac isn't sent to it, not even
  after the unlock: a password copied to paste into the panel doesn't end up on the remote Mac's clipboard. Copies
  made after the unlock sync as usual.
- The password goes to the host encrypted, through the built-in VPN, and is used once: the host doesn't keep it or
  log it. By default the viewer doesn't save it either.
- **Remembering it:** tick **Remember on this Mac (unlocks by itself next time)** when you type it, and once it has
  unlocked the remote Mac it goes into the encrypted storage above with that host (each host keeps its own). From
  1.4.0, the next time that remote Mac locks, the viewer unlocks it with the saved password at once (the panel says
  **Unlocking with the saved password…**): no button, and no PIN again (it was asked when the app opened). It's sent
  only while that host's window is in front and this Mac's screen is unlocked, awake and not on the screen saver, and
  its mouse or keyboard was used in the last minute: otherwise the panel says **The saved password unlocks it
  when this window is in front.** (with the window in front but nobody touching this Mac: **The saved password unlocks it
  once you're back at this Mac (move the mouse, or press Return to unlock it now).**), so the remote Mac isn't unlocked while you aren't looking (where someone next to it
  could see its desktop). Only when the saved password didn't unlock it does the password field show (Remember ticked:
  typing the new one replaces it), and it isn't sent by itself again (not after a reconnect either) until the app is opened again; the saved one
  isn't deleted for that (the lock screen can miss a correct one too). A lock you make yourself from that window (⌃⌘Q, or
  Lock Screen in the Apple menu) isn't undone behind you, also after a reconnect, until it has been unlocked: press
  Return (or click **Unlock**) to use the saved password. App menu › **Forget Saved Passwords** removes
  them all, and a host given a profile for another Mac drops its passwords.
- **Hide** puts the panel away; **File › Unlock Remote Mac…** brings it back.
- If the remote Mac shows the login window or another user's desktop (Fast User Switching, logged out), it can't
  be signed in from here; nor can NGUU Host type without its Accessibility permission. The panel says why.
- After a restart (especially with FileVault on), NGUU Host runs only once someone has logged in at the Mac, so
  the viewer can't connect until then.
- The iPhone and iPad web viewer shows the same unlock card (after **Hide**, tap "The Mac is locked. Tap to
  unlock." above the toolbar to bring it back). **Note:** its connection doesn't go through the built-in VPN (it's
  set up over HTTP). The password is encrypted on the way, but someone able to actively intercept your network
  could capture it, so use it only on your own network or through your own VPN. Safari may offer to save the
  password: choose Never for This Website (NGUU itself never keeps it).
- NGUU Host for Windows can't unlock yet (Windows lets only a system service work the lock screen).

## 7. Clipboard and files (NGUU Host and NGUU Viewer 0.5.0 or later)

**Clipboard sync:** text (also formatted text) and images copied on one Mac can be pasted with ⌘V on the other,
in both directions, automatically.
- What you copy on this Mac goes to the remote Mac **only while the viewer window is in front**. Something copied
  while you're in another app (a password copied from a password manager too) goes over when you come back to the
  viewer window; so does what's on the clipboard when you connect. Password-manager content is cleared from the
  other Mac's clipboard after 90 seconds, unless something else was copied there meanwhile.
- What you copy on the remote Mac arrives right away. If the viewer window isn't in front at that moment, it's put
  on this Mac's clipboard when you come back to the window (unless you copied something here meanwhile: this
  Mac's copy wins).
- **Files** copied in the Finder aren't synced: drag them instead (below). Content over 32 MB isn't synced (an image counts at its size as PNG). A
  large image takes a moment to arrive: after switching windows, wait briefly before pasting.
- Works alongside Universal Clipboard (both Macs on one Apple ID): content that just went over isn't sent back.
- To turn it off, untick **File › Sync Clipboard** (the choice is remembered); the remote Mac then stops sending
  its clipboard too.
- With several hosts connected (1.4.0 and later), they share this Mac's clipboard: what you copy on one remote Mac
  goes to another when you switch to its window. While the host window in front last is locked, what you copy on this
  Mac (also in another app meanwhile, or just before going to that window) goes to none of them (it may be that Mac's
  password), not even after its unlock or a switch to another host's window, which then says **Your clipboard wasn't
  sent here**: copy it again. (What was on the clipboard before it locked, while connected, still goes when the saved
  password unlocks it: nothing was pasted.) A host in the background whose Mac locked itself doesn't hold the others' clipboard back.
- A future macOS may ask before an app reads the clipboard (Apple has announced this privacy protection). If either
  Mac asks whether NGUU Host or NGUU Viewer may paste from other apps, choose to always allow it; otherwise sync
  keeps asking or doesn't work.

**Send files to the remote Mac:** drag files or folders from the Finder onto the picture in the viewer window, or
choose them with **File › Send Files to Remote…**. They're saved in the remote Mac's Downloads folder
(`~/Downloads`). A name that's taken gets a number ("name 2"); nothing is overwritten. While files move, a
progress bar shows at the top, right after the stats line (the one ending `[VideoToolbox]`): ↑ sending, ↓ receiving,
with the file, how much is done of how much, and the speed (for example `↑ report.pdf (+3) 45% of 100 MB · 12.3 MB/s`,
where `+3` is the files still queued; the bar covers the whole batch, or each file when downloading from a Mac host
older than 1.4.0 or a Windows host). In a narrow window it goes under
the stats line. The result shows at the bottom left when it's done.

**Download files from the remote Mac:** **File › Download from Remote…** opens a list of the remote Mac's files.
Browse with the Home, Desktop, Documents and Downloads buttons or by typing a path (for example `~/Documents`),
select files or folders and click **Download**, or double-click a file. Double-clicking a folder (or Return or
⌘↓ on it) opens it, ⌘↑ goes up, ⌘W closes the window. They're saved in this Mac's Downloads folder; then
**Show in Finder** shows them.

**Good to know:**
- **File › Cancel Transfers** stops everything that's moving, right away. Unfinished files are deleted; finished
  ones stay (an upload that's fully sent and only waiting for the other Mac's confirmation completes).
- Transfers slow down by themselves to keep the picture smooth, so a big file may not use the full bandwidth.
- Symbolic links inside a folder (or an app) that point inside it are recreated, so apps can be sent and
  downloaded as they are; links whose path leaves the folder (absolute, or climbing out with `..`) aren't sent (the result lists them). Empty folders are
  created. An interrupted transfer starts again from the beginning (no resume). At most 100,000 files at a time;
  for a remote folder with over 20,000 items the list shows the first 20,000 by name.
- If the receiving Mac doesn't have enough free disk space (keeping 64 MB), a file is refused before it's sent,
  with the reason.
- Files and folders downloaded from the remote Mac are marked like browser downloads, so macOS checks an app or
  script in them the first time it's opened.
- The first time NGUU Host writes to the remote Mac's Downloads folder, or you browse its Desktop, Documents or
  Downloads, the remote Mac may ask "NGUU Host would like to access files in your … folder": click **Allow** in
  the picture. (NGUU Viewer may ask once on this Mac when it first saves a download.) After a host update it may
  ask again.
- Items dragged straight out of Photos or Mail can't be sent: save them as files first. Finder tags and other
  extended attributes aren't transferred.
- The Download from Remote window counts as the viewer window being in front (so a path copied on the remote Mac
  can be pasted into it).
- The iPhone and iPad app syncs the clipboard (text and images) but doesn't transfer files; the web page does neither.

## 8. Terminal (NGUU Host and NGUU Viewer 0.10.0 or later, Mac host)

**Terminal › New Terminal Window** opens a window with a shell on the remote Mac: the logged-in user's login shell
(zsh, for example), starting in the home folder, as when you open the Terminal app there. While a Terminal window is
in front, ⌘N opens another one.
- What you type in that window goes straight into the remote shell, without going through the picture: no video
  delay or blur. Input methods (Chinese, …), copy (⌘C), paste (⌘V) and Select All (⌘A) work as in Terminal; ⌘W
  closes the window.
- You can have several Terminal windows open (up to 8 per connection). Resizing a window resizes programs like vim
  and top too.
- `exit` closes the window when the shell ends normally; if it ends with an error status the window stays and says
  so. Closing a window ends its shell and the background jobs started from it (as in Terminal, a program detached
  with `nohup` or `disown`, or one that ignores the hangup itself, keeps running). When the connection drops, every
  terminal ends: its window shows [Disconnected from the remote Mac] and the viewer offers to reconnect; reconnecting
  or quitting closes the Terminal windows. Closing the picture's window closes the Terminal windows too.
- A command that prints a lot (`cat` of a big file) goes at the pace the viewer shows it, so the picture doesn't
  slow down and ⌃C stops it right away. A long paste goes in at the pace the program reads it, without losing any of
  it; ⌃C during the paste interrupts the program and drops the part not typed yet (a program that reads ⌃C as a
  key, such as vim, gets the key, and the whole paste).
- As in Terminal's default settings, ⌥ types special characters (⌥e for an accent), not Meta.
- The terminal runs as the remote Mac's logged-in user, with what that user may do in Terminal. The first time the
  terminal reaches into Desktop, Documents, Downloads and the like, the remote Mac may ask "NGUU Host would like to
  access …": click **Allow** in the picture. Programs in the terminal that control other apps (`osascript`, say) or
  use the camera or microphone ask the same way; other requests, such as Contacts or Photos, may be refused without
  asking.
- The Terminal line of the remote host window's Session section shows how many terminals are open. The host's log
  records only that a terminal opened or ended, never what was typed or shown.
- No new terminal opens while the remote Mac is locked: the menu says to unlock it first (**File › Unlock Remote
  Mac…**, see section 6). Terminals already open carry on when it locks.
- To keep viewers from opening terminals, start NGUU Host from the command line with `--no-terminal`.
- A ⌘-click on a web or mail link in the output (http, https, mailto) opens it on this Mac; a file path names a
  file on the remote Mac and isn't opened here.
- The iPhone and iPad (app and web page) have no terminal. Connected to NGUU Host for Windows or a host before
  0.10.0, the Mac viewer's menu says why it can't open one.

## 9. A Windows PC as the host (NGUU Host for Windows, 0.6.0 and later)

NGUU Host also comes for Windows 10 and 11 and works like the Mac host: the same built-in VPN, profiles and ports,
NGUU Viewer on the Mac and the iPhone page connect to it, and clipboard sync and file transfer work the same.

1. Download `NGUU-Host-<version>-Windows-x64.exe` from the release page (`-arm64.exe` for Windows on ARM PCs),
   open it and follow the prompts. It installs for the current user, without an administrator password; Windows
   asks once whether to allow changes, to add the firewall rule: click **Yes**. Windows may say it protected your
   PC (the program isn't signed): click **More info › Run anyway**.
2. It then starts when you sign in, with an icon in the notification area. Double-click the icon (or right-click ›
   Open NGUU Host) to open its window in the browser. The window opens only on this PC; its address carries a
   secret that changes each time NGUU Host starts.
3. The window has the Mac host's parts: the setup guide at the top; under Network choose the adapter your router
   forwards to (for example "Ethernet") and the UDP port, and click **Apply**; under Public address choose the
   detected address (or type a DDNS name) and click **Save**; then **Add Viewer…** and paste the profile into NGUU
   Viewer on the Mac. The router's port forward is as in section 4.
4. Keyboard: the Mac's ⌘ acts as Ctrl by default (⌘C copies, ⌘V pastes), ⌥ as Alt. To make ⌘ the Windows key,
   change it under **This PC** in the window; with several monitors, choose the one to show there too.
5. Received files are saved in Windows' Downloads folder, marked as coming from the internet (Office opens them in
   Protected View). Characters Windows doesn't allow in names (`\ : * ? " < > |`) become `_`.
6. Update: open the new version's exe and confirm; settings, profiles and the start-at-sign-in choice are kept.
   It can be done remotely through NGUU (drop the exe onto the viewer window to upload it to the PC's Downloads,
   then open it; uploads are marked as coming from the internet, so Windows may say it protected your PC: click
   **More info › Run anyway**): the connection drops for a few seconds while NGUU Host restarts, then connect
   again. An update shows no administrator prompt. If the first install didn't add the firewall rule, the
   update asks afterwards whether to add it now: click **No** when working remotely (the administrator prompt
   would appear on the secure desktop, which can't be seen remotely). 64-bit Windows 10 or 11 is needed.
7. Uninstall: Settings › Apps › NGUU Host › Uninstall. Windows asks once for administrator approval, to remove the
   firewall rule, so do it at the PC. You can keep the settings: profiles keep working after installing again.

**Windows limits:**
- The secure desktop (UAC prompts, the lock and sign-in screens) can't be seen or controlled by a normal program;
  the picture stays on the last frame meanwhile, and the window says so. Programs running as administrator can't
  be controlled either, unless NGUU Host runs as administrator too.
- One monitor at a time (chosen under This PC in the window). Monitors larger than 4096×2304 (5K, 5120×1440) are
  beyond Windows' H.264 encoder and use the fallback encoder.
- Video uses Windows' own H.264 encoder; when it isn't available (for example Windows N editions without the Media
  Feature Pack) a fallback that needs a faster connection is used. It's uncompressed, and a picture over about
  1.3 megapixels is sent scaled down (1920×1080 becomes 1520×854).
- One Windows user at a time (with fast user switching, a second user's NGUU Host finds the ports taken).
- NGUU Host runs once you're signed in: a sleeping PC can't be reached (set sleep to Never under Settings › System
  › Power), and after Windows Update restarts the PC, someone has to sign in (or set up automatic sign-in) before
  viewers can connect again.

## 10. iPhone and iPad

There are two ways: **NGUU Viewer for iPhone** (an app, 0.9.0 and later; recommended) and the **web page** (no app
to install).

**NGUU Viewer for iPhone (the app):** on the App Store from 1.8.0 (1.0.0 to 1.7.0 were installed only through
TestFlight's internal testing). It connects
through the built-in VPN, like the Mac viewer, so it's safe from
any network (5G, Wi-Fi elsewhere); the iPhone doesn't need to be on the host's network. For iPhone and iPad (iOS 17
or later).
1. **Install:** on the iPhone or iPad, open [NGUU on the App Store](https://apps.apple.com/app/id6843910880) and tap Get. The App Store brings new
   versions. If it was installed with TestFlight before, installing it from the App Store replaces the TestFlight
   build and keeps the saved hosts and the PIN.
2. **Profile:** in the host window, click **Add Viewer…** to make a profile for this iPhone. Don't share one with
   the Mac viewer: two devices using the same profile at once push each other off. Send it privately, for example
   by AirDrop, or copy it on a Mac signed in to the same Apple ID and paste it on the iPhone (Universal Clipboard).
3. **Connect:** open NGUU and, on **Add a Host**, tap **Paste**. The address and port are filled in from the
   profile; when a jumphost can reach the host too, enter its address and port under **Jumphost (optional)** (the
   direct address is always tried first). **Name** gives the host a name. Then tap **Connect**, and the first time,
   on **Choose a PIN**, type a 4-digit PIN twice (you can turn on **Also unlock with Face ID**). The hosts are saved
   encrypted on this iPhone, their keys only in this device's Keychain: never in iCloud, and not restored onto
   another device from a backup. Opening the app first shows **NGUU is locked**: Face ID is asked for at once, or
   type the PIN on the keypad, and only then does it connect; back after 15 minutes or more in the background (a
   minute before 1.6.0), it's locked again (while it's in the background, the app switcher shows a lock, not the remote screen). From 1.4.0 it
   keeps several hosts: with one it connects once unlocked, with several the **Hosts** list shows: tap one to connect
   (one at a time), ⓘ for its settings, **+** to add one. While it connects, or after a disconnect (⏻ at the end of
   the toolbar), **Hosts** goes back to the list; its **Lock** section turns **Unlock with Face ID** on or off (after
   the PIN or Face ID) and has **Change PIN…** and **Forget Saved Passwords**, and **Forget All Saved Hosts** removes
   every saved host. On the lock card, **Remember on this iPhone (unlocks by itself next time)** keeps the remote
   Mac's password: at the next lock, with the app in front, it's sent by itself, and the field shows only if that
   didn't unlock it; a lock you make from the app isn't undone by itself (also after switching apps and back): tap
   **Unlock** to use the saved one. The PIN rules (waits after 5 wrong ones, erased after 10,
   **Forgot PIN?**) are the Mac's: see section 6. A connection saved before 1.3.0: on the first launch tap **Keep
   It** (confirmed with Face ID or the iPhone's passcode) or **Set Up Again**.
4. The first time it connects to a host on the local network, iOS may ask whether NGUU may find devices on it:
   allow it.
5. **The picture (1.1.0 and later):** by default it fills the whole screen (**Fill** in the toolbar): the remote
   screen's full height takes the screen's full height, so a portrait iPhone shows no black bands above and below.
   Slide two fingers sideways to see what's to the left and right (it glides on a little after you let go; a touch
   stops it, and that touch doesn't click on the Mac).
   - In trackpad mode, moving the pointer to the screen's edge moves the picture along too.
   - In touch mode, dragging something to the screen's edge and holding it there scrolls the picture on that way, so
     you can drag to parts of the remote screen that aren't in view.
   - In portrait, the Dynamic Island (or the notch) and the rounded corners cover a thin strip at the top of the
     picture (the remote menu bar). In trackpad mode, moving the pointer up into the menu bar (zoomed in too) slides the
     picture down below the Dynamic Island; moving it back down slides the picture back. Touch mode doesn't slide it
     down: to tap a menu that's covered, switch to trackpad mode or **Fit** first.
   - With the keyboard up, the picture gets smaller and still shows the remote screen's full height; it's back to
     full size when the keyboard goes away.
   - To see the whole remote screen at once, tap **Fill** in the toolbar to switch to **Fit** (tap again to switch
     back); the app remembers the choice. Zoomed in, tapping it first zooms back out.
   - In landscape, Fill also takes the full height; the iPhone's screen is wider than the remote screen, so there are
     still black bands left and right.
6. **Controls:** as on the web page (below), except that while the picture is clearly wider than the screen, a
   two-finger slide sideways moves the picture instead of scrolling the Mac sideways; to scroll sideways, switch to
   **Fit** first (without zooming in). When the filled picture would be at most 10% wider than the screen (a 16:10
   remote screen on an 11-inch iPad in landscape, for example), Fill shows all of it (with thin bands above and below), and a
   two-finger slide sideways scrolls. Plus:
   - A hardware keyboard (iPad Magic Keyboard, Bluetooth keyboard) types on the Mac as it is, ⌘-shortcuts too
     (except those iOS keeps, such as ⌘Tab and ⌘Space); a held key repeats.
   - An iPad's trackpad or mouse points, clicks, right-clicks and scrolls directly; while the picture is wider than
     the screen, the pointer at the screen's edge moves the picture along, and while it's clearly wider, the trackpad's
     sideways scrolling moves it too.
7. **Locked Mac:** when the remote Mac is locked, the app shows a password card; enter the password to unlock it.
   It goes through the built-in VPN, as from the Mac viewer.
8. **Clipboard:** text and images copied on the Mac arrive on the iPhone. Something copied on the iPhone goes to
   the Mac when you come back to NGUU.
   - For that direction, iOS asks each time whether NGUU may paste; Settings › NGUU › Paste from Other Apps ›
     Allow stops it asking.
   - What's copied on the iPhone while the remote Mac is locked isn't sent: it may be the lock screen password.
   - To turn sync off, untick **Sync Clipboard** in the connection settings.
   - The app doesn't transfer files yet; use the Mac viewer for that.
9. **Switching apps:** the iPhone doesn't auto-lock during a session. When you switch to another app or lock the
   iPhone yourself, iOS pauses NGUU and the connection ends; it reconnects by itself when you come back. Moving
   between Wi-Fi and cellular, it tries to keep the session.

**The web page:**
1. In the host window, click **Copy Link** on the iPhone / iPad line, send the link to the iPhone and open it in
   Safari. **The link contains the access token:** like a profile, send it privately (for example, AirDrop), not
   by email or chat.
2. From 1.3.0 the web page keeps no token: open it with the link (token included) each time, or paste the token on
   the page (after a reload too); once it's open, the token is taken out of the address bar. Share › Add to Home
   Screen still works, but opened from there it asks for the token too. To keep the connection, with a PIN or Face
   ID, use the app above.
3. Controls: trackpad mode is the default. Slide one finger to move the pointer and tap to click. A two-finger
   tap is a right-click, a two-finger slide scrolls, and pinching zooms. The toolbar has the keyboard (Chinese
   and other text type directly), sticky ⌘ ⌥ ⌃ ⇧, esc, tab, arrows and a mode switch.

**Limit:** Safari can't use NGUU's built-in VPN. With one adapter chosen under Interface, the host serves the page
only on that adapter's address, so the iPhone must be on that adapter's network. With **All interfaces**, the
iPhone can also reach it through its own VPN (for example, Tailscale).

## 11. A jumphost (NGUU Jump, 0.8.0 and later)

When a host can't be reached from outside directly (no public address, no port forward to it on its router, or a
network without internet access), run NGUU Jump on a machine the viewers can reach and that can reach the host
itself, and it forwards for them. The host never connects to the jumphost; the jumphost only has to reach it (on the
same LAN, for example).

- NGUU Jump runs on 64-bit Linux (x86-64 or ARM64, e.g. a Raspberry Pi with a 64-bit OS; the
  `NGUU-Jump-<version>-Linux-x64.tar.gz` / `-Linux-arm64.tar.gz` archives on the release page). It needs no
  installation and is set up with one config file. It doesn't share its own screen. The macOS and Windows versions
  were retired in 1.7.0 (the last was 1.6.0): one already running keeps working but gets no more updates. Moving to
  Linux, copy `nguu-jump.json` over, but change `"listen"` (if set) to the new machine's address and any `"target"`
  given as a `.local` name or a computer name only Windows knows to an IP address (they don't resolve on Linux), then run `--check`. Remove the
  old machine's startup entry: on macOS, `launchctl unload ~/Library/LaunchAgents/com.nguu.jump.plist`, then delete
  that file; on Windows, run `uninstall-task.cmd` from the 1.6.0 archive as administrator. Point the router's
  `vpnPort` forward at the new machine (step 3 below); if the jumphost's address changes, change each host's **Public
  address** and the jumphost in each viewer too (step 4).
- The Mac viewer's connection (the built-in VPN) is **relayed as it is**: the encryption runs end to end between
  viewer and host, and the jumphost holds no keys. It can't see or change the screen, keys or passwords.
- The iPhone/iPad page can go through it too (optional): the jumphost forwards the page and sends its video
  through one of its own UDP ports. The page is plain HTTP plus the token, without the VPN, as without a jumphost,
  and on this path the jumphost sees the token, so use only a jumphost and networks you trust. By default only
  private networks and the jumphost itself may open it (and Tailscale when the jumphost is on it; see
  `webAllowFrom`).

Setup:

1. Unpack the archive for the jumphost's architecture (x64: ordinary PCs and servers; arm64: e.g. a Raspberry Pi
   with a 64-bit OS) into a folder on it (`nguu-jump.service` uses `/opt/nguu-jump`:
   `sudo mkdir -p /opt/nguu-jump && sudo tar -xzf NGUU-Jump-<version>-Linux-<x64 or arm64>.tar.gz -C /opt/nguu-jump --strip-components=1`),
   then `cd /opt/nguu-jump && sudo cp nguu-jump.example.json nguu-jump.json` and edit `nguu-jump.json` (e.g.
   `sudo nano nguu-jump.json`). Add one entry per host: `"target"` is the
   address the jumphost reaches it at (its LAN IP), and `"vpnPort"` a UDP port on the jumphost for it (a
   different one for each). For the iPhone page, add `"webPort"` (TCP) and `"mediaPort"` (UDP).
2. `./nguu-jump --check` checks the config, shows each forward and tries each host's web port. Then run
   `./nguu-jump`. To run it at startup, use the systemd template `nguu-jump.service` in the archive; README.txt there
   has the steps.
3. If the Mac viewer comes from the internet, forward each `vpnPort` (UDP) to the jumphost on its network's
   router. With a firewall on the jumphost itself (ufw, firewalld, …), allow those ports there too (e.g.
   `sudo ufw allow 51831/udp`; for the iPhone page also `webPort` (TCP) and `mediaPort` (UDP)). The iPhone page's ports (`webPort`, `mediaPort`) normally stay off the internet: by default only private
   networks (and Tailscale) and the jumphost itself may open the page. On a jumphost with several addresses, set
   `"listen"` in the config to the one viewers connect to.
4. On each host's NGUU Host: under **Network**, pick the interface the jumphost reaches (or All), set **Public
   address** to "jumphost address:vpnPort" (e.g. `203.0.113.7:51831`), tick **Viewers come through a jumphost
   (NGUU Jump)** (so the host doesn't call that address a stale public IP, and the setup guide doesn't ask for a
   port forward on this host's router), save, then **Add Viewer…**: new profiles
   point at the jumphost. Viewers you already set up keep their profile; enter the jumphost in that host's settings
   in the viewer (see below).
   **Both direct and through the jumphost (1.4.0 and later):** when the host can be reached directly and through the
   jumphost (directly at home, say, and through the jumphost when that doesn't work), enter the direct address in
   that host's **Host address** / **UDP port** in the viewer, and the jumphost's address and the `vpnPort` it gives
   this host in **Jumphost** / **Jumphost UDP port** (iPhone app: **Jumphost (optional)**). The viewer always tries
   the direct address first (about 5 seconds), then the jumphost, then the two by turns until one answers (about 25
   seconds in all, then it reports the failure); each Reconnect starts with the direct one again. The Mac window's title says whether it went `direct,` or `via the
   jumphost`. Then keep the direct **Public address** on the host and leave **Viewers come through a jumphost**
   unticked (that setting only changes the host's hints; connections through the jumphost work either way); the
   router forwards the UDP port to the host as usual, and the jumphost is set up as above. Reachable only through the
   jumphost: enter the jumphost's address and port in Host address / UDP port and leave the jumphost empty (as in
   1.3.0); when the host is set up for a jumphost, the profile's address is the jumphost, so leave them all empty.
5. iPhone: **Copy Link** in the host's window, and replace "host address:47801" in the link with "jumphost
   address:webPort".

Give `"target"` as an IP address (NGUU Jump doesn't resolve `.local` names). After changing the config, restart
NGUU Jump; a restart ends an iPhone page session (Retry starts a new one), while the Mac viewer's connection carries
on. The systemd template runs it with `--keep-trying`: a config mistake or a port in use is tried again every 10 s,
so fixing the file is enough.

The jumphost's log notes each new sender (`new sender`) and each page session, which shows whether a viewer
reached it. The host's window shows the jumphost's address as the viewer's source.

## 12. The host window

| Section | Shows |
|---|---|
| Setup guide | The setup steps and their state (section 2) |
| Status | VPN state (adapter, port, number of viewers, warnings), Screen Recording, remote input, the iPhone link |
| Network | Adapter, port and public address (section 3) |
| Session | The connected viewer, where it connects from, for how long, the video stats, clipboard and file transfer (Transfers), and how many terminals are open (Terminal) |
| Viewers | Each viewer's last handshake, address and traffic; **refused handshakes** and why; Add and Remove Viewer |
| Log | Recent log lines (the full log is `~/Library/Logs/NGUU/host.log`) |

Closing the window keeps NGUU Host serving from the menu bar. After you Quit it, viewers can't connect until
NGUU Host is opened again or you log in again.

## 13. When a viewer can't connect

Read the viewer's message first, then look at the host window's **Setup guide** and **Viewers** section.

**The viewer says "The VPN couldn't reach the host (tried address:port)"**

Check in this order:
1. **Is the host running, awake and logged in?** The NGUU Host icon should be in its menu bar (see step 4 in
   section 2).
2. **Does the host's Viewers section show "Refused …"?** Then the network path works and the profile is the
   problem; see the table below.
3. **Does the host show 0 viewers** (the status says "none can connect yet")? The profile was removed, or made
   for another host. Make a new one with Add Viewer….
4. **Is the address right?** The viewer's Host address should match the IP detected under Public address in the
   host window (or your DDNS name). A ⚠ on step 3 means the public IP changed.
5. **The port forward.** The router must forward the UDP port to the internal IP shown in step 5, using the
   host's UDP port.
6. **Provider NAT or double NAT:** see section 4.
7. **Does the controlling Mac's network block UDP?** Some office networks only allow traffic through a proxy.
   Try a phone's 5G hotspot.

**Why the host refused a handshake ("Refused …" under Viewers)**

| Shown | Means | What to do |
|---|---|---|
| no viewer has this key | That profile was removed, or never added | Make a new profile with Add Viewer… |
| refused as a replay | The handshake is older than one already accepted for that viewer: usually the same profile on two Macs with this one's clock behind, or a duplicated or too frequent handshake | Give each Mac its own profile; fix the clock |
| Also refused: … for other WireGuard keys | A profile made for another host (or before the host's key was replaced), or internet scanners trying the port | If the address in brackets is your viewer's, give it a new profile; otherwise it's scanners, which are harmless |

Apart from that clock case, two Macs sharing one profile just knock each other off, and nothing is listed as
refused. So give each Mac its own profile.

**Other problems**

| Symptom | What to do |
|---|---|
| The viewer says "couldn't be resolved" | The DDNS name doesn't resolve. Check that DDNS is updating, or enter the public IP instead |
| Black screen, or Status says "Screen Recording permission missing" | Turn on Screen Recording, then click Restart NGUU Host |
| Mouse and keyboard do nothing, "Accessibility permission missing" | Turn on Accessibility (no restart needed) |
| Status says "UDP … is in use by another program" | Pick another port and Apply. Change the router's forward and each viewer's port too |
| It stopped working after a host update (the first update to 1.0.0, or earlier versions) | Grant Screen Recording and Accessibility again, then click Restart NGUU Host |
| This Mac's network gets slow or drops while NGUU Viewer is open | See below (from 1.2.0, diagnostics are one click) |
| A device was lost | Remove its profile with Remove Viewer…. To lock it out completely, also replace the token: delete the token file (Mac: `~/Library/Application Support/NGUU/token`; Windows: `%APPDATA%\NGUU\token`), restart the host (Mac: Restart NGUU Host in the host window; Windows: quit it and open it again), which makes a new token, then give the other devices new profiles |

**This Mac's network gets slow or drops while NGUU Viewer is open (1.2.0 and later)**

NGUU Viewer's VPN runs inside the app: it creates no network interface and doesn't change this Mac's routes or DNS.
The usual causes are the video and file transfers filling the office link (video takes up to about 8 Mbit/s, file
transfers more), or another VPN or proxy on this Mac (a company VPN, Shadowrocket, Tailscale, …) and NGUU's connection
getting in each other's way.

When it happens, while NGUU Viewer is still open:

1. Choose **Help › Save Diagnostics** (if the connection has already dropped and its dialog is showing, click **Save
   Diagnostics** in that dialog). After about 15 to 35 seconds (longer on a bad network),
   `NGUU-Viewer-Diagnostics-<date-time>.zip` is in your Downloads folder, selected in the Finder. The first time, macOS
   may ask whether NGUU Viewer may find devices on your local network: allow it, then choose **Save Diagnostics**
   once more (the first save's router check fails). If NGUU Viewer doesn't respond, save from Terminal with the
   command in step 3.
2. Things to try yourself: if files are being sent, choose **File › Cancel Transfers** and see whether the network
   recovers; then turn other VPN or proxy apps off one at a time for a moment (NGUU Viewer stays open) to see which one
   clashes with NGUU.
3. Quit NGUU Viewer and see whether the network recovers. Once it has, run this in Terminal for a second zip to compare:

   ```sh
   "/Applications/NGUU Viewer.app/Contents/MacOS/nguu-viewer" --save-diagnostics ~/Downloads
   ```
4. Send the zips privately to whoever maintains NGUU, with what exactly wasn't working (web pages wouldn't load,
   everything was slow, or devices on the local network couldn't be reached), which VPN or proxy apps were running,
   and what step 2 showed.

The zip holds the viewer's log (which records the address it connects to), its connection settings without the private
key, token or passwords (saved from Terminal while the vault is locked: only how they're saved), the connection's state,
and this Mac's interfaces, routes, DNS, proxies, VPN configurations, the traffic per app and per interface at that
moment, and a few connectivity checks: the router, the internet by IP (once more straight out of each network
interface, past other VPN apps' tunnels), DNS, a web page. It holds no passwords, keys or tokens, but it does show this
Mac's network settings and IP addresses, so send it privately.

The viewer's log is always at `~/Library/Logs/NGUU/viewer.log` (in the Finder, **Go › Go to Folder…** and
`~/Library/Logs/NGUU`; past 5 MB, the older part moves to `viewer.1.log`). Each launch and each new day add a line with
the date, and each line starts with the time of day; lines starting `network:` record each change of this Mac's
network, and lines starting `session:` how much went through the tunnel each minute during a session (usually a few
Mbit/s while watching the screen). A first look of your own: Activity Monitor › Network, sorted by Rcvd Bytes, shows
whether NGUU Viewer is taking most of the traffic.

## 14. Update and uninstall

- **Updates (from 1.5.0):** the Mac viewer (app menu › **Check for Updates…**), the Mac host (the window's **Updates**
  row), the Windows host (the window's **Updates** section) and NGUU Jump (`--update`) look for a newer version in the
  public GitHub releases ([leesandao/nguu-app](https://github.com/leesandao/nguu-app/releases)), ask, then download,
  check and install it themselves. From 1.8.0 they need no GitHub token; 1.5.0 to 1.7.0 still check with the token
  entered in each and update to 1.8.0 the same way. Install 1.5.0 itself by hand once.
- **Update by hand:** install the new pkg or dmg over the old one. From 1.0.0, host updates keep the two permissions
  (updating from 0.10.0 or earlier to 1.0.0 asks for them once more). The viewer keeps its settings.
- **Uninstall the host:** in Terminal, run:
  ```sh
  launchctl bootout gui/$(id -u)/com.nguu.host
  rm ~/Library/LaunchAgents/com.nguu.host.plist
  sudo rm -rf /Applications/NGUUHost.app
  sudo pkgutil --forget com.nguu.host.pkg
  ```
  Settings are in `~/Library/Application Support/NGUU/` and logs in `~/Library/Logs/NGUU/`; delete them too if
  you don't need them.
- **Uninstall the viewer:** move NGUU Viewer from Applications to the Trash. Its saved connection is in
  `~/Library/Application Support/NGUU/viewer-vault.json` (encrypted; before 1.3.0, `viewer.json` in plain text): to
  remove it with its Keychain key, choose **Forget All Saved Hosts…** in the app menu first. Its logs and stats are
  in `~/Library/Logs/NGUU/`.
- **iPhone / iPad app:** the App Store updates it (with Settings › App Store › App Updates on, by itself). Deleting the app deletes the encrypted saved hosts;
  the key left in the Keychain opens nothing by itself (to remove it too, tap **Forget All Saved Hosts** in the
  Hosts list first).

## 15. Privacy and security

- The Mac viewer's screen, mouse, keyboard, clipboard, files and terminals travel through the built-in WireGuard
  tunnel, not through any third-party server. The host's log records only the kind and size of clipboard content,
  never the content itself, and only that a terminal opened or ended; no new terminal opens while the remote Mac is
  locked. A password for unlocking from the Mac viewer travels the same way and is never logged; it's kept only
  if you tick Remember, and then encrypted (from the web viewer it doesn't go through the tunnel: see section 6).
  From 1.3.0 both viewers keep the saved connection and passwords encrypted, opened with the PIN, Touch ID or Face
  ID (how: section 6). The iPhone and iPad app uses the tunnel for everything too. The iPhone and iPad web viewer
  doesn't use the tunnel (plain HTTP with the access token), and from 1.3.0 keeps no token (the link or a paste each
  visit): use it
  only on your own network or through your own VPN.
- If another VPN app's DNS answers the host's or jumphost's name with a fake address (Shadowrocket and the like), or
  the system finds no usable address for it (other than "no such name"), the iPhone app asks public DNS servers
  (AliDNS, DNSPod, Cloudflare, Google) for that name, through the Wi-Fi or cellular network.
- To detect its public IP, NGUU Host sends a tiny request to Cloudflare's and Google's STUN servers every 10
  minutes, as video-call apps do.
- Checking for updates contacts GitHub (api.github.com and GitHub's download addresses), which sees your IP address:
  the Mac viewer, the Mac host and the Windows host every 12 hours while automatic checks are on, or when you check;
  NGUU Jump only when you run `--check-update` or `--update`. From 1.8.0 the check carries no token or account
  details. The iPhone app doesn't check for updates itself: the App Store does that.
- The full privacy policy: [NGUU privacy policy](https://leesandao.github.io/nguu-app/privacy.html).
- **Save Diagnostics** is the only time the Mac viewer runs connectivity checks: a ping to the router, a ping to
  1.1.1.1 (Cloudflare), a DNS lookup of apple.com through the system, and a fetch of https://www.apple.com; the ping to
  1.1.1.1 and the fetch are repeated once straight out of each network interface with a router.
- Treat a profile like a password.
