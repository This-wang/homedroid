# Homedroid：让旧 Android 手机变成家用服务器

**[English](README.md) | [العربية](README.ar.md) | [繁體中文（台灣）](README.zh-TW.md) | 简体中文**

[![版本](https://img.shields.io/github/v/release/sudiptacmd/homedroid?include_prereleases&label=release&color=2ea043)](https://github.com/sudiptacmd/homedroid/releases)
[![构建](https://img.shields.io/github/actions/workflow/status/sudiptacmd/homedroid/build.yml?branch=main)](https://github.com/sudiptacmd/homedroid/actions/workflows/build.yml)
[![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-3ddc84)](LICENSE)
![Android 9+](https://img.shields.io/badge/Android-9%2B-3ddc84)
![免 root](https://img.shields.io/badge/root-not%20needed-00e5ff)

**[官方网站](https://homedroid.seltiv.com/) · [视频指南](https://homedroid.seltiv.com/guides/) · [下载 1.0.0](https://github.com/sudiptacmd/homedroid/releases/tag/v1.0.0) · [桌面伴侣程序](#homedroid-desktop) · [反馈问题](https://github.com/sudiptacmd/homedroid/issues/new/choose)**

抽屉里那支旧手机仍有处理器、摄像头、Wi-Fi 和存储空间，不必只用来充电。**Homedroid 能把旧 Android 手机变成自架家用服务器**：可运行 Jellyfin、USB U 盘与 microSD 卡的 NAS、照片备份、网站、区域 AI 和智慧家庭服务。安装一个 APK、启动服务器，再从浏览器打开控制台。**不需要 root 或 Termux。**

从 **0.9.6** 起，手机也能当作桌面伴侣：待机时钟、MacroPads 按钮面板，以及无线网络摄影机。Homedroid Desktop 可搭配使用。Homedroid 是由 Sudipta Goswami 制作的自由软体。

## 适合哪些用途

- **不必让电脑 24 小时开机的个人文件服务器。** 将文件、照片和备份存放于家用 NAS，通过家庭网络访问。
- **让备用 Android 手机重新派上用场。** 用它分享文件、运行 Jellyfin 或备份照片。
- **小型团队的自架工具。** 在办公室网络中的备用手机上运行轻量内部网站、团队仪表板和内网页面。

## 最新消息

**1.0.0** 是第一个正式稳定版。Minecraft（Paper）支持选择 Paper 版本、自动安装相符的 Java 运行环境，以及一键接受 EULA。此版本也修正部分 ARM64 核心上的 Immich Valkey 重新启动问题，以及 Syncthing 网页界面无法载入的问题。详细内容请见[发行说明](docs/releases/v1.0.0.md)。

**0.9.8.2 beta** 新增 Android 9 支持、filex、Minecraft（Paper）及 Direct Share 批次传输；Safari 可通过可信任的 HTTPS 接收大型文件。此版本也修正 Jellyfin 艺术作品相依性、Arr 应用首次登录，以及 Windows 10 伴侣程序启动问题。详见[发行说明](docs/releases/v0.9.8.2-beta.md)。

完整版本记录请见[变更记录](CHANGELOG.md)。

## 下载

目前版本为 **1.0.0**，需求为 Android 9 以上。大多数较新的手机请选 ARM64；Immich 和本机 llama.cpp 需要 64 位元。各 ABI APK 约 50–60 MB，通用版较大。服务器应用与 AI 模型会另外下载。

| 手机 | APK |
|---|---|
| 大多数 64 位元 ARM 手机 | [homedroid-1.0.0-arm64-v8a.apk](https://github.com/sudiptacmd/homedroid/releases/download/v1.0.0/homedroid-1.0.0-arm64-v8a.apk) |
| 旧款 32 位元 ARM 手机 | [homedroid-1.0.0-armeabi-v7a.apk](https://github.com/sudiptacmd/homedroid/releases/download/v1.0.0/homedroid-1.0.0-armeabi-v7a.apk) |
| x86_64 模拟器／相容 Chromebook | [homedroid-1.0.0-x86_64.apk](https://github.com/sudiptacmd/homedroid/releases/download/v1.0.0/homedroid-1.0.0-x86_64.apk) |
| 不确定要选哪个；文件较大 | [homedroid-1.0.0-universal.apk](https://github.com/sudiptacmd/homedroid/releases/download/v1.0.0/homedroid-1.0.0-universal.apk) |

在手机上打开 APK，允许浏览器或文件管理员安装应用；也可使用：

```sh
adb install homedroid-1.0.0-arm64-v8a.apk
```

请依 [SHA256SUMS](https://github.com/sudiptacmd/homedroid/releases/download/v1.0.0/SHA256SUMS) 验证下载文件。相同签章的正式版本可直接覆盖旧版，并保留已安装的应用与数据。

**更新 Homedroid：** 控制台 → 设置 → 应用更新。Android 可能会要求你在手机上确认。**更新已安装的服务器应用：** 在「应用」或「模块」中使用该应用的「更新」按钮。

### Homedroid Desktop 下载

桌面伴侣程序是约 1 MB 的 Rust 运行档（Linux），不需要额外语言运行环境。解压缩后运行 `homedroid-desktop`（Windows 使用 `homedroid-desktop.exe`）。不带参数运行时，会在 `http://127.0.0.1:8891` 打开本机控制页面。

| 电脑 | 1.0.0 下载 |
|---|---|
| Linux x86_64 | [homedroid-desktop-v1.0.0-linux-x86_64.tar.gz](https://github.com/sudiptacmd/homedroid/releases/download/v1.0.0/homedroid-desktop-v1.0.0-linux-x86_64.tar.gz) |
| Linux ARM64 | [homedroid-desktop-v1.0.0-linux-aarch64.tar.gz](https://github.com/sudiptacmd/homedroid/releases/download/v1.0.0/homedroid-desktop-v1.0.0-linux-aarch64.tar.gz) |
| Windows x86_64 | [homedroid-desktop-v1.0.0-windows-x86_64.zip](https://github.com/sudiptacmd/homedroid/releases/download/v1.0.0/homedroid-desktop-v1.0.0-windows-x86_64.zip) |
| macOS Intel 与 Apple Silicon | [homedroid-desktop-v1.0.0-macos-universal.tar.gz](https://github.com/sudiptacmd/homedroid/releases/download/v1.0.0/homedroid-desktop-v1.0.0-macos-universal.tar.gz) |

[所有版本](https://github.com/sudiptacmd/homedroid/releases) · [桌面版设置与权限](desktop/README.md) · [桌面版通讯协定](docs/desktop-protocol.md)

## 开始使用

1. 安装 APK 并打开 Homedroid。
2. 点选 **启动服务器**。复制控制台网址，例如 `http://192.168.1.20:8800`。控制台登录密码可在「控制台登录」中查看。
3. 允许 Homedroid 在后台运行：**设置 → 电池设置 → 允许**。Samsung 手机可将 Homedroid 加入「永不休眠的应用」。请依应用中的 Android 12 以上程序数量限制指引操作。
4. 在同一个可信任网络的浏览器打开该网址，或在手机上点选 **打开控制台**，再安装需要的模块。
5. 若要使用 SSH，请在 **设置 → SSH 公开密钥** 加入公开密钥（例如 `~/.ssh/id_ed25519.pub`）。
6. 保持手机通风。若制造商提供充电上限设置，建议启用。请勿让损坏或膨胀的电池继续供电。

```sh
ssh -p 8022 <phone-ip>                     # shell；输入 `alpine` 可进入 Alpine Linux
sftp -P 8022 <phone-ip>                    # 文件传输；将网站放入 www/
ssh -p 8022 <phone-ip> torrent 'magnet:?…' # 下载到 Media/Downloads
ssh -p 8022 <phone-ip> torrent list        # 查看进度
```

若要使用内建模块以外的 Linux 工具，请参考 [Alpine 套件指南](https://homedroid.seltiv.com/guides/alpine-packages/)。若 Alpine 解压缩后模块安装失败，请打开新的 Terminal 或 SSH 工作阶段，运行 `PROOT_VERBOSE=2 alpine` 以查看 PRoot 启动 Alpine Shell 时的错误。

远端访问可启用 **Tailscale** 并依登录链接操作，或设置指向服务本机端口的 **Cloudflare Tunnel** 网域。两者都能在 CGNAT 网络下使用，不必设置路由器端口转送。各模块均附设置指南。局域网网址使用 HTTP，请只在可信任网络使用，或通过加密通道连接。

## 手机上可运行的服务

| 服务 | 用途 | 默认端口 |
|---|---|---|
| 控制台 | 实时状态、模块、文件、终端机、设置与更新 | 8800 |
| SSH 与 SFTP | 公开密钥登录、文件传输与 SSH 端口转送 | 8022，可设置 |
| Caddy | 代管 `~/www` 与网站 | 8080 |
| Jellyfin | 媒体库；支持通过 MediaCodec 使用手机硬体编码 | 8096 |
| Immich | 照片／视频备份；已停用机器学习 | 2283 |
| qBittorrent | 将下载内容放入 Jellyfin 共用的 Media 文件夹 | 8081 |
| aria2 | 轻量下载工具，可由 Radarr／Sonarr 通过 RPC 控制 | 6800 |
| Prowlarr | 集中管理 Torrent 索引器，并同步至 Radarr／Sonarr | 9696 |
| Cloudflare solver | 使用手机 WebView 协助通过 Prowlarr 索引器的浏览器检查 | 8191 |
| Radarr／Sonarr | 搜寻、下载并整理电影／电视节目 | 7878／8989 |
| Jellyseerr（Seerr） | 提出电影和节目请求，并传送给 Radarr／Sonarr | 5055 |
| Home Assistant | 网络与云端整合 | 8123 |
| IPCam | 实时摄像头、照片、动态影像、麦克风与语音公告 | 8800 |
| 本机 AI | llama.cpp、聊天、例行工作及 OpenAI 相容 `/v1` API | 8090 |
| AdGuard Home | DNS 过滤、封锁清单与查询记录 | 网页界面 3000，DNS 1053 |
| Eclipse Mosquitto | Home Assistant 与智慧家庭设备使用的 MQTT Broker | 18830 |
| 网络工具 | 设备探索、ping、traceroute、DNS、nmap、HTTP、whois、速度测试 | 8800 |
| Wake on LAN | 对已存储的电脑传送 Magic Packet | 8800 |
| 集群 | 配对手机、管理服务，以及通过双向 TLS 移动文件／应用 | 8801 |
| MCP 服务器 | 助理工具，使用独立令牌，默认关闭 | 8800、`/mcp` |
| Stalwart 邮件服务器 | 自有网域的 SMTP、IMAP、JMAP 与网页管理界面 | 2525、2587、4650、9930、8825 |
| Syncthing | 手机与电脑之间的点对点文件夹同步，不需云端帐户 | 8384、22000、21027 |
| Vaultwarden | 自架 Bitwarden 密码管理员（[指南](docs/guides/vaultwarden.md)） | 8000 |
| filex | 通过链接、文件请求和帐户分享文件；WebDAV 位于 `/dav/Files/` | 5212 |
| Minecraft（Paper） | 64 位元手机上的 Minecraft Java Edition 服务器 | TCP 25565 |
| Wi-Fi 信号延伸器 | Wi-Fi Direct 网络与 HTTP、SOCKS5、PAC Proxy | 8282、8283、8284 |
| Tailscale／Cloudflare Tunnel | 私人或公开远端访问 | 依服务而异 |

关闭的服务不会继续运行。前景服务会监控已启用的程序、在失败后延迟重试并保存记录。开机自动启动为选用功能。

### 资源需求参考

下列数值仅供估算，用来判断手机是否适合运行模块。内存是模块运行时的 RAM 用量；闲置值来自模拟器，其余数据依专案文件估算。模块大多数时间接近闲置，关闭的模块不会使用资源。实际用量会因设备和工作负载而异。

| 模块 | 内存参考值 | 负载较高时 |
|---|---:|---|
| SSH／SFTP | 约 10 MB | SFTP 传档时略增 |
| Caddy 网站代管 | 40–60 MB | 随网站流量增加 |
| Cloudflare Tunnel | 30–60 MB | 随通道流量增加 |
| Tailscale | 40–80 MB | 软体加密大量传输时会占用 CPU |
| IPCam | 50–120 MB | 串流或录影时耗电与发热增加 |
| llama.cpp 本机 AI | 模型大小 + 0.3–1 GB | 回答时使用多个 CPU 核心；1.5B 模型约需 1.5 GB，3B 约需 2.5 GB |
| Jellyfin | 200–450 MB | 软体转码可能使用所有核心 |
| Immich | 0.8–1.5 GB | 上传后建立缩图和转视频会使用多个核心；脸部与物件识别关闭 |
| Home Assistant | 300–500 MB | 依整合项目而异 |
| Minecraft（Paper） | 最多 1 GB Java Heap，另加 Java 用量 | 产生世界时 CPU 用量较高 |

Homedroid 本身约使用 75 MB。一般来说，3 GB RAM 的手机可舒适运行文件服务器、Jellyfin、qBittorrent 和几项小型服务；整套媒体自动化建议 4 GB；Immich 或本机 AI 建议 6 GB 以上。Android 内存不足时会关闭背景应用，请预留空间。

## 手机应用与网页控制台

<p>
  <img src="docs/screenshots/phone-main.png" width="210" alt="Homedroid 手机总览画面，显示服务器状态">
  <img src="docs/screenshots/phone-apps.png" width="210" alt="Homedroid 应用库及安装、更新控制项">
  <img src="docs/screenshots/phone-settings.png" width="210" alt="OLED 黑色主题下的 Homedroid 设置画面">
</p>

Android 12 以上版本可让手机应用配合桌布色彩，也可使用浅色、深色和 OLED 黑色主题。闲置的总览画面可切换为缓慢移动的暗色时钟。应用锁定支持 PIN 码或生物识别。

**语言支持：** 手机应用默认使用英文。**总览、设置、共用导航界面与应用锁定画面**另有巴西葡萄牙文、阿拉伯文、繁体中文（台湾）和简体中文（中国大陆）翻译。阿拉伯文界面采用从右到左的布局。请前往 **设置 → 语言** 切换语言，或跟随手机系统语言。英文是源目录和回退语言。Direct Share、完整 Web 控制台、电池守护页面和 Homedroid Desktop 控制页会跟随浏览器语言显示英文、巴西葡萄牙文、阿拉伯文和简体中文；桌面控制页提供英文和简体中文。公开网站提供完整的英文、巴西葡萄牙文和简体中文路由，包括所有指南页面。翻译覆盖范围及规则详见 [docs/i18n.md](docs/i18n.md)。

控制台内建于 APK，因此无须互联网即可在局域网使用。可选择侧边栏、导览轨、顶端工具列、分割、专注或 Kiosk 版面；选择主题、排列总览 小组件，并用 Ctrl/Cmd+K 快速切换页面。

### Direct Share

在 **文件与数据 → Direct Share** 打开，或在各设备直接前往 `http://<phone-ip>:8800/share/`。同一局域网上打开此页的其他浏览器会列在清单中。选择设备和最多 32 个文件，接收者只需接受一次即可收取整批文件。局域网设备清单不需要控制台密码。

手机会交换连接设置讯息；WebRTC 会通过加密且可靠的通道，直接在浏览器之间传送文件。使用纯 HTTP 网址时，浏览器无法验证分享页面或另一台设备的身分，请只在可信任网络使用。也可通过可信任的 HTTPS 反向 Proxy 或 Tailscale 私人 HTTPS 网址打开页面。若要在 iPhone 或 iPad 传送大型文件，请在两台设备上使用 Safari 打开 HTTPS 网址并保持页面打开。Safari 会先将文件存入暂存浏览器空间，再逐一提供下载；清除下载记录前请先保存文件。容量上限取决于 Safari 存储配额与设备可用空间。无磁碟存储空间的浏览器，每次传输最多可接收 128 MiB。

### Dock 模式

<img src="docs/screenshots/phone-dock.png" width="900" alt="Homedroid Dock 模式：Android 待机时钟与服务器、电池、CPU、内存信息">

充电中的服务器手机可当作时钟。五种时钟样式可搭配服务器状态、电池、CPU、内存、存储空间、网络、运作时间、Tailscale 或下一个闹钟 小组件。可使用床边红色夜间模式、设置充电时自动打开，或设为 Android 屏幕保护程序。

OLED 保护功能包括像素位移、时钟／小组件 轮替、调暗和屏幕关闭时段，可降低静态画面造成的累积影响，但不保证完全不会烧屏。重新设计的状态 小组件 提供四种尺寸，另有可打开 Dock 模式的时钟 小组件。详见 [Dock 模式与电池保护](https://homedroid.seltiv.com/dock/)。

### MacroPads：自订电脑快捷按钮

<img src="docs/screenshots/phone-macropads.png" width="240" alt="Homedroid MacroPads，以自订媒体键与捷径控制电脑">

打开 **工具 → MacroPads**。长按按钮可设置快速键、媒体键、文字、应用、网址、鼠标动作或指令。可建立设置档与页面、变更图示与色彩，或将多个桌面操作串成序列。版面格数从 2×2 到 6×8。汇入／汇出 JSON 可备份按钮配置。还可自订背景色、渐层或照片、字型、按钮圆角和发光效果；图示可选 88 种内建图示或自备图片。

点选电脑图示，以六位数代码将 Homedroid Desktop 配对。代码有效五分钟，最多可配对八台电脑。伴侣程序会保持连接并确认每个操作。**必须先在电脑启用「允许指令」，程序才会运行指令。** 手机端 HTTP 按钮可呼叫 Home Assistant Webhook；范例设置默认关闭，需自行设置后才能使用。

切换按钮的颜色只代表本机操作回馈，不是电脑实际的静音或播放状态。起始捷径可能需要依作业系统和应用调整。详见 [MacroPads 编辑、配对与操作指南](docs/guides/macropads.md)。

## Homedroid Desktop

Homedroid Desktop 可将旧 Android 手机当作无线网络摄影机，也能从电脑运行 MacroPads 操作。电脑会连接至手机的 8800 端口。请在可信任的局域网或 Tailscale 上配对；纯 HTTP 不会加密令牌或视频。

```sh
homedroid-desktop pair 192.168.1.20 123456
homedroid-desktop webcam --camera back --size 1280x720 --fps 30
homedroid-desktop run       # 不启动网络摄影机，只使用 MacroPads
homedroid-desktop status
```

- **Linux：** v4l2loopback 会将网络摄影机提供给桌面应用。未安装此模块时，预览画面和网络串流仍可使用。MacroPads 在 X11 使用 XTEST，在 Wayland 使用 uinput；uinput 需要设备权限。
- **Windows 11：** 虚拟摄像头仍为 beta。请将 DLL 放在运行档旁，并以系统管理员身分运行一次 `homedroid-desktop.exe install-camera`。之后 Windows 应用会看到「Homedroid Camera」，支持 1280×720、30 fps 的 NV12、YUY2 和 RGB32。已通过 WinRT、Media Foundation 和 DirectShow 在 Windows 11 测试，尚未直接于 Teams 或 Zoom 测试。
- **macOS 与 Windows 10：** 将 `http://127.0.0.1:8891/stream` 加入 OBS，再启动 OBS Virtual Camera。macOS 版没有附上已签署的摄像头扩充功能。macOS 输入需要「辅助使用」权限，目前仍属实验性功能，且尚未在实体设备测试。

请先在手机启用 Desktop 网络摄影机访问权。每支手机一次只能提供一个影像串流；IPCam 会独占摄像头，启动网络摄影机前请先停止 IPCam。摄像头会选择接近且受支持的分辨率和影格率。「摄像头」面板可设置缩放、手电筒、对焦（点选预览画面）、曝光、白平衡、旋转和镜像，也会只显示手机支持的选项并存储默认值。

[Desktop 下载表](#homedroid-desktop-下载) · [完整桌面版说明](desktop/README.md)

## USB U 盘、SD 卡与 NAS

连接 USB OTG U 盘或插入 microSD 卡。「文件」页面会在手机存储空间旁显示外接设备，可上传文件夹、串流媒体、预览图片／PDF，并将文件夹下载为 ZIP。SFTP 会在 `/storage/<volume-id>` 提供可访问的磁碟区，适用于 sshfs、rclone、WinSCP 或 Cyberduck。

每个应用可分别选择存储位置。媒体文件可放在卸除式存储设备；设置和数据库仍留在内部存储空间，因为外接磁碟常使用 FAT32 或 exFAT。Android 11 以上版本授予「所有文件访问权」后，可看到 `Homedroid/<name>` 文件夹。Android 10 上，卸载 Homedroid 时，卸除式存储空间中的应用专属文件夹也会被删除；文件选择器会说明此限制。FAT32 不支持超过 4 GB 的文件。磁碟中断时，应用会等待磁碟重新连接，不会擅自改写至其他位置。

可从「模块」安装 **Syncthing**，通过加密点对点连接直接与电脑或其他手机同步文件夹，不需云端帐户。使用 Syncthing 卡片显示的登录数据打开 8384 端口网页界面，并通过 **Actions → Show ID** 配对设备。新文件夹默认位于 **Synced folders**；可移至 SD 卡或 USB U 盘（FAT32／exFAT 会忽略权限）。同步使用 22000 端口，本机探索使用 UDP 21027。

可安装 **filex** 与他人分享手机上的文件：分享链接可设置 PIN、到期时间和下载次数，也可让未注册者上传文件，或建立具有个别文件夹权限的帐户。通过控制台 filex 卡片中的 **Connection details** 初始登录 filex 5212 端口网页界面，第一次登录后请变更密码。链接会使用 filex 的公开网址；请在 filex **Admin → Settings → General → Public address** 设置手机 Wi-Fi 位址或 Tunnel 网址。未设置前，复制的链接会采用你目前打开 filex 的网址，寄出的邮件链接则会指向 `localhost`。相同文件也可通过 `/dav/Files/` 使用 WebDAV（rclone、Cyberduck 或电脑文件管理员）。filex 的 **Files** 文件夹可移至 SD 卡或 USB U 盘。WebDAV 每次要求都会传送密码，请仅在可信任网络或加密通道使用。

## Minecraft Java Edition

在 64 位元手机安装 **Minecraft（Paper）**，即可架设 Java Edition 服务器。可选择 Paper 版本（1.17.1 或更新版本；Homedroid 会自动安装 Java 17、21 或 25），在模块卡片接受 [Minecraft EULA](https://aka.ms/MinecraftEULA)（或在「文件」中的 **Minecraft** 文件夹将 `eula=true`），再以相符的 Java Edition 用户端连接至手机位址的 TCP 25565 端口。切换版本时会保留世界和 `server.properties`。模块卡片可设置内存、玩家人数上限、线上验证和服务器名称；Java Heap 默认为 1 GB。

## Jellyfin、Immich 与智慧家庭

Jellyfin 与 qBittorrent 共用 Media 文件夹；完成的下载会显示于 Jellyfin 的 Downloads 媒体库。安装 **Prowlarr、Radarr、Sonarr 和 Jellyseerr** 后，即可使用完整的 *arr 媒体自动化：提出电影或节目请求后，系统会搜寻、下载、重新命名并分类到 Jellyfin 的 Movies 或 Shows 媒体库。Homedroid 会代为串接这些应用、qBittorrent 和 Jellyfin。详见[媒体自动化指南](docs/guides/media-automation.md)。需要通过 Cloudflare 检查的索引器请参阅[下方说明](#cloudflare-检查后方的索引器)。

**硬体转码只用于编码端：** 支持的手机会使用 MediaCodec 编码 H.264 和 HEVC。解码、缩放、字幕烧录及 HDR 色调映射仍使用软体。请先用实际视频测试手机，再评估播放效果。

Immich 可备份照片和视频，机器学习功能（人脸与智慧搜寻）已停用。Home Assistant 支持网络与云端整合；Linux 应用无法使用 USB Zigbee／Z-Wave 无线电或 Bluetooth。IPCam 提供实时影像、拍摄和动态侦测片段。必须先在手机授予摄像头／麦克风访问权，手机重新启动后也需要再次授权。

从「模块」安装 **Eclipse Mosquitto** 作为智慧家庭讯息 Broker。在其卡片的 **Connection details** 或手机应用的 **Manage** 查看用户名称和系统产生的密码。在 Home Assistant MQTT 整合或其他 MQTT 用户端中，使用手机的局域网或 Tailscale 位址及端口 `18830`。Broker 需要验证，重新启动后会保留讯息。默认 MQTT 监听器使用未加密的 TCP，请只在可信任局域网或加密 Tailnet 上使用。

### Cloudflare 检查后方的索引器

部分索引器会显示 Cloudflare「正在检查您的浏览器」页面。请在「模块」启用 **Cloudflare solver**；它会使用手机内建 WebView 通过检查，并由 Homedroid 自动连接到 Prowlarr，作为 FlareSolverr Proxy。

- Homedroid 会为每个 Prowlarr 索引器加上 `flaresolverr` 标签（只新增一次）。Prowlarr 只会将 Proxy 用于已标记的索引器，而且只在网站确实出现检查页时使用。
- 新增的索引器约 15 秒后会自动加上标签。若移除某个索引器的标签，系统会保留你的设置。

> [!IMPORTANT]
> **新增一个位于 Cloudflare 检查后方的索引器？** Prowlarr 会先测试索引器，Homedroid 尚未来得及加上标签，因此第一次按 **Save** 可能会显示「blocked by CloudFlare Protection」并拒绝存储。你可以：
> 1. 不变更任何内容，再按一次 **Save**（此时会存储）；等待约 15 秒后按 **Test**；或
> 2. 第一次按 Save 前，先在表单的 **Tags** 栏输入 `flaresolverr`，即可通过首次测试。

需要点选操作的检查页，以及直接封锁连接的网站，仍可能失败。详见[媒体自动化指南](docs/guides/media-automation.md#cloudflare-solver-indexers-behind-a-cloudflare-check)。

## 从 GitHub 代管与部署

<img src="docs/screenshots/dashboard-deploys-dark.png" width="900" alt="Homedroid 部署控制台，显示构建流程与近期运行纪录">

提供 Git 存储库网址、分支和端口。可视需要设置构建／启动指令及环境变数；应用会收到 `$PORT`。构建失败时会保留前一个版本。自动部署每五分钟检查一次分支。运行环境支持 Node.js、Python、Go、PHP、Bun、Deno 和静态网站。

控制台也提供已验证网域与路径路由、DuckDNS／Cloudflare 动态 DNS、防火墙规则和要求记录。可通过 ZIP／tar 封存档或 CI 部署，并为每次部署使用独立令牌。Hook 支持 GitHub Actions、GitLab 和 CircleCI；GitHub Push Webhook 会验证签章。`.homedroid/pipeline.json` 可列出构建后、启动前要运行的步骤；步骤失败会停止部署。轮替部署与负载平衡可使用已配对的集群手机。每次部署的 Pipelines 页签会显示运行纪录与各步骤时间。

详见[部署 Hook、封存档上传与 Pipeline 范例](docs/guides/deploy-hooks.md)。负载平衡已在模拟器验证，尚未在两支实体手机上验证。

## 本机 AI、MCP 与数据库

**本机 AI：** 在 64 位元手机安装 llama.cpp 和 GGUF 模型。请比较 CPU 与 GPU 效能，选择较快的运行方式；GPU 支持取决于驱动程序。可在本机聊天，或使用有令牌保护、与 OpenAI API 相容的 `http://<phone-ip>:8090/v1`。选用的云端服务供应商和排程例行工作可摘要订阅内容、电子邮件与服务器状态。本机推论留在手机上；云端要求会传送至你选择的供应商。

**MCP：** Claude、Cursor 和 VS Code 等助理可读取状态、记录、部署与文件。`/mcp` 使用独立令牌保护，默认关闭；写入工具需启用「允许写入」。控制台助理后端使用相同工具，并会在套用变更前等待核准。控制台的 **MCP** 页面提供切换开关、服务器网址、令牌与稽核记录。用户端设置请见 [MCP 指南](docs/guides/mcp.md)。

**数据库：** **Databases** 页面列出应用使用的 SQLite 文件，绘制含外键的结构、查看数据列并提供 SQL 主控台。默认为读取；写入需明确确认，且数据库所属应用运行时会拒绝写入。旁边的 **Documents** 提供 JSON 文件存储。

## 自架邮件服务器

<img src="docs/screenshots/dashboard-mail-dark.png" width="900" alt="Homedroid 邮件页面，显示旧 Android 手机上的 Stalwart 邮件服务器与可复制 DNS 记录">

从「模块」安装 **Mail server（Stalwart）**，再于控制台打开 **Mail**。设置精灵会询问网域、主机名称和邮件如何到达手机；完成后会提供 MX、SPF、DKIM、DMARC DNS 记录的复制按钮、健康检查、信箱，以及手机与电脑邮件应用使用的 IMAP／SMTP 设置。RAM 不超过 2 GB 的手机可能难以负荷；Stalwart 比大多数模块需要更多内存。

在家中架设邮件常会遇到限制，手机无法解除这些限制。多数家用网络供应商会封锁端口 25；许多网络没有公用 IP 位址（CGNAT）；Gmail 和 Outlook 需要只有网络供应商能设置的反向 DNS。设置精灵提供三种方式：直接传送、通过 Mailgun 或 Amazon SES 等 Relay 传送，或通过小型 VPS 接收。使用 Relay 传送通常较可靠。健康检查会从手机运行，请从其他供应商寄出实际邮件测试。详见[邮件服务器指南](docs/guides/mail.md)。

## Wi-Fi 信号延伸器

手机不需 root 即可通过自己的 Wi-Fi 网络分享连接。它会建立 Wi-Fi Direct 群组，并在端口 8282 运行 HTTP／HTTPS Proxy、8284 运行 SOCKS5 Proxy，以及在 8283 提供 PAC 文件。扫描 QR code 加入网络后，在设备 Proxy 设置中填入手机位址，通常为 `192.168.49.1`。

这是 Proxy，不是 Hotspot。浏览器和大多数使用系统网络功能的应用可正常使用；游戏、通话、VPN 用户端，以及忽略 Proxy 设置的程序则无法使用。因同一个无线电需同时处理两段连接，速度会低于网络线路本身。请从 **设置 → 服务与连接 → Wi-Fi 信号延伸器** 或控制台的「模块」启用。详见 [Wi-Fi 信号延伸器指南](docs/guides/wifi-repeater.md)。

## 网络服务与手机集群

**AdGuard Home** 使用 **1053** 端口，因为未 root 的 Android 应用无法监听端口 53。Homedroid 的 Tailscale 会将 Tailnet DNS 的 53 端口转送至此服务。可将手机设为自订名称服务器并在 Tailscale 启用 Override DNS servers，或使用支持上游 DNS 端口的路由器。AdGuard 网页界面使用 3000 端口。

**Wake on LAN** 可从任何能连到控制台的位置，对已存储的电脑传送 Magic Packet。**网络工具**直接在手机上运行设备探索、ping、traceroute、DNS、nmap、HTTP 检查、whois 和 iperf3／互联网速度测试。不包含需要 root 的封包撷取功能。

使用 **集群 → 新增手机** 并输入相同代码配对设备。可在同一个控制台切换手机、连同数据搬移应用、在手机间直接复制文件，并同时查看所有摄像头。集群流量使用 8801 端口和双向 TLS。配对的手机可以互相控制，请保护每一台手机的控制台。一般应用故障转移不会自动进行。

## 需求与限制

- Android 9 以上；建议使用 64 位元手机。除了媒体以外，请预留应用空间：Jellyfin 约 420 MB（建议至少剩余 2 GB）、Immich 约 1.6 GB、Home Assistant 约 900 MB。大小会随上游套件更新而异。
- Linux 应用使用 proot。安装套件和数据库等系统呼叫密集工作会有额外负担，无法取代完整的 Linux 硬体访问。
- 控制台 CPU 数值是 Homedroid 程序的负载。温度数值包含电池温度和温控状态，部分手机也会提供 CPU 温度。
- 省电模式可能停止服务器。请依设置指引操作、在高负载时留意温度并使用健康电池。Homedroid 不使用 root，无法增加充电上限控制。
- 本机 HTTP 未加密。远端访问请使用 Tailscale 或 Cloudflare Tunnel。

手机适合用于文件、媒体和小型服务。若需要 GPIO、USB 无线电或不受限制的 Linux 系统，Raspberry Pi 会更合适。比较请见[旧手机与 Raspberry Pi](https://homedroid.seltiv.com/compare/)。

## 运作方式

Android 不允许从应用存储空间直接运行下载的运行档。Homedroid 将原生服务器包装为 `lib*.so` 文件，让 Android 解压缩到可运行的原生程序库路径。Linux 应用在 Alpine 和 proot 中运行。容器映像会先解开，再由 proot 运行其程序；不包含 Docker Daemon。

Jellyfin 使用 FFmpeg Shim 将硬体编码转给 Android 构建的 FFmpeg 和 MediaCodec，其余工作仍交由 Jellyfin 自带的 FFmpeg。修补程序和构建脚本位于 [`native/`](native/)。监控服务会管理程序群组，避免停止 proot 后留下子服务器程序。

## 安全性

**不含遥测。** Homedroid 没有分析、追踪、当机反馈或帐户，也不会传送任何关于你、手机或文件的信息。只有在你使用功能时才会连接至互联网，例如下载应用和 AI 模型、使用自己的 Tunnel、Tailscale、动态 DNS、你设置的通知，以及以不含识别码的纯要求检查 GitHub 公开版本清单。Homedroid 会关闭 Radarr、Sonarr、Prowlarr 和 Syncthing 的使用状况反馈。

SSH 仅接受公开密钥。控制台使用系统产生的密码和会过期的 HttpOnly／SameSite 工作阶段。该密码也能打开网页终端机，请像 SSH 密钥一样妥善保管。登录尝试有速率限制；变更密码会撤销工作阶段。

PIN／生物识别应用锁定可保护手机界面，Android Keystore 会加密已存储的秘密。MCP 使用独立令牌与呼叫稽核记录。桌面指令运行需在本机明确启用。只配对信任的电脑和集群手机。其他 Android 应用仍能连到 localhost；qBittorrent 的 localhost 验证例外供 `torrent` 辅助程序及 Radarr、Sonarr、Prowlarr 使用。若这三个应用启用 Forms 验证且尚未建立帐户，Homedroid 会建立初始登录数据。登录后请在应用设置中变更初始密码。现有登录数据不会被覆写。

另见 [0.8.5 安全性查看](docs/SECURITY-REVIEW-0.8.5.md)、[0.9.0 安全性查看](docs/SECURITY-REVIEW-0.9.0.md)及[桌面版安全性说明](desktop/README.md#security-notes)。

## 构建

需要 JDK 17 以上、Go 1.23 以上，以及含 NDK r27 以上的 Android SDK。Linux／macOS 设置辅助程序会安装专案专用工具（目前为 JDK 21、SDK 36 和 NDK 30）：

```sh
tools/setup-dev.sh --ndk --go
source tools/dev.sh
native/build-all.sh
./gradlew assembleRelease
adb install app/build/outputs/apk/release/app-arm64-v8a-release.apk
```

Windows 可使用 `tools/dev.ps1` 选择已安装的专案工具。原生构建脚本接受 ABI 参数，例如 `native/build-ffmpeg.sh arm64-v8a`。若要使用自己的签署密钥，请将 `keystore.properties.example` 复制为 `keystore.properties`；否则本机构建会使用 Debug 密钥，无法更新官方签署版本。CI 推送 `v1.0.0` 等标签后会发布签署 APK 与运行环境封存档；Desktop 工作流程会发布伴侣程序封存档。

**发行流程：** 下载链接不得指向尚不存在的文件，因此文件会等发行内容齐全后才切换至新版本。

1. 在发行 PR 中运行 `node tools/release-docs.mjs 1.0.1 --app`。此命令只变更应用版本，不会更动任何下载链接。接著撰写 `docs/releases/v1.0.1.md`、变更记录项目及 README「最新消息」（下载区仍指向前一版本）。合并后推送 `v1.0.1` 标签。
2. Release 与 Desktop 工作流程会构建和上传文件；完成后各自启动 Website 与 Release docs 工作流程。网站只连到所有文件均已上传的最新版本，完成前仍使用旧版。
3. 最后一个文件上传后，Release docs 会推送 `docs/release-v1.0.1` 分支，并在运行摘要列出 PR 链接。请检查并合并，更新 README 和网站的链接、标签及日期。工作流程不会自行打开 PR 或推送至 `main`。本机可运行 `node tools/release-docs.mjs 1.0.1`；若 GitHub 发行尚未完成，命令会以结束码 3 停止且不作修改。

```sh
./gradlew testDebugUnitTest
node --test tests/*.test.cjs
cd desktop
cargo build --release
cargo test
```

行销网站使用静态 HTML／CSS／JS，位于 [`site/`](site/)，并由 [GitHub Pages](.github/workflows/pages.yml) 发布于 <https://homedroid.seltiv.com/>。[网站验证与媒体撷取工具](tools/marketing/README.md)不需要 npm 相依套件。

## 贡献与回馈

最有帮助的贡献是在手机上实际测试并反馈结果。请附上手机型号、Android 版本和服务记录。 [`tools/bench.py`](tools/bench.py) 可测量设备效能；模拟器速度不能代表实际 Wi-Fi 效能。

- 🐛 [反馈错误](https://github.com/sudiptacmd/homedroid/issues/new?template=bug_report.yml)
- 📱 [分享手机信息](https://github.com/sudiptacmd/homedroid/issues/new?template=phone_report.yml)
- 💡 [建议应用或功能](https://github.com/sudiptacmd/homedroid/issues/new?template=feature_request.yml)
- 🛠️ 将应用加入 [`apps.json`](app/src/main/assets/apps.json)、修正错误或改善文件。请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 致谢与授权

由 **Sudipta Goswami** 与贡献者共同制作。Homedroid 和 Homedroid Desktop 是采用 [GNU General Public License v3.0](LICENSE) 授权的自由软体。内含元件保留各自授权，详见 [THIRD_PARTY.md](THIRD_PARTY.md)。先前的媒体示范视频使用 Blender Foundation 开放电影（*Sintel*、*Big Buck Bunny*、*Elephants Dream*、*Tears of Steel*），© Blender Foundation，[CC BY](https://creativecommons.org/licenses/by/3.0/)。
