---
title: NGUU Viewer 使用指南 / Viewer Guide
---

# NGUU Viewer 使用指南：需要输入哪些信息

**中文** · [English](#nguu-viewer-guide-what-to-enter)

这份指南只讲控制端（NGUU Viewer）：连接时要输入什么，每一项从哪里找，填错时会看到什么提示。适用于 1.0.0 及以后的版本；1.3.0 起保存的连接用 PIN（和 Touch ID / 面容 ID）锁住，打开 Viewer 先解锁才连接；1.4.0 起可以保存多台 Host（Mac 上每台一个窗口，可以同时连接），每台可以同时设置直连地址和跳板机。安装 Host、设置网络和路由器，见[使用指南](user-guide.md)。

## 1. 一览

| 要输入的 | 什么时候 | 从哪里来 | 示例 |
|---|---|---|---|
| **VPN profile** | 第一次连接时（每台控制设备一份） | Host 窗口 › Viewers › **Add Viewer…** › **Copy Profile** | `nguu-vpn:eyJ…`（很长的一行） |
| **Host address** | 一般不用填：留空就用 profile 里的地址 | Host 窗口的 **Network (built-in VPN)** 区（Windows 版叫 Network）› **Public address** | `203.0.113.25` 或 `home.example.com` |
| **UDP port** | 一般不用填：留空就用 profile 里的端口 | Host 窗口的 **Network (built-in VPN)** 区 › **UDP port**（默认 51821）；路由器把别的外部端口转发过来时，用那个外部端口 | `51821` |
| **Name**（1.4.0 起） | 可选：Host 列表和窗口标题里显示的名字；留空就用地址 | 自己起 | `Office Mac` |
| **Jumphost**（跳板机，1.4.0 起） | 可选：这台 Host 也连着 NGUU Jump 时；直连地址总是先试，连不上才用它 | 跳板机的地址，和它给这台 Host 的端口（`nguu-jump --add-host` 打印的 Address） | `198.51.100.4`、`51831` |
| **4 位 PIN**（1.3.0 起） | 第一次保存时设定；之后每次打开 Viewer 时输入，或者用 Touch ID / 面容 ID | 自己选 | — |
| 远端 Mac 的登录密码 | 只在远端 Mac 锁屏时；勾选记住后，以后锁屏时自动发送（1.4.0 起） | 远端 Mac 上当前登录用户的密码 | — |
| 远端文件夹路径 | 可选，从远端下载文件时 | 远端 Mac 上的路径 | `~/Documents` |
| 访问令牌 | 只有 iPhone 网页版要，而且通常已经在链接里 | Host 窗口 › **Copy Link** | — |

**不需要输入的**：用户名、账号、本机的 IP 地址。Mac Viewer 和 iPhone App 的访问令牌已经在 profile 里，不用另外输入。控制端这边也不用设置路由器。

## 2. 先在 Host 上生成 profile

每台控制设备（每台 Mac、每台 iPhone / iPad）都要有自己的 profile。

1. 在被控 Mac 上打开 NGUU Host 窗口，在 **Viewers** 区点 **Add Viewer…**。Windows 版 Host 在它的浏览器窗口里，操作一样，只是地址一栏叫 **This PC's public address**。
2. **Name**：给这台控制设备起个名字，例如 `office-mac`、`my-iphone`，只用来在 Host 窗口里区分设备。
3. **This Mac's public address**：已经填好 Host 检测到的公网 IP，或者你保存的 DDNS 域名；路由器转发的是别的外部端口时，后面带着 `:端口`。一般不用改，它会作为 Viewer 的默认地址存进 profile。Host 设置了 NGUU Jump 时，profile 里还会写上跳板机的地址；这台 Host 只能经跳板机连接时，这一栏留空，profile 里就只有跳板机。
4. 点 **Create Profile**，再点 **Copy Profile**。（Host 的 profile 窗口会提示在 Viewer 里填地址和端口：留空也行，用的就是 profile 里的。）
5. 用 AirDrop 或 U 盘把这段文本交给控制设备，用完删除副本。**不要用邮件或聊天软件发送**：profile 里有这台设备的私钥和访问令牌，拿到它的人就能连上你的 Mac。

## 3. Mac：Connect to NGUU Host 对话框和 Hosts 窗口

第一次打开 NGUU Viewer 时会出现 **Connect to NGUU Host** 对话框，填好的就是第一台 Host。以后再加一台：App 菜单 › **Add Host…**（对话框叫 **Add a Host**），或者在 **Hosts** 窗口里点 **Add Host…**。修改前面窗口里那台 Host 的设置：App 菜单 › **Connection Settings…**（1.6.0 起不用再输入 PIN 或用 Touch ID：打开 Viewer 时已经解锁过；所以那里也不再显示保存的 profile，VPN profile 一栏留空就沿用原来的，要换就粘贴新的）；断开时那台 Host 窗口上弹出的面板里也有 **Connection Settings…**。

| 输入框 | 填什么 | 留空时 |
|---|---|---|
| **Name:** | 这台 Host 的名字，显示在 Hosts 窗口和它的窗口标题里（1.4.0 起） | 用地址 |
| **VPN profile:** | 粘贴整段 profile（以 `nguu-vpn:` 开头）。前后多出的空格和换行没关系 | 必须填 |
| **Host address:** | Host 的公网 IP 或 DDNS 域名。**只填地址**：不要带 `:端口`，也不要带 `http://` | 用 profile 里的地址（profile 里的地址就是跳板机时，只走跳板机，不会试两次） |
| **UDP port:** | 1 到 65535 之间的数字：路由器对外转发的 UDP 端口 | 用 profile 里的端口 |
| **Jumphost:** | 可选（1.4.0 起）：这台 Host 连着的 NGUU Jump 的地址，规则和 Host address 一样 | 不经跳板机 |
| **Jumphost UDP port:** | 跳板机给这台 Host 的端口（`--add-host` 打印的 Address 里的端口） | 填了 Jumphost 就必须填 |

直连地址和跳板机都填了时，Viewer 总是先试直连（约 5 秒），连不上才走跳板机，之后两者轮流试；每次 Reconnect 都重新先试直连。窗口标题写着这次走的是哪一条（`direct,` 或 `via the jumphost`；只填了一个地址时只显示这个地址）。

点 **Connect** 之后：
- 第一次会出现 **Choose a PIN**：在两个框里输入同一个 4 位数字 PIN。这台 Mac 能用 Touch ID 时，可以勾选 **Also unlock with Touch ID**（MacBook 合盖、Mac mini 的妙控键盘没连接时不能勾选，到时只能用 PIN）。点 **Save**。
- 保存的 Host 都加密存在这台 Mac 上（`~/Library/Application Support/NGUU/viewer-vault.json`，密钥在钥匙串和安全隔区里）。以后打开 NGUU Viewer 先出现 **Unlock NGUU Viewer**：输入 PIN（输满 4 位自动解锁），或者用 Touch ID。解锁前不显示任何已保存的信息。解锁后只保存了一台 Host 时直接连接；保存了多台时出现 **Hosts** 窗口（按住 ⌥ 打开 Viewer 时也是）。
- **Hosts** 窗口列出每台 Host 的名字、地址、跳板机和状态。选中一台点 **Connect**（或双击）连接；每台 Host 在自己的窗口里，可以同时连接多台。**Edit…** 修改，**Remove…** 删除（连同它记住的解锁密码）。菜单 **Window › Hosts** 随时打开这个窗口，**Window** 菜单里也列出所有打开的窗口。
- 断开时，面板出现在那台 Host 自己的窗口上，不影响其他 Host：**Reconnect**（1.4.0 起不用重新输入 PIN）、**Connection Settings…**、**Close**、**Save Diagnostics**。1.6.0 起关掉所有 Host 的窗口和 Hosts 窗口后 Viewer 不退出，保存的 Host 保持解锁：点程序坞里的图标就回到 Hosts 窗口，不用再解锁；什么窗口都没开满 15 分钟时自动退出、重新锁上，App 菜单 › **Quit NGUU Viewer** 退出也会锁上。
- PIN 连续输错 5 次后每次都要等待，连续输错 10 次会清除所有保存的 Host。忘了 PIN 就点 **Forgot PIN…**，再重新粘贴 profile。App 菜单里还有 **Change PIN…**、**Use Touch ID to Unlock**、**Forget Saved Passwords**（所有 Host 的）、**Forget All Saved Hosts…**。
- 1.3.0 之前保存的连接：第一次打开新版本时出现 **Lock the saved connection**，点 **Keep It…**（用 Touch ID 或这台 Mac 的登录密码确认）再设置 PIN，或者点 **Set Up Again** 重新粘贴 profile。1.3.0 保存的连接打开后就是 Hosts 里的一台。
- 再打开一台 Host 的设置时，Host address 和 UDP port 显示的是实际使用的地址和端口（留空时就是 profile 里的）。
- 以后粘贴新的 profile 时，从旧 profile 带来的地址和端口会换成新 profile 的；你自己改过的地址和端口会保留。粘贴的是另一台 Mac 的 profile 时，这台 Host 记住的解锁密码会删除。

### 什么时候要改地址和端口

| 情况 | Host address | UDP port |
|---|---|---|
| 从外网（办公室、酒店、5G）连接家里的 Mac | 留空 | 留空 |
| 家里的公网 IP 变了（运营商换了 IP） | Host 窗口 Public address 里新检测到的 IP | 不变 |
| 路由器把另一个外部端口（例如 40000）转发到 Host | 不变 | 40000（Host 设置指引第 5 步 **Router** 里写着；在 Host 的 Public address 里设置了这个端口之后生成的 profile 已经包含它） |
| 控制端和 Host 在同一个局域网 | 可以填 Host 的局域网地址，例如 `192.168.1.20`（Host 窗口 **Network (built-in VPN)** 区的 **Interface** 里写着，例如“Ethernet (en0) — 192.168.1.20”；Windows 版叫 Adapter）。家里的路由器不支持从内网访问自己的公网 IP 时，必须这样填 | Host 的 UDP port（默认 51821），不是路由器的外部端口 |
| 经 Tailscale 等你自己的 VPN | Host 的 Tailscale 地址（100.x.y.z）。Host 窗口的 Interface 要选 **All interfaces**（Windows 版：Adapter 选 All adapters） | Host 的 UDP port |
| 经跳板机（NGUU Jump） | 1.4.0 起：Host address 填直连地址（或留空用 profile 里的），跳板机填在 **Jumphost:**。只能经跳板机时，把跳板机的地址填在 Host address、**Jumphost:** 留空；profile 里只有跳板机时，都留空即可 | 跳板机给这台 Host 的端口填在 **Jumphost UDP port:**（只能经跳板机时填在 UDP port） |

### 其他要输入的地方

- **解锁密码**：远端 Mac 锁屏时，画面上会出现 **The remote Mac is locked** 面板。在 **Password for** *用户名* 框里输入远端 Mac 上这个用户的登录密码，点 **Unlock** 或按回车。密码不写入日志；不能包含换行或 Tab，最长 256 个字符。点 **Hide** 收起面板后，可以用菜单 **File › Unlock Remote Mac…** 重新打开。
- **记住解锁密码**：输入时勾选 **Remember on this Mac (unlocks by itself next time)**，解锁成功后密码和这台 Host 一起加密保存（每台 Host 各自保存）。1.4.0 起，以后那台远端 Mac 锁屏时 Viewer 直接用保存的密码解锁，显示 **Unlocking with the saved password…**，不再要按钮，也不用再输入 PIN（打开 Viewer 时已经解锁过）。只在那台 Host 的窗口在最前面、而且这台 Mac 没有锁屏、显示器没有睡眠、没有在运行屏幕保护程序、最近一分钟内用过它的鼠标或键盘时才自动发送：否则面板写着 **The saved password unlocks it when this window is in front.**（窗口在最前面但没人碰这台 Mac 时显示 **The saved password unlocks it once you're back at this Mac (move the mouse, or press Return to unlock it now).**），免得你没在看时远端 Mac 被解锁、让它旁边的人看到桌面。保存的密码没能解锁时才出现密码框（**Remember** 已勾选：输入新密码就会替换旧的），这次运行中（重连后也一样）不再自动发送它。你自己在这个窗口里把远端 Mac 锁上时（例如按 ⌃⌘Q，或苹果菜单 › 锁定屏幕），它不会被自动解锁：面板写着 **Locked from this window: press Return (or click Unlock) to unlock it with the saved password.**，按回车（或点 **Unlock**）就用保存的密码解锁；重连后也一样，直到它被解锁过。不勾选就不保存。
- **远端文件夹路径**：菜单 **File › Download from Remote…** 窗口上方的路径框（提示文字是 **Folder on the remote Mac, e.g. ~/Documents**）可以直接输入远端 Mac 上的路径，按回车打开。`~` 指远端用户的主目录。
- **更新不用输入任何东西**：1.8.0 起 App 菜单 › **Check for Updates…** 直接查看 leesandao/nguu-app 的 GitHub Releases，不需要 GitHub 账号或令牌（GitHub Token for Updates 菜单也没有了）。1.5.0–1.7.0 存在钥匙串里的令牌不再读取；想删掉的话，打开“钥匙串访问”，搜索 `NGUU update token`，删除那一项。
- **只是开关，不用输入**：**File › Sync Clipboard** 打开或关闭剪贴板同步。终端（**Terminal › New Terminal Window**）直接以远端登录用户的身份打开，不用输入密码。

## 4. iPhone / iPad App

App 的 **Add a Host** 页面（以后在 Host 列表里点 ⓘ 打开的设置页面一样，标题是 Host 的名字）：

| 项目 | 怎么填 |
|---|---|
| **Name** | 可选：Host 列表里显示的名字；留空就用地址 |
| **VPN profile** | 先把 profile 放到 iPhone 的剪贴板：最方便的是在登录同一 Apple ID 的 Mac 上点 **Copy Profile**，经通用剪贴板过来；用 AirDrop 发过来的文本会在“备忘录”里打开，在那里全选并拷贝（用完删除这条备忘录）。然后点 **Paste**（粘贴）按钮。也可以粘贴或输入到 **or type it: nguu-vpn:…** 框里。成功后显示 **Profile** 和 **viewer … → host …** |
| **Host address and UDP port** | 粘贴 profile 后自动填好，下面写着 **The profile's: 地址:端口**。规则和 Mac 一样：地址框只填 IP 或域名，端口单独填。什么时候要改，见第 3 节的表 |
| **Jumphost (optional)** | 可选：跳板机的地址和它给这台 Host 的端口。和 Mac 一样，直连总是先试，连不上才走跳板机 |

然后点 **Connect**，第一次接着在 **Choose a PIN** 页面用数字键盘输入两次 4 位 PIN，可以打开 **Also unlock with Face ID**。
- 保存的 Host 加密存在这台设备上，密钥只在这台设备的钥匙串里，不进 iCloud，也不会随备份恢复到别的设备。
- 打开 App 先显示 **NGUU is locked**：自动请求面容 ID，或者输入 PIN。App 在后台满 15 分钟再回来，才要重新解锁（1.6.0 之前是 1 分钟）。忘了 PIN：点 **Forgot PIN?**。解锁后只保存了一台 Host 时直接连接；保存了多台时显示 **Hosts** 列表：点一台连接（iPhone / iPad 一次连一台），点 ⓘ 改它的设置（那里有 **Delete Host**），点 **+** 添加，左滑删除。
- 连接中或断开后（工具栏最右边的 ⏻；竖屏时先把工具栏往左滑），点 **Hosts** 回到列表。列表下面的 **Lock** 区有 **Unlock with Face ID**（先输入 PIN 或用面容 ID）、**Change PIN…**、**Forget Saved Passwords** 和 **Forget All Saved Hosts**；**Sync Clipboard** 开关也在那里。添加第一台 Host 之前，设置页面上的 **Remove Profile** 只清空粘贴的 profile。
- 1.3.0 之前保存的连接：第一次打开时点 **Keep It**（用面容 ID 或 iPhone 密码确认）再设置 PIN，或者点 **Set Up Again**。
- iPhone 要用自己的 profile（在 Host 上再点一次 Add Viewer…）。和 Mac 共用同一个 profile 时，两台设备会互相把对方挤掉。
- 远端 Mac 锁屏时，App 也会显示密码卡片（**Password for** *用户名*），用法和 Mac 一样；打开 **Remember on this iPhone (unlocks by itself next time)** 记住密码后，以后锁屏时 App 在前台就自动用它解锁，没能解锁时才显示密码框；你自己在 App 里锁上时不会自动解锁（切到别的 App 再回来、重新连上后也一样），点 **Unlock**（或键盘上的前往）就用保存的密码解锁。

## 5. iPhone 网页版（不装 App）

1. 在 Host 窗口点 **Copy Link**，把链接私下传到 iPhone（例如 AirDrop），用 Safari 打开。链接形如 `http://192.168.1.20:47801/#token=…`（Host 的 Interface 选了 All interfaces 时，地址是那台 Mac 的名字），`#token=` 后面就是访问令牌，所以一般不用另外输入。链接要像 profile 一样保密。
2. 如果网页显示 **Paste the token from the Mac you want to control.**（例如打开的链接里没有令牌），就在 **Token** 框里粘贴令牌：在被控 Mac 的终端里运行 `pbcopy < ~/Library/Application\ Support/NGUU/token`，再经通用剪贴板粘贴到 iPhone（Windows 版 Host 的令牌在 `%APPDATA%\NGUU\token`，用记事本打开复制）。令牌至少 16 个字符。以后要换令牌，点 **Change token**。1.3.0 起网页不保存令牌：每次打开（包括刷新）都要用带令牌的链接，或者在这里粘贴；打开后地址栏里的令牌会去掉。
3. 网页版不经过内置 VPN，只能在 iPhone 能直接访问 Host 网卡的网络里使用：同一个局域网，或者 Host 选了 All interfaces 时经你自己的 VPN（例如 Tailscale）。

## 6. 填错时的提示

| 提示 | 原因 | 怎么办 |
|---|---|---|
| `Paste the VPN profile from NGUU Host (Add Viewer…).`（iPhone App：`Paste the VPN profile from NGUU Host (Add Viewer… in its window).`） | 没有填 profile | 粘贴 profile |
| `VPN profile: it should start with nguu-vpn:` | 粘贴的不是 profile（剪贴板里是别的内容） | 从你传过来的那段 profile 重新整段复制，再粘贴。找不到它时（Mac 版 Host 的 profile 窗口点 Copy Profile 后就关了），在 Host 上再点 **Add Viewer…** 生成一个新的，再用 **Remove Viewer…**（Windows 版 Host：那一行的 **Remove**）删掉没用的那条 |
| `VPN profile: it is damaged or incomplete` | profile 没有复制完整，或者中间被改动过 | 整段重新复制 |
| `This profile has no token. Create a new one in NGUU Host (Add Viewer…).` | 很早的版本（0.3）生成的 profile | 在 Host 上用 Add Viewer… 生成新的 |
| `Enter the port in the UDP port field, not after the address.` | 地址框里带了 `:端口`，或者带了 `http://` | 地址框只留 IP 或域名，端口填到 UDP port |
| `<地址> isn't an IP address or host name.` | 地址里有空格、`/` 之类的字符 | 只填 IP 或域名 |
| `Enter a UDP port between 1 and 65535.` | 端口不是 1–65535 之间的数字 | 填 Host 窗口里的端口，默认 51821 |
| `Enter the jumphost's UDP port (1–65535).` | 填了跳板机地址，没填它的端口 | 填跳板机给这台 Host 的端口 |
| `Enter an address for the jumphost, or leave its UDP port empty.` | 只填了跳板机端口 | 补上跳板机地址，或者把端口清空 |
| `The VPN couldn't reach the host (tried …)` | 地址或端口不对、Host 睡眠或没有运行、路由器没有转发，或者 profile 已在 Host 上删除 | 见[使用指南](user-guide.md)第 13 节。Host 窗口的 Viewers 区会列出被拒绝的连接和原因 |
| `The host's address … couldn't be resolved` | DDNS 域名解析不了 | 检查域名，或者改填公网 IP |
| iPhone App：`That isn't an NGUU VPN profile: …` | 粘贴的不是完整的 profile | 整段重新复制 |
| 网页版：`The Mac rejected that token.` | 令牌不对，或者 Host 换了令牌 | 在 Host 上重新 Copy Link |
| `Wrong PIN. 9 tries left before the saved hosts are erased.` | PIN 输错了 | 再试；连续输错 5 次后每次要等待 |
| `Too many wrong PINs. Try again in 5 minutes.` | 连续输错太多次 | 等到时间再试，或者用 Touch ID / 面容 ID |
| `Too many wrong PINs: the saved hosts were erased.` | 连续输错 10 次 | 重新粘贴 profile 并设置 PIN |
| `The saved hosts can't be opened any more: their key isn't in this device's Keychain.` | 钥匙串里的密钥没了（例如钥匙串被重置） | 点 **Forgot PIN…**（iPhone：**Forgot PIN?**），重新粘贴 profile |
| `The saved hosts are damaged.` | 文件被改动过、坏了，或者是从别的设备拷来的（换了新 Mac 时也可能显示 `The Secure Enclave refused: …`）。不算输错 PIN | 同上 |
| `This is an older copy of the saved hosts` | 文件被换成了旧的副本（例如从备份恢复） | 同上 |

两种常见的填错不会马上提示，而是连不上（`The VPN couldn't reach the host`）：
- 在外网填了 Host 的局域网地址（`192.168.x.x`）：从外网要填公网 IP 或 DDNS。
- UDP port 填了 47800 或 47801：这两个是 Host 的 TCP 端口（47800 用在 VPN 里面，47801 是 iPhone 网页），不是 VPN 的端口。VPN 的端口是 Host 窗口里的 UDP port（默认 51821）。

两台设备用了同一个 profile 也没有提示，只是会互相把对方挤掉。

## 7. 保存在哪里、怎么清除

- **Mac**（1.3.0 起）：每台 Host 的名字、profile、地址、端口、跳板机和记住的解锁密码加密保存在 `~/Library/Application Support/NGUU/viewer-vault.json`，打开它的密钥一部分在钥匙串里（“NGUU Viewer saved connection key”），一部分在这台 Mac 的安全隔区里。Hosts 窗口的 **Remove…** 删除一台；App 菜单 › **Forget All Saved Hosts…** 把它们和密钥一起删除；把 NGUU Viewer 移到废纸篓不会删除，所以卸载前先点它。1.3.0 之前的明文文件 `viewer.json` 在新版本第一次打开时转进加密存储后删除。
- **iPhone / iPad App**：加密保存在 App 里，密钥在这台设备的钥匙串里；**Delete Host** 删除一台，**Forget All Saved Hosts** 全部删除。
- **加密方式**：内容用 AES-256-GCM 加密，打开它的密钥由钥匙串里的随机密钥、安全隔区的密钥（macOS 26 起是抗量子的 ML-KEM-768）和 PIN（PBKDF2-HMAC-SHA256，600000 轮）共同推导；Touch ID / 面容 ID 那一路由硬件在识别通过后才放行。没有哪一层只靠 RSA 或椭圆曲线，所以量子计算机上的 Shor 算法无从下手；只拷走文件打不开，放回旧的副本也会被拒绝。iPhone 上 PIN 那一路没有安全隔区的部分（钥匙串里的密钥本身只属于这台 iPhone）。注意 PIN 只有 4 位：输错次数的限制由 NGUU 执行，已经同时拿到加密文件和钥匙串密钥的人（Mac 上需要你的登录密码或以你身份运行的程序，iPhone 上要从解锁的手机里取出），能在几分钟内试完所有 PIN。
- **网页版**：1.3.0 起不保存令牌，只用于打开的这一次；更早的版本存在 Safari 里的令牌，打开新版网页时会被删除。
- **Mac 的日志**（1.2.0 起）：`~/Library/Logs/NGUU/viewer.log`；出问题时菜单 **Help › Save Diagnostics** 把日志和这台 Mac 的网络状态打包成 zip（见[使用指南](user-guide.md)第 13 节）。
- **设备丢了**：在 Host 窗口的 Viewers 区选中它，点 **Remove Viewer…**（Windows 版 Host：那一行的 **Remove**），它的 profile 立即失效。这不会更换访问令牌：这台设备打开过 iPhone 网页版，或者想彻底锁住它时，还要更换令牌。这要在被控 Mac 前操作：换了令牌，所有旧 profile 和网页链接都不能再用，包括你正在用的。在“终端”里运行 `(umask 077; openssl rand -hex 24 > ~/Library/Application\ Support/NGUU/token)` 换令牌，然后点菜单栏的 NGUU Host 图标 › **Quit NGUU Host…** 退出，再打开“应用程序”里的 **NGUUHost**（它启动时读取新令牌），再用 **Add Viewer…** 给每台还在用的设备重新生成 profile（网页版要重新 **Copy Link**），旧的条目用 **Remove Viewer…** 删掉。Windows 版 Host：删除 `%APPDATA%\NGUU\token`，在任务栏图标的右键菜单里点 **Restart NGUU Host**（它会生成新的令牌），其余同上。

---

# NGUU Viewer Guide: what to enter

[中文](#nguu-viewer-使用指南需要输入哪些信息) · **English**

This guide covers only the controlling side (NGUU Viewer): what to enter to connect, where to find each value, and what you see when something is wrong. It applies to 1.0.0 and later; from 1.3.0 the saved connection is locked with a PIN (and Touch ID or Face ID), and the viewer connects only after it's unlocked; from 1.4.0 it keeps several hosts (on the Mac each in a window of its own, connected at once), each with a direct address and, optionally, a jumphost. To install the host and set up the network and router, see the [user guide](user-guide.md#nguu-user-guide).

## 1. At a glance

| What | When | Where it comes from | Example |
|---|---|---|---|
| **VPN profile** | The first time you connect (one per controlling device) | Host window › Viewers › **Add Viewer…** › **Copy Profile** | `nguu-vpn:eyJ…` (one long line) |
| **Host address** | Usually not needed: left empty, the profile's address is used | Host window › **Network (built-in VPN)** (on Windows: Network) › **Public address** | `203.0.113.25` or `home.example.com` |
| **UDP port** | Usually not needed: left empty, the profile's port is used | Host window › **Network (built-in VPN)** › **UDP port** (default 51821); if the router forwards another outside port, that outside port | `51821` |
| **Name** (1.4.0 and later) | Optional: what the host list and the window title call the host; empty, its address | Your choice | `Office Mac` |
| **Jumphost** (1.4.0 and later) | Optional: when the host is also connected to NGUU Jump. The direct address is always tried first; this one only when that doesn't answer | The jumphost's address, and the port it gives this host (the Address `nguu-jump --add-host` printed) | `198.51.100.4`, `51831` |
| **A 4-digit PIN** (1.3.0 and later) | Chosen the first time you save; then each time you open the viewer, or Touch ID / Face ID instead | Your choice | — |
| The remote Mac's login password | Only while the remote Mac is locked; once remembered, it's sent by itself at the next lock (1.4.0) | The password of the user logged in on the remote Mac | — |
| A remote folder path | Optional, when downloading from the remote Mac | A path on the remote Mac | `~/Documents` |
| Access token | Only for the iPhone web page, and it's usually in the link already | Host window › **Copy Link** | — |

**Not needed:** a user name, an account, or this device's IP address. The Mac viewer and the iPhone app take the access token from the profile, so you don't enter it separately. Nothing needs setting up on the controlling side's router.

## 2. First, create a profile on the host

Each controlling device (each Mac, each iPhone or iPad) needs its own profile.

1. On the Mac you want to control, open the NGUU Host window and click **Add Viewer…** under **Viewers**. On the Windows host it's in the host's browser window and works the same way, except that the address field is called **This PC's public address**.
2. **Name**: a name for the controlling device, such as `office-mac` or `my-iphone`. It only tells devices apart in the host window.
3. **This Mac's public address**: already filled in with the public IP the host detected, or the DDNS name you saved; if the router forwards another outside port, it ends in `:port`. Usually leave it as it is: it goes into the profile as the viewer's default address. With NGUU Jump set on the host, the profile names the jump too; for a host reached only through the jump, leave this field empty, and the profile names only the jump.
4. Click **Create Profile**, then **Copy Profile**. (The host's profile window says to enter the address and port in the viewer: leaving them empty works too, and uses the profile's.)
5. Get the text to the controlling device with AirDrop or a USB stick, then delete the copies. **Don't send it by email or chat**: the profile holds the device's private key and the access token, and anyone who has it can connect to your Mac.

## 3. Mac: the Connect to NGUU Host dialog and the Hosts window

The first time you open NGUU Viewer, the **Connect to NGUU Host** dialog appears: what you enter there is the first host. To add another later: app menu › **Add Host…** (the dialog is **Add a Host**), or **Add Host…** in the **Hosts** window. To change the settings of the host whose window is in front: app menu › **Connection Settings…** (from 1.6.0 without the PIN or Touch ID again: the viewer was unlocked when it opened; so the saved profile isn't shown there any more: left empty, its VPN profile field keeps it, and a pasted one replaces it); the panel a host's window shows on a disconnect has **Connection Settings…** too.

| Field | What to enter | If left empty |
|---|---|---|
| **Name:** | The host's name, shown in the Hosts window and its window's title (1.4.0 and later) | Its address |
| **VPN profile:** | Paste the whole profile (it starts with `nguu-vpn:`). Extra spaces and line breaks around it don't matter | Required |
| **Host address:** | The host's public IP or DDNS name. **The address only**: no `:port` and no `http://` | The profile's address (when that is the jumphost, only the jumphost is used, not tried twice) |
| **UDP port:** | A number from 1 to 65535: the UDP port the router forwards | The profile's port |
| **Jumphost:** | Optional (1.4.0 and later): the address of the NGUU Jump this host is connected to, with the same rules as Host address | No jumphost |
| **Jumphost UDP port:** | The port the jump gives this host (in the Address `--add-host` printed) | Required with a Jumphost |

With both a direct address and a jumphost, the viewer always tries the direct one first (about 5 seconds), then the jumphost, then the two by turns; each Reconnect starts with the direct one again. The window's title says which way it went (`direct,` or `via the jumphost`; with only one address, just that address).

After you click **Connect**:
- The first time, **Choose a PIN** appears: type the same 4-digit PIN in both fields. If this Mac can use Touch ID, you can tick **Also unlock with Touch ID** (not with a MacBook's lid closed or a Mac mini's Magic Keyboard disconnected; then it's the PIN). Click **Save**.
- The hosts are saved encrypted on this Mac (`~/Library/Application Support/NGUU/viewer-vault.json`, with its keys in the Keychain and the Secure Enclave). From then on, opening NGUU Viewer first shows **Unlock NGUU Viewer**: enter the PIN (it unlocks at the 4th digit) or use Touch ID. Nothing saved is shown before that. Then, with one host saved, it connects; with several, the **Hosts** window shows (also when you hold ⌥ while opening the viewer).
- The **Hosts** window lists each host's name, address, jumphost and state. Select one and click **Connect** (or double-click it): each host connects in a window of its own, several at once. **Edit…** changes a host, **Remove…** removes it (with its remembered unlock passwords). **Window › Hosts** brings the window back at any time, and the **Window** menu lists every open window.
- On a disconnect, the panel shows on that host's own window and leaves the other hosts alone: **Reconnect** (from 1.4.0 without the PIN again), **Connection Settings…**, **Close**, **Save Diagnostics**. From 1.6.0, with every host's window and the Hosts window closed, the viewer stays open with the saved hosts unlocked: click its Dock icon to get the Hosts window back, nothing asked; with no window open for 15 minutes it quits by itself, locking them, and so does app menu › **Quit NGUU Viewer**.
- After 5 wrong PINs in a row each try waits; 10 in a row erase every saved host. Forgot the PIN? Click **Forgot PIN…** and paste the profile again. The app menu also has **Change PIN…**, **Use Touch ID to Unlock**, **Forget Saved Passwords** (every host's) and **Forget All Saved Hosts…**.
- A connection saved before 1.3.0: the new version's first launch shows **Lock the saved connection**. Click **Keep It…** (confirmed with Touch ID or this Mac's login password) and choose a PIN, or **Set Up Again** and paste the profile again. A connection saved by 1.3.0 opens as one of the hosts.
- When you open a host's settings again, Host address and UDP port show the address and port actually used (the profile's, if you left them empty).
- When you paste a new profile later, an address and port that came from the old profile are replaced with the new profile's; ones you typed yourself are kept. A profile for another Mac drops the unlock passwords remembered for this host.

### When to change the address and port

| Situation | Host address | UDP port |
|---|---|---|
| Connecting to the Mac at home from outside (office, hotel, 5G) | Empty | Empty |
| The home public IP changed (the ISP gave you a new one) | The new IP detected in the host window's Public address | Unchanged |
| The router forwards another outside port (such as 40000) to the host | Unchanged | 40000 (shown in step 5, **Router**, of the host's Setup guide; profiles created after you set this port in the host's Public address already include it) |
| The viewer and the host are on the same LAN | You can enter the host's LAN address, such as `192.168.1.20` (shown under **Interface** in the host window's **Network (built-in VPN)**, as in "Ethernet (en0) — 192.168.1.20"; on Windows it's Adapter). If the home router can't reach its own public IP from inside, you have to enter the LAN address | The host's UDP port (default 51821), not the router's outside port |
| Through your own VPN, such as Tailscale | The host's Tailscale address (100.x.y.z). The host window's Interface must be **All interfaces** (on Windows: Adapter, All adapters) | The host's UDP port |
| Through a jumphost (NGUU Jump) | From 1.4.0: the direct address in Host address (or empty for the profile's), the jumphost in **Jumphost:**. Reachable only through the jumphost: enter the jumphost's address in Host address and leave **Jumphost:** empty; when the profile names only the jump, leave both empty | The port the jump gives this host, in **Jumphost UDP port:** (reachable only through it: in UDP port) |

### Other things you may enter

- **Unlock password**: while the remote Mac is locked, the picture shows the **The remote Mac is locked** panel. Enter that user's login password on the remote Mac in **Password for** (followed by the user's name), then click **Unlock** or press Return. The password isn't logged; it can't contain line breaks or tabs, and can be up to 256 characters. After **Hide**, menu **File › Unlock Remote Mac…** brings the panel back.
- **Remembering the unlock password**: tick **Remember on this Mac (unlocks by itself next time)** as you type it, and once it has unlocked the remote Mac it's saved encrypted with that host (each host keeps its own). From 1.4.0, the next time that Mac locks, the viewer unlocks it with the saved password at once, showing **Unlocking with the saved password…**: no button, and no PIN again (it was asked when the viewer opened). It's sent only while that host's window is in front and this Mac's screen is unlocked, awake and not showing the screen saver, and its mouse or keyboard was used in the last minute: otherwise the panel says **The saved password unlocks it when this window is in front.** (with the window in front but nobody touching this Mac: **The saved password unlocks it once you're back at this Mac (move the mouse, or press Return to unlock it now).**), so the remote Mac isn't unlocked while you aren't looking (where someone next to it could see its desktop). Only when the saved password didn't unlock it does the password field show (with **Remember** ticked: typing the new one replaces it), and it isn't sent by itself again (not after a reconnect either) until the viewer is opened again. When you lock the remote Mac yourself from this window (⌃⌘Q, or Lock Screen in the Apple menu), it isn't unlocked behind you: the panel says **Locked from this window: press Return (or click Unlock) to unlock it with the saved password.**, and Return (or **Unlock**) does that; also after a reconnect, until it has been unlocked. Without the tick nothing is saved.
- **Remote folder path**: in **File › Download from Remote…**, the path field at the top (it says **Folder on the remote Mac, e.g. ~/Documents**) takes a path on the remote Mac; press Return to open it. `~` is the remote user's home folder.
- **Updates, nothing to enter**: from 1.8.0, app menu › **Check for Updates…** reads the GitHub releases of leesandao/nguu-app with no GitHub account or token (the GitHub Token for Updates item is gone). A token 1.5.0–1.7.0 saved in the keychain isn't read any more; to delete it, open Keychain Access, search for `NGUU update token` and delete that item.
- **Switches, nothing to type**: **File › Sync Clipboard** turns clipboard sync on or off. A terminal (**Terminal › New Terminal Window**) opens as the remote Mac's logged-in user, without a password.

## 4. iPhone and iPad app

The app's **Add a Host** screen (a saved host's settings, opened with ⓘ in the host list, are the same, titled with its name):

| Item | What to do |
|---|---|
| **Name** | Optional: what the host list calls the host; empty, its address |
| **VPN profile** | Put the profile on the iPhone's clipboard: easiest is **Copy Profile** on a Mac signed in to the same Apple ID, and Universal Clipboard brings it over; text sent with AirDrop opens in Notes, where you select it all and copy it (then delete that note). Then tap the **Paste** button. You can also paste or type it into the **or type it: nguu-vpn:…** field. Once it's taken, the screen shows **Profile** with **viewer … → host …** |
| **Host address and UDP port** | Filled in from the profile; below them it says **The profile's: address:port**. Same rules as on the Mac: only the IP or name in the address field, the port on its own. When to change them: see the table in section 3 |
| **Jumphost (optional)** | Optional: the jumphost's address and the port it gives this host. As on the Mac, the direct address is always tried first, the jumphost only when that doesn't answer |

Then tap **Connect**, and the first time, on **Choose a PIN**, type a 4-digit PIN twice on the keypad; you can turn on **Also unlock with Face ID**.
- The hosts are saved encrypted on this device, their keys only in this device's Keychain: not in iCloud, and not restored onto another device from a backup.
- Opening the app first shows **NGUU is locked**: Face ID is asked for at once, or type the PIN. Back after 15 minutes or more in the background (a minute before 1.6.0), it's locked again. Forgot the PIN? Tap **Forgot PIN?**. Then, with one host saved, it connects; with several, the **Hosts** list shows: tap a host to connect (one at a time on iPhone and iPad), ⓘ for its settings (with **Delete Host**), **+** to add one, swipe left to delete.
- While connecting or after a disconnect (⏻ at the right end of the toolbar; in portrait, swipe the toolbar to the left first), tap **Hosts** to go back to the list. Its **Lock** section has **Unlock with Face ID** (after the PIN or Face ID), **Change PIN…**, **Forget Saved Passwords** and **Forget All Saved Hosts**; the **Sync Clipboard** switch is there too. Before the first host is saved, **Remove Profile** in its settings only clears the pasted profile.
- A connection saved before 1.3.0: on the first launch tap **Keep It** (confirmed with Face ID or the iPhone's passcode) and choose a PIN, or tap **Set Up Again**.
- Give the iPhone a profile of its own (click Add Viewer… on the host again). With one profile on two devices, they keep pushing each other off.
- While the remote Mac is locked, the app shows a password card too (**Password for** and the user's name), used as on the Mac; with **Remember on this iPhone (unlocks by itself next time)**, the next lock is unlocked with the saved password while the app is in front, and the field shows only if that didn't work; a lock you made yourself from the app isn't undone by itself: tap **Unlock** (or Go on the keyboard) to use the saved password.

## 5. iPhone web page (no app)

1. In the host window, click **Copy Link**, get the link to the iPhone privately (AirDrop, for example), and open it in Safari. It looks like `http://192.168.1.20:47801/#token=…` (with All interfaces chosen as the host's Interface, the address is that Mac's name): what follows `#token=` is the access token, so you usually don't enter it. Keep the link as private as a profile.
2. If the page says **Paste the token from the Mac you want to control.** (for example, the link you opened had no token), paste the token into the **Token** field: on the Mac you want to control, run `pbcopy < ~/Library/Application\ Support/NGUU/token` in Terminal, then paste on the iPhone through Universal Clipboard (a Windows host's token is in `%APPDATA%\NGUU\token`: open it in Notepad and copy it). The token is at least 16 characters. To change it later, tap **Change token**. From 1.3.0 the page keeps no token: each visit (a reload too) needs the link with the token, or a paste here; once it's open, the token is taken out of the address bar.
3. The web page doesn't use the built-in VPN, so it works only where the iPhone can reach the host's network interface directly: the same LAN, or your own VPN (such as Tailscale) when the host listens on All interfaces.

## 6. Messages when something is wrong

| Message | Cause | What to do |
|---|---|---|
| `Paste the VPN profile from NGUU Host (Add Viewer…).` (iPhone app: `Paste the VPN profile from NGUU Host (Add Viewer… in its window).`) | No profile entered | Paste the profile |
| `VPN profile: it should start with nguu-vpn:` | What was pasted isn't a profile (something else was on the clipboard) | Copy the whole profile again from the copy you transferred, then paste. If you no longer have it (on a Mac host, the profile window closes when you click Copy Profile), click **Add Viewer…** on the host for a new one and remove the unused entry with **Remove Viewer…** (Windows host: **Remove** on its row) |
| `VPN profile: it is damaged or incomplete` | The profile wasn't copied whole, or was changed on the way | Copy the whole profile again |
| `This profile has no token. Create a new one in NGUU Host (Add Viewer…).` | A profile from a very early version (0.3) | Create a new one with Add Viewer… on the host |
| `Enter the port in the UDP port field, not after the address.` | The address field has a `:port`, or an `http://` | Leave only the IP or name in the address field; put the port in UDP port |
| `<address> isn't an IP address or host name.` | The address has a space, a `/` or a similar character | Enter only the IP or name |
| `Enter a UDP port between 1 and 65535.` | The port isn't a number from 1 to 65535 | Enter the port shown in the host window (default 51821) |
| `Enter the jumphost's UDP port (1–65535).` | A jumphost address without its port | Enter the port the jump gives this host |
| `Enter an address for the jumphost, or leave its UDP port empty.` | Only the jumphost's port | Add the jumphost's address, or clear the port |
| `The VPN couldn't reach the host (tried …)` | Wrong address or port; the host is asleep or not running; the router doesn't forward the port; or the profile was removed on the host | See section 13 of the [user guide](user-guide.md#nguu-user-guide). The host window lists refused attempts, with the reason, under Viewers |
| `The host's address … couldn't be resolved` | The DDNS name doesn't resolve | Check the name, or enter the public IP instead |
| iPhone app: `That isn't an NGUU VPN profile: …` | What was pasted isn't a whole profile | Copy the whole profile again |
| Web page: `The Mac rejected that token.` | Wrong token, or the host's token changed | Click Copy Link on the host again |
| `Wrong PIN. 9 tries left before the saved hosts are erased.` | The PIN was wrong | Try again; after 5 wrong ones in a row each try waits |
| `Too many wrong PINs. Try again in 5 minutes.` | Too many wrong PINs in a row | Wait, or use Touch ID or Face ID |
| `Too many wrong PINs: the saved hosts were erased.` | 10 wrong PINs in a row | Paste the profile again and choose a PIN |
| `The saved hosts can't be opened any more: their key isn't in this device's Keychain.` | The key in the Keychain is gone (the Keychain was reset, say) | Click **Forgot PIN…** (iPhone: **Forgot PIN?**) and paste the profile again |
| `The saved hosts are damaged.` | The file was changed or broken, or came from another device (on a new Mac it may say `The Secure Enclave refused: …` instead). It costs no PIN try | The same |
| `This is an older copy of the saved hosts` | The file was replaced with an older copy (restored from a backup, say) | The same |

Two common mistakes give no message at once; the viewer just can't connect (`The VPN couldn't reach the host`):
- From outside, the host's LAN address (`192.168.x.x`) was entered: from outside, enter the public IP or DDNS name.
- The UDP port is 47800 or 47801: those are the host's TCP ports (47800 is used inside the VPN, 47801 serves the iPhone web page), not the VPN's port. The VPN's port is the UDP port in the host window (default 51821).

Two devices sharing one profile give no message either: they just keep pushing each other off.

## 7. Where it's kept, and how to clear it

- **Mac** (1.3.0 and later): each host's name, profile, address, port, jumphost and remembered unlock passwords are saved encrypted in `~/Library/Application Support/NGUU/viewer-vault.json`; the keys that open it are partly in the Keychain ("NGUU Viewer saved connection key") and partly in this Mac's Secure Enclave. **Remove…** in the Hosts window removes one host; app menu › **Forget All Saved Hosts…** deletes them all with the keys; moving NGUU Viewer to the Trash doesn't, so do that first when uninstalling. The plain-text `viewer.json` of earlier versions goes into the encrypted storage on the new version's first launch, and is deleted.
- **iPhone and iPad app**: saved encrypted in the app, the keys in this device's Keychain; **Delete Host** removes one host, **Forget All Saved Hosts** all of them.
- **How it's encrypted**: the contents with AES-256-GCM, under a key derived from a random key in the Keychain, a Secure Enclave key (ML-KEM-768, which is quantum-resistant, from macOS 26) and the PIN (PBKDF2-HMAC-SHA256, 600,000 rounds); the Touch ID or Face ID way in is released by the hardware only after a match. No layer relies on RSA or elliptic curves alone, so Shor's algorithm on a quantum computer has nothing to attack; a copy of the file opens nothing, and an older copy put back is refused. On the iPhone the PIN way in has no Secure Enclave part (the Keychain key itself belongs to that iPhone only). Mind that the PIN is 4 digits: NGUU keeps the limit on wrong tries, and someone who already has both the file and the Keychain key (on the Mac that takes your login password or a program running as you; on the iPhone, getting them out of the unlocked phone) could try every PIN within minutes.
- **Web page**: from 1.3.0 no token is kept; it's used for that visit only, and a token an earlier version kept in Safari is deleted when the new page opens.
- **The Mac viewer's log** (1.2.0 and later): `~/Library/Logs/NGUU/viewer.log`; when something goes wrong, **Help › Save Diagnostics** puts the logs and this Mac's network state into a zip (see section 13 of the [user guide](user-guide.md#nguu-user-guide)).
- **A lost device**: select it under Viewers in the host window and click **Remove Viewer…** (on the Windows host: **Remove** on its row): its profile stops working at once. That doesn't change the access token: if the device opened the iPhone web page, or to lock it out completely, also replace the token. Do this sitting at the Mac you want to control: with a new token, every old profile and web link stops working, including the one you're using. In Terminal, run `(umask 077; openssl rand -hex 24 > ~/Library/Application\ Support/NGUU/token)` to replace the token, quit NGUU Host from its menu bar icon › **Quit NGUU Host…**, and open **NGUUHost** in Applications again (it reads the new token when it starts), then make new profiles with **Add Viewer…** for the devices still in use (and **Copy Link** again for the web page), and remove their old entries with **Remove Viewer…**. On the Windows host: delete `%APPDATA%\NGUU\token`, then choose **Restart NGUU Host** from the taskbar icon's menu (it makes a new token); the rest is the same.
