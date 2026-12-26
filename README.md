# MacosWifi-AirLink

> [!TIP]
> **关于实验性功能体验**
> 上述 `AirLinkControl` 中的进阶控制与深度解析模块目前属于**实验性功能**，驱动本体（`AirLinkCore.kext` 及各硬件驱动）与控制台基础监控依然完全免费使用。如果你希望体验全部实验性功能并支持项目持续开发维护，欢迎**打赏作者一杯古茗奶茶（15 元）后进群找作者**获取体验资格。

> [!IMPORTANT]
> **当前支持版本**
> - macOS 15（Sequoia）(已测试)
> - macOS 26（Tahoe）(稳定)
> - 现已通过 `AirLinkCore.kext` 原生支持 **macOS 15 / 26 自动切换**，同一份 EFI 即可跨系统启动，无需手动替换驱动版本。

> [!NOTE]
> **原生无线随航（Wireless Sidecar / `llw0`）已支持**
> - 现已通过 `AirLinkCore.kext` 打通原生低延迟无线通道（`llw0`），支持 Mac 与 iPad **无线随航**。
> - **已实机验证**：`MT7922` + `macOS 26` + `iPad` 无线随航可用（需配合支持 Continuity 广播的配套蓝牙驱动，且机型具备可用的硬件视频编码器；其余芯片欢迎实测反馈日志）。
> - **已知问题与排查**：
>   1. **设置中可见 iPad 但连接超时（且未出现“连接键盘和鼠标”）**：可先向 iPad 隔空投送一个小文件完成一次握手后再发起随航（可能是 Apple Continuity 侧或驱动侧偶发状态未同步，暂不优先排查）。
>   2. **随航黑屏、绿屏、间歇卡顿或卡死**：反馈前请先排查并排除 GPU / 硬件编码问题（建议先插 USB 数据线测试有线随航进行区分）：
>      - **Intel UHD 630 核显**：未启用 Apple 原生 GuC 固件时，易因显卡调度器异常触发随航间歇卡顿、掉帧或长时间使用后绿屏（修复这个问题（依旧不使用guc）后，依旧报错，由于显卡调度器的问题。作者机器在使用igfxfw2=2（好像是这个懒得翻了自己去翻）后得到缓解，本项目不针对 WhateverGreen 进行显卡侧修复）。实测在 `boot-args` 中加入 `igfxfw=2` 启用 Apple 原生 GuC 后可有效缓解。
>      - **NVIDIA 独显**：目前缺少可用的 macOS VideoToolbox 硬件视频编码支持（nullmoth3.4【可能不准确，不是我的机器，我不用n卡】），虽可建立 `llw0` 无线通道，但 iPad 会一直停在“正在连接”不亮屏（注：我不会向nullmoth发起issue，需要用自行去提交）。典型 `avconferenced` 报错如下：
>        ```text
>        vtEncCallback:379 VCPCompressionSession Error: -12912
>        _VideoTransmitter_CheckStatusAndHandleError:4061 encoder callback error -12912
>        _VideoTransmitter_DequeueEncoderError:4291 disconnecting call for error (801e001e)
>        ```
> - &lt;img width=&quot;174&quot; height=&quot;161&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/1e9c7e3b-a083-4be7-81cb-c99a041c36ee&quot; /&gt;
> - &lt;img width=&quot;4096&quot; height=&quot;1890&quot; alt=&quot;79380091DF1BB8C1711B19631A29C978&quot; src=&quot;https://github.com/user-attachments/assets/6c006c9d-8ed5-4c3a-ad10-6016a6130b82&quot; /&gt;


面向 **上述支持系统** 的原生 Wi-Fi + 隔空投送（AWDL / AirDrop）+ **无线随航（Wireless Sidecar / `llw0`）**模块化独立驱动合集，基于 [MT7922AirLink](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fangus666888%2FMT7922AirLink) 架构演进。目前已涵盖 **MediaTek（MTK）**、**Intel**、**Realtek（未测试）** 三大平台无线网卡，并将持续扩展 Qualcomm（QCN）等更多 Wi-Fi 芯片支持。

驱动采用 **核心协议栈（`AirLinkCore`）+ 硬件底层驱动（`MT76` / `Intel` / `RTL`）** 的分层架构，所有核心组件均为独立实现，**无需任何第三方框架、用户态守护进程或注入工具**，直接提供原生 macOS Wi-Fi、隔空投送与无线随航体验；同时面向进阶玩家额外提供可选的配套控制中心 **`AirLinkControl`**（不安装该工具时驱动仍 100% 独立正常工作）。

> [!IMPORTANT]
> **项目说明与版本提示**
> - 本项目**暂不开源，免费使用**，请在仓库右侧的 [Releases](https://www.google.com/search?q=..%2F..%2Freleases) 中下载 **`AirLinkCore.kext`** 以及对应网卡品牌的硬件 `.kext` 驱动。
> - 本项目仍处于持续开发中，最新版本可能包含未知 Bug，且**最新版本的稳定性或性能不一定优于旧版本**，建议根据自己的网卡型号与实际测试效果选择合适版本；如遇问题欢迎通过 Issue 反馈。
> - 得益于全新分层架构，后续升级协议栈或修复单个硬件驱动时，只需单独替换对应的 `.kext`，无需全部重装。
> - 本项目底层硬件与固件接口仅参考 Linux 主线内核中的 Wi-Fi 驱动部分，在此向 Linux 开源社区致敬！

> [!CAUTION]
> **更新与替换驱动必读（防死锁 / 防 Panic）**
>
> 硬件底层驱动内置固件加载逻辑。由于 macOS 下 EFI（FAT32）分区存在缓存机制问题，**替换或升级 `.kext` 时严禁直接覆盖**，请严格按以下顺序操作：
>
> 1. 删除 EFI 分区中的旧版 `.kext`；
> 2. **清空废纸篓**；
> 3. 再将新版 `.kext` 复制进去。
>
> （有的笔记本等关机并不会给网卡断电可能导致固件卡进n9，或者可能macos关机卡死等等可能导致固件进n9，n9下拒绝一切mcu指令，总之，如果你用驱动遇到了打不开的问题，直接去win后再关机在开机再进macos）直接覆盖可能导致开机 Kernel Panic 或固件加载异常，进而引发网卡硬件死锁。若不慎触发死锁，请先重启进入 **Windows** 让系统重新初始化网卡硬件状态，再切回 macOS。

> [!WARNING]
> **隔空投送（AirDrop）须知：代理工具 TUN 模式冲突**
>
> （请注意，该部分问题并不是本驱动/Apple侧问题，不会修复也不能修复。原理为代理错误劫持了awdl/llw的数据ipv6进行重定向导致局域网走向公网那肯定是找不到了。该症状不止存在于macos，实测ipados下shadowrocket 隧道+强制路由+包括一切服务+允许本地网络 也会导致该效果，关闭隧道并不能修复，需要重启后解决）部分科学上网工具的 **TUN 模式**即便在未开启或未使用状态下，其残留的虚拟网卡仍可能接管隔空投送数据包，导致 **AirDrop 双向收发失败**。
>
> **修复方法（务必彻底去除虚拟 TUN 网卡）：**
> * 卸载代理工具的 TUN 模式后，至少执行一次 Wi-Fi 断开重连（部分情况即可恢复）；
> * 若仍异常，在**完全卸载 TUN 模式并移除虚拟网卡后重启系统**，即可恢复正常。

> [!NOTE]
> **命中 `14c3:7922` 的设备必读**
> 使用前请先确认网卡的 PCIe `VID:PID`。如果你的网卡命中 **`14c3:7922`**（MediaTek MT7922 / RZ616），由于 macOS 系统自带的 Sunrise 驱动会抢占该设备，**仍需前往原仓库 [MT7922AirLink](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fangus666888%2FMT7922AirLink)**，参考文末说明或其中的 `f*cksunrise.txt` 方法进行规避。

## 核心特性

- **分层模块化架构（Core + 硬件后端）**：
  - **`AirLinkCore.kext`（必装核心）**：统一负责 IO80211 / Skywalk / AWDL / LLW（`llw0`）/ RoC 等上层协议栈及多系统版本兼容。
  - **硬件底层驱动（按品牌单选）**：`MT76AirLink.kext` / `IntelAirLink.kext` / `RTLAirLink.kext` 仅负责各平台 PCIe 总线、DMA 与固件加载，统一接入 `AirLinkCore`，方便独立迭代与快速修复。
- **macOS 15 / 26 自动切换**：`AirLinkCore.kext` 内嵌 `AirLinkStack15.kext`（Darwin 24）与 `AirLinkStack26.kext`（Darwin 25）插件，按当前启动的 macOS 版本自动匹配加载。
- **完全原生、零依赖**：直接接入 macOS 原生 Wi-Fi 菜单、隔空投送与无线随航，无需任何第三方客户端。
- **原生无线随航（Wireless Sidecar，已实机验证）**：通过 `AirLinkCore.kext` 内置低延迟无线通道（`llw0` / RTG）支持 Mac 与 iPad **无线随航**（`MT7922` 已实机验证可用；需搭配支持 Continuity 蓝牙广播的配套蓝牙驱动，且机型本身满足随航硬件编码要求）。
- **独家 RoC 调度**：支持非 149 信道 Wi-Fi 环境下的并发隔空投送，传输不断网且速率可达 20 MB/s 以上；149 信道下同样保持高速稳定。
- **推荐系统**：建议使用 **macOS 26 及以上版本**，以获得最佳稳定性与性能表现。
- **高速无线连接（Wi-Fi 6 / 6E / 7）**：原生支持 80 MHz 2SS HE AWDL 高速连接，不阻断常规 Wi-Fi 通信，日常收发与大流量吞吐稳定（部分芯片 160 MHz 常规数据链路持续完善中）。
- **隔空投送全版本兼容**：
  - **AirDrop（iOS 18 及传统协议）**：已修复，双向收发正常。
  - **AirDrop（iOS 27 / QUIC 协议）**：支持双向高速稳定传输。
- **电源管理**：支持 PCIe ASPM（L1 / L1.1 / L1.2）及空闲动态轮询退避，有效降低待机唤醒与空载功耗。

## 可选配套控制台：`AirLinkControl`（含实验性进阶功能）

除完全独立运行的内核驱动外，项目还提供可选的原生 macOS 控制台 **`AirLinkControl.app`**（兼容 macOS 15 与 macOS 26，不安装不影响驱动本体任何功能）：

- **基础功能（直接可用）**：驱动与射频实时遥测、菜单栏实时网速显示、附近 Wi-Fi 基础扫描与二维频谱信道占用分析、应用级实时网速监视。
- **实验性进阶功能**：
  - **内核直读 Wi-Fi 深度协议扫描与报告导出**：绕过系统对用户态扫描帧的脱敏限制，直接由 `AirLinkCore.kext` 内核态解析周边 AP 的完整 **IEEE 802.11 扩展协议**（`k / v / r / w / mc / d / e / h / i / u / ai / n / ac / ax / be`、`MLO / TWT / MU-MIMO / WPS`）、**WPA/RSN 握手协议与加密套件**（`WPA3-SAE(H2E/PK)`、`FT-SAE`、`WPA2-PSK`、`OWE`、`802.1X`、加密算法及 `PMF` 状态）、**L2 最大 MPDU / 实时接口 MTU / QBSS 负载**，并支持一键导出 UTF-8 CSV 深度扫描报告。
  - **射频、频段与国家码动态调优**：支持 2.4G / 5G / 6G 独立频段开关（内置个人热点 / Instant Hotspot 兼容回退）、国家码动态覆盖与射频表实时重载、全信道 / DFS / 6GHz PSC 控制、最大带宽（20/40/80/160 MHz）、漫游门限与 5G/6G 漫游加权，以及运行期软覆盖 MAC 地址（绝不改写网卡 EEPROM）。
  - **规则分流、独立限流与 DNS 拦截**：支持有线 / USB 热点 / Wi-Fi 多链路协同分流、应用级低延迟硬件 QoS 优先级调度，以及基于系统内核 `pf` 锚点与 `dummynet` 管道的规则引擎（支持域名/IP 拦截、白名单放行、按规则独立限流与批量规则导入）。
  - **本地并行 DNS 竞速与实时查询日志**：内置多上游并发竞速代理（`127.0.0.1:5353`）与 60 秒缓存，实时记录最近 40 条域名解析、缓存命中与拦截流水，支持单行一键「拦截」或「放行」。
  - **网络排障与局域网工具箱**：
    - **延迟抖动压测 & 路径 PMTU 探测**：1 秒间隔 ICMP 连续压测与实时 RTT 折线图（统计 Min / Avg / Max、抖动 Jitter 与丢包率），并支持基于 DF 标志二分法探测真实路径 MTU。
    - **内置网络吞吐量测速仪**：支持多档位与自定义节点的原生下行测速，实时展示当前速率、峰值速率、平均速率与首包延迟（TTFB）。
    - **局域网设备雷达 & Wake-on-LAN 远程唤醒**：自动扫描当前子网在线主机、识别常见厂商 OUI 与隐私随机 MAC，支持一键或手动输入 MAC 广播 UDP 魔术包远程唤醒设备。
    - **Wi-Fi 密码提取与扫码分享**：经 macOS 钥匙串授权一键读取当前 Wi-Fi 密码，原生生成标准 `WIFI:` 协议二维码供手机扫码直连。
    - **固件运维与零 NVRAM 持久化**：支持一键固件热恢复、队列软清空、清理 PMKSA 缓存、Watchdog 重置、PCIe ASPM 策略调节，以及策略配置 JSON 快照一键导出/导入（所有驱动配置固化在 `/Library/Application Support/AirLink/profile.plist`，零 `boot-args` 污染）。


## 驱动组件与芯片支持列表

### 1. 必装核心驱动

| 驱动名称 | 说明 | 备注 |
| --- | --- | --- |
| **`AirLinkCore.kext`** | 上层 Wi-Fi / AWDL / LLW（`llw0`）/ RoC 协议栈与总线抽象层 | **所有网卡必装**；内含 `AirLinkStack15.kext`（macOS 15）与 `AirLinkStack26.kext`（macOS 26），自动按系统版本切换，提供原生隔空投送与无线随航支持 |

### 2. 硬件底层驱动（三选一）

请根据你的网卡品牌和 PCIe `VID:PID` 选择**唯一对应**的硬件 `.kext` 与 `AirLinkCore.kext` 搭配使用（不要把不同品牌的硬件驱动混在一起加载，未明确表明已测试的芯片只是在支持范围，可能有问题，需要更多log来修复）：

| 驱动名称 | 适用芯片平台 | 常见型号示例 | 已包含的 PCIe `VID:PID` |
| --- | --- | --- | --- |
| **`MT76AirLink.kext`** | MediaTek (MTK) | **MT7922 / RZ616（已实机验证：Wi-Fi / AirDrop / 无线随航）**、**MT7902（已实机验证）**、MT7921 / RZ608、MT7925 / RZ717、MT7927 / RZ738、MT7662 / MT7612 等 | `14c3:7922`、`17cb:7922`、`14c3:0616`、`0b48:0616`、`14c3:7961`、`14c3:0608`、`14c3:7920`、`14c3:7902`、`14c3:7925`、`14c3:0717`、`14c3:7927`、`14c3:6639`、`14c3:0738`、`14c3:7928`、`14c3:7935`、`14c3:7662`、`14c3:7612`、`14c3:7602`、`14c3:7610`、`14c3:7630`、`14c3:7650` |
| **`IntelAirLink.kext`** | Intel | AX200、AX201 (CNVi)、AX210、AX211 (CNVi)、BE200 / BE201 等 | `8086:2723`、`8086:02f0`、`8086:06f0`、`8086:43f0`、`8086:a0f0`、`8086:51f0`、`8086:51f1`、`8086:54f0`、`8086:7a70`、`8086:7af0`、`8086:7e40`、`8086:2725`、`8086:272b`、`8086:272c`、`8086:a840`、`8086:7740` |
| **`RTLAirLink.kext`** | Realtek | RTL8821CE、RTL8822BE / CE、RTL8851BE、RTL8852AE / BE / CE、RTL8922AE 等 | `10ec:d723`、`10ec:8723`、`10ec:c821`、`10ec:c82a`、`10ec:c82b`、`10ec:b822`、`10ec:c822`、`10ec:c82c`、`10ec:b851`、`10ec:8852`、`10ec:a85a`、`10ec:b852`、`10ec:b85b`、`10ec:b520`、`10ec:c852`、`10ec:8922` |

> [!TIP]
> **实机验证状态与缺失 `VID:PID` 申请说明**
> - **已实机验证（明确支持）**：目前 **`MT7922` 系列**已完成 Wi-Fi、双向隔空投送（AirDrop）与**无线随航（Wireless Sidecar）**实机验证，**`MT7902` 系列**已完成 Wi-Fi 与双向隔空投送实机验证，均属于明确支持的系列。
> - **缺失 `VID:PID` 可免日志直接申请**：如果你的网卡属于 **`MT7922` 或 `MT7902` 系列**，但其具体的 PCIe `VID:PID` 组合目前缺失或不在项目匹配表内，**可以直接在 Issue 中提供你的 `VID:PID` 申请添加，无需提交任何测试日志（log）**。
> - **其余芯片系列**：上表其余型号已内置基础匹配表与固件/硬件适配代码，但实机验证进度各不相同；使用中如遇加载失败或适配问题，请在提交 Issue 时附带测试日志以便排查。

## 快速安装指南

1. **查看网卡 PCIe `VID:PID`**
   - **Windows**：设备管理器 → 网络适配器 → 双击无线网卡 → 详细信息 → 硬件 ID（如 `PCI\VEN_14C3&DEV_7902` 即 `14c3:7902`）。
   - **macOS**：可使用 Hackintool（PCIe 页面）或终端 `ioreg` 查看无线网卡的 `IOName`（如 `pci14c3,7902`、`pci8086,2725`）。
2. **下载并放入 EFI**
   - 在 [Releases](https://www.google.com/search?q=..%2F..%2Freleases) 下载 **`AirLinkCore.kext`** 以及对应你网卡品牌的硬件 `.kext`（如 `MT76AirLink.kext`），一并放入 `EFI/OC/Kexts/`。
   - **重要**：使用前请先在 OpenCore `config.plist → Kernel → Add` 中**禁用或移除其他同类 Wi-Fi 驱动**（如 `itlwm`、`AirportItlwm`、`ForbiddenItlwm`、旧版独立 `MT7922AirLink` 等），避免驱动抢占冲突。
3. **配置 OpenCore（`Kernel → Add` 顺序与 PlugIns）**
   - **`AirLinkCore.kext` 内部包含 PlugIns，必须把主 kext、PlugIns 和硬件驱动一起加入 `Kernel → Add`**（使用 OpenCore Configurator / ProperTree 的快照功能会自动扫入），并确保 **`AirLinkCore.kext` 位于最前面**：
     &lt;img width=&quot;1248&quot; height=&quot;260&quot; alt=&quot;66077afc54924de9ca771beb528e2e4a&quot; src=&quot;https://github.com/user-attachments/assets/d3fc3ede-2599-445c-8d4e-015aedfb2f6d&quot; /&gt;

   | 加载顺序 | `BundlePath` | `MinKernel` | `MaxKernel` | 说明 |
   | --- | --- | --- | --- | --- |
   | 1 | `AirLinkCore.kext` | 留空 | 留空 | 必装核心（必须排在最前） |
   | 2 | `AirLinkCore.kext/Contents/PlugIns/AirLinkStack15.kext` | `24.0.0` | `24.99.99` | macOS 15 协议栈插件 |
   | 3 | `AirLinkCore.kext/Contents/PlugIns/AirLinkStack26.kext` | `25.0.0` | 留空或`25.99.99` | macOS 26 协议栈插件 |
   | 4 | `MT76AirLink.kext`（或 `IntelAirLink.kext` / `RTLAirLink.kext`） | 留空 | 留空 | 对应网卡的硬件驱动（三选一） |

- ~~`MinKernel` / `MaxKernel` 即使留空，系统也会根据内核依赖自动选择对应的 Stack 插件；填上可让 OpenCore 在启动阶段直接跳过不匹配的插件。~~
- 保存 `config.plist` 后重启即可生效。
- 配套蓝牙驱动（MediaTek 网卡）可配合个人 Profile 中的蓝牙 guide 内的指定类型驱动使用（使用隔空投送与无线随航建议搭配对应蓝牙驱动）。

## `14c3:7922` 设备特别说明

由于 macOS 系统自带的 **Sunrise** 驱动会抢占 `14c3:7922` 设备，若你的网卡命中此 ID，请留意以下事项：

1. **默认容错**：本驱动已内置加载容错机制，常规情况下无需额外配置 SSDT 即可正常开机使用。
2. **睡眠唤醒 Kernel Panic 规避**：如果系统在睡眠唤醒后出现内核崩溃（Kernel Panic），或设备仍被系统自带 Sunrise 驱动抢占，请前往原项目仓库 [https://github.com/angus666888/MT7922AirLink](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fangus666888%2FMT7922AirLink)，按照其中的 **`f*cksunrise.txt`** 说明制作/修改 SSDT，并将其添加到 OpenCore `ACPI → Add` 中加载以完成规避。

## Architecture & References

本项目采用 `AirLinkCore`（上层协议栈 + 总线抽象 + OS15/26 自动切换）与独立硬件后端（`MT76` / `Intel` / `RTL`）解耦架构；底层硬件接口、寄存器定义及固件加载流程仅参考或源自开源 Linux 主线生态：

| Component | Source | Notes |
| --- | --- | --- |
| **AirLinkCore** | 独立实现 | 统一承载 IO80211 / Skywalk / AWDL / LLW（`llw0`）/ RoC 协议栈与 macOS 15 / 26 自动切换 |
| **MediaTek Wi-Fi** | `linux/drivers/net/wireless/mediatek/mt76` | 仅参考芯片初始化、固件接口及寄存器定义 |
| **Intel Wi-Fi** | `linux/drivers/net/wireless/intel/iwlwifi` | 仅参考芯片初始化、固件接口及寄存器定义 |
| **Realtek Wi-Fi** | `linux/drivers/net/wireless/realtek/rtw88` / `rtw89` | 仅参考芯片初始化、固件接口及寄存器定义 |
| **Firmware** | `linux-firmware` | 各平台 Wi-Fi 固件均直接基于原版，未作任何修改 |

## Credits

- 本项目早期基础（`MT7922AirLink`）由作者独立开发，后期曾有数日由 **Xelon233** 协助开发（因其本人懒得提交代码挂 Contributor，特此说明致谢）。
- 感谢 Linux 无线子系统与 `mt76` / `iwlwifi` / `rtw88` / `rtw89` / `linux-firmware` 维护者的长期开源贡献。

## License & Legal

Copyright © Angus. All Rights Reserved.

本项目为**闭源免费发布（Closed-Source / Freeware）**，请在使用前仔细阅读并遵守以下条款：

1. **允许使用**：本项目不公开源代码，仅提供编译完成的 `.kext` 驱动文件，免费供个人学习与日常使用。
2. **禁止反编译与逆向工程**：未经作者本人明确同意，严禁对本驱动（`.kext` 及其内部二进制文件）进行任何形式的反编译、反汇编、逆向工程、二进制修补或代码提取。如有反编译或安全审计等需求，必须事先联系并征得作者同意。
3. **禁止篡改与未经授权的商业分发**：严禁随意修改驱动包内的任何文件，严禁未经授权用于商业用途或打包冒名二次分发；因擅自修改驱动文件引发的系统崩溃、硬件死锁或其他任何问题，后果自负。

## 对于特殊网卡的说明
MT7902 1T1R 2.4G蓝牙wifi公用，可能会存在2.4Gwifi无法连接问题。暂不考虑修复。
