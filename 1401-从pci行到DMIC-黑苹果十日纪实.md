# 从停在 pci 行，到录下自己的声音

## 一台 ThinkBook 16 G7+ IAH 的十日黑苹果纪实

> 记录时间：2026 年 12 月 19 日 — 12 月 28 日
> 机器：Lenovo ThinkBook 16 G7+ IAH（21TL）
> Core Ultra 9 285H · RTX 5060 Laptop · 32 GB · BIOS R5CN55WW
> Realtek ALC257 · Intel ACE 1.5 PDM 麦克风 · Intel BE201 Wi‑Fi · Goodix GXTP5100
> 最终系统：macOS Tahoe 26.7.5（25G450）

> 这不是一篇“三步搞定黑苹果”的教程，也不是胜利宣言。
> 它是一份把误判、回退、坏掉的 U 盘和最终那一声“已正常”都算进去的维修日记。

---

## 〇、先把十天压缩成一张表

| 日期 | 发生了什么 | 代价与收获 |
|---|---|---|
| 12 月 19 日 | 你第一次发来停在 `pci` 行的屏幕照片；ACPI 报表显示 17 张表加载失败 | 找到了 DSDT 前向引用这个真正的地基问题 |
| 12 月 20 日 | 修复“看似成功”却没被加载；改用写穿+Flush；v1–v8 连续迭代 | 学会了“文件哈希对了”不等于“机器读到了” |
| 12 月 21 日 | v8 的 CPU 配置第一次越过 pci；随后进入 ACPI 模块级执行 | 从“卡死”进入到“能读日志”的阶段 |
| 12 月 22 日 | v9 早期 Panic 并回退；v10–v14 围绕 PCHS 门控、`_CRS`、内存配置和 `IOPCIIsHotplugPort` 反复试 | 学会了回退也是前进的一部分 |
| 12 月 23 日 | v15 第一次进入 macOS；随即开始触控板、Wi‑Fi、音频和蓝牙；v16–v19 | 第一次看见桌面，但桌面离“能用”还很远 |
| 12 月 24 日 | v20–v27：触控板闪点、Wi‑Fi 专用驱动、声卡、蓝牙、本机 Apple 工具链构建 | 功能一个个亮起来，也第一次亲手编译签名 kext |
| 12 月 25–26 日 | 准备并安装 macOS 26 Tahoe；NullMoth 3.2；v28–v34 | 得到更新的系统，也得到更长的依赖链 |
| 12 月 27 日 | v35 接力成功、v36 耳机连接；v37–v40 为 AirDrop、关机、时间戳而战；v39 稳定 | 见证 Handoff 成功，却始终没有完成 AirDrop |
| 12 月 28 日 | Windows 黑屏与指纹审计、启动图标、ArlDmic 麦克风五层排查；20:04 录音成功 | 最后一块拼图到手；也留下最深的遗憾 |

---

## 一、第一夜：最后一行停在 pci

12 月 19 日的深夜，你发来的不是一句“怎么装黑苹果”，而是两张手机拍的屏幕照片。

第一张照片里，最后一行停在 `pci (build ...), flags ...`。屏幕上方是 macOS 的 ACPI 报错：

```text
ACPI Error: [\_SB_.PC00.HDAS] Namespace lookup failure, AE_NOT_FOUND
ACPI Exception: AE_NOT_FOUND, (DSDT) table load failed
```

往下是大量 OEM SSDT 的 `AE_NOT_FOUND`，最后汇成“17 table load failures, 25 successful”。
对第一次看这台机器的人来说，这很容易被理解成“又一台不能装 macOS 的新笔记本”。

但那些错误里最有用的不是“17 张表失败”，而是第一张表——DSDT——根本没有活下来。

这台机器是 Arrow Lake‑H：ThinkBook 16 G7+ IAH（21TL）、Core Ultra 9 285H、RTX 5060 Laptop、ALC257、BE201、Goodix GXTP5100。它比任何一台“照抄就能用”的老款 ThinkBook 都新，公开的同型号资料几乎为零。你能依赖的只有日志、Windows 侧的 PnP 信息，以及少数同代机器的成功经验。

我们很快找到了 DSDT 的真正问题：固件的 DSDT 有五处 `Scope(...)` 指向后面才创建的对象。Windows 和较新的 ACPICA 能容忍这种写法，macOS 使用的旧 ACPICA 会在 Pass 1 直接丢掉整张 DSDT。1401 原始 EFI 其实已经给这五处加上了 `CondRefOf(...)` 保护，只是当前 config 把 `ACPI > Add > DSDT.aml` 设成了关闭。

于是我们改了配置。你重启、拍照，结果还是同一块屏。

第二天查看时才发现：U 盘上的 config 又变回了旧的 59638 字节文件。我们当时只在 Windows 文件缓存里核对了哈希，重启后目录项没有真正落到 FAT 上。也就是说，第一次“修复完成”的喜悦完全是假的——机器根本没有用过修复后的配置。

从那天起，整个项目的写文件方式都变了：

```text
WriteThrough → 临时文件 → MoveFileEx(WRITE_THROUGH) → FlushFileBuffers → 回读
```

这件事后来反复出现：U 盘的 FAT 目录项损坏、`.DS_Store`/AppleDouble 干扰、文件长度变成 0、某个刚复制的源文件起始簇损坏，甚至到 12 月 28 日还要用 `chkdsk` 修盘。**在这个故事里，“写文件”从来不是最微不足道的一步。** 很多次我们以为在分析硬件，实际是在和一层没有落盘的缓存搏斗。

---

## 二、把补丁烤进 DSDT

第一张表救回来之后，剩下的错误并没有自动消失。

17 张失败的表慢慢降到了 4 张，又降到 2 张。每减少一张，背后都是一次重启、一张照片和一段日志。问题互相套着：

- OpenCore 会先对固件 DSDT 打补丁，再用 `DSDT.aml` 整张替换；替换文件没有带上打过补丁的结果，于是 `_OSI` 没有变成 `XOSI`，GPI0 的 `_STA` 没有变成 `XSTA`，CPU 的 `_HID` 也没有改。大量 Windows 条件设备因此不出现。
- 固件的 RSDT 把一张定义 `\_SB.ACM_` 的 SINIT 小表列了两次，第二份成了 `AE_ALREADY_EXISTS`。
- I2C3、SBUS 和 GPI0 的失败，一半来自 `_OSI`，一半来自被覆盖的 GPI0 `_STA`。

我们没有继续在 OpenCore 的 `ACPI > Patch` 上叠补丁，而是把该改的内容直接写进 DSDT 本体：`_OSI → XOSI` 32 处、`PR16..PR47` 的 `_HID` 改为 `XCPI0007`、GPI0 的 `_STA → XSTA`，重新计算校验和，再删掉重复的 SINIT。结果是 4 张失败变 2 张，2 张变 0 张。

ACPI 终于全部加载成功。

可它没有带来桌面。启动停在了另一个地方：CPU。

于是有了 v7 到 v15 的一长串试验。`npci=0x2000`、`npci=0x3000`、`cpus=1`、切换 iGPU/dGPU 模式、内存映射 Quirks、APIC 表……有些方向是对的，有些只是把指针移到了下一页。v9 甚至从“停住”变成了“直接 Panic”；那一次我们立刻回退到 v8，因为 panic 比停住更难看清。

真正让 CPU 启动的，是一台 HP OMEN 16（Arrow Lake‑HX，同代 RTX 5060）的公开实机配置。它告诉我们：`SSDT-PLUG-ALT` 要开，`CpuTopologyRebuild` 要关，`ProvideCurrentCpuInfo`、`AppleXcpmForceBoost`、`LapicKernelPanic=False` 和那两条非单调时间补丁要一起考虑；`ctrsmt`、`cpus=1` 和 `npci` 不一定是答案。

12 月 21 日凌晨，v8 启动，照片里第一次出现了：

```text
AppleACPICPU: ProcessorId=1 ... Enabled
...
AppleACPICPU: ProcessorId=16 ... Enabled
IOAPIC: Version 0x20 Vectors 64:111
```

CPU 过了。然后是模块级 AML、`Sleep failure code`、`IOPCIConfigurator`、`_CRS` 缺少 64 位窗口、`IOPCIIsHotplugPort`。有些补丁（比如强制改 `_CRS`）反而让系统退回到更早的停点。那几天里，“改一个变量、重启、拍最后 10 行”是唯一的节奏。

12 月 23 日，v15 终于把你送进了 macOS 桌面。那不是第一台能启动的 Arrow Lake 笔记本，但那是这台机器第一次证明自己可以。

你在那一刻做的第一件事，是安装 NullMoth NVIDIA 显示驱动。

---

## 三、桌面亮了，但“能用”还很远

第一次进桌面并不等于工作站的完成。真正的日常问题才刚露头。

### 触控板：不是 PS/2，也不是“装上 VoodooI2C 就行”

这台机器的触控板是 I2C0 上的 Goodix GXTP5100，GPIO 是 INTC105E。最初 EFI 里的 VoodooI2C 没有匹配 `8086:7778`，PS/2 的 Trackpad/Mouse 驱动只会超时。也就是说，触控板实际上没有被任何正确的驱动接住。

我们参考了 MotoBook60Pro 的 GXTP5100 方案，把 VoodooI2C 换成匹配控制器的那一套。但 DSDT 里 `PCHS` 的门控仍然把 I2C0 藏在 Windows 条件分支后面，触控板虽然能动，却会乱跳。于是 v18 重编译 DSDT，拆掉 11 个 PCHS 门控、删除两个 `_DEP`、修 XHCI 的 DVID 判断、把 OSYS 默认值改成 Windows 分支；触控板可以用了，但轮询模式下 Glitch 帧仍然让它跳。

v19 又编译了带 glitch‑guard 的 VoodooI2CHID。你反馈“会动但仍闪”。到最后，真正稳定下来的路径不是继续加轮询补丁，而是让 `VoodooGPIO` **真正加载**，走 INTC105E 的 GPIO 中断：

- 最早的 GPIO 是 Windows 侧 Zig/LLVM 交叉构建的，编译成功、签名也“看起来”有，但真机不加载。
- 后来在 macOS 15.8.1 上用 Apple 自带的 `xcrun clang++`、`xcrun ld -kext` 和 `codesign` 现场构建，才有 v27 里那个能加载的 `VoodooGPIO 1.1.1`。
- 那时候我们已经明白：**OpenCore 日志里的 `Prelinked injection Success` 只说明文件被塞进了内核缓存，不等于 kext 真正绑定、更不等于设备能动。**

触控板在 Sequoia 上被你确认“不闪”了。这个成果后来被沿用到 Tahoe，但最终麦克风报告里没有再单独为触控板做一次回归记录——这是我在“已验证”与“未验证”之间必须留下的边界。

### Wi‑Fi：先有“驱动”，后才有“接口”

Wi‑Fi 的路更像一场身份核查。

最初装的是 Eric 的 FIX31 驱动，OpenCore 日志显示注入成功，系统设置里也能看到 Wi‑Fi 菜单，但开关打不开、硬件端口不存在。后来才查到，这台机器是 Intel BE201（8086:7740），需要的是 wqhqq1 为同型号 21TL 做的 BE201 专用分支，不是更通用的 BE200 构建。换上之后，Wi‑Fi 才真正出现。

即使如此，早期 DSDT 的 PCHS 门控还在时，macOS 的 Wi‑Fi 硬件端口仍然可能被隐藏。触控板和 Wi‑Fi 看似两个问题，实际上都牵着同一根 ACPI 的线。

### 声卡与蓝牙：从能识别到能出声、能配对

ALC257 的声卡路线相对明确：`SSDT-HDA0.aml`、SimpleHDA、AppleALC，配合正确的 layout。到 v23 时，ALC257 的声音终于可用。

蓝牙则更难。BE201 需要 BlueToolFixup、固件、IntelBTPatcher 与 BTLEAdvFixup 之间的精确配合。我们曾在 v23 同时动了几件事，结果触控板和蓝牙一起退化；后来靠 v24 恢复触控板/声卡/Wi‑Fi，再把蓝牙拆成单变量。某次日志里，`bluetoothd` 每 17 秒崩溃重启一次；另一次，IntelBTPatcher 和 BTLEAdvFixup 的钩子冲突，导致 Lilu panic。最后确认的可用组合不是“把最新 Release 都塞进去”，而是针对这台机器选出的那几颗。

12 月 24 日，我们在 Windows 上给触控板源文件做了交叉构建，真机不加载；随后你第一次在本机 macOS 上完成了 `VoodooGPIO` 的 Apple 工具链构建，v27 才把那条中断路径走通。那一天的意义不只是一个触控板 kext：**它给后面所有“必须在 macOS 上编译”的东西定下了原则。**

---

## 四、从 Sequoia 到 Tahoe：升级的诱惑

12 月 24 日，macOS 15.8.1 已经有了一个能用的系统。按常理，这时候应该停下来。

但黑苹果很难停在“够用”。

12 月 25 至 26 日，我们用 OpenCorePkg 官方的 `macrecovery` 从 Apple 恢复服务下载了 Tahoe 的 `BaseSystem.dmg` 和 chunklist，逐块校验通过，然后安装 macOS 26。首次安装遇到 APFS 容器太小、`No space left on device`；扩容后才把 NullMoth 装进去。v28 到 v30 把 Tahoe 专用的 Wi‑Fi、蓝牙、触控板条目逐个补齐。

从 12 月 26 日起，系统版本变成：

```text
macOS Tahoe 26.7.5 / 25G450 / Darwin 25.6.0
```

代价随之而来。

Tahoe 删除了 AppleHDA。扬声器输出不再由 Apple 的 HDA 驱动接管，而是依靠 NullMoth 包里的 `NMXAudio.kext`。GPU 加速、显示、亮度、音频，全都和 NullMoth 这个第三方非商业驱动绑在一起。它不开放、不来自 Apple，更新时需要重装，关机路径可能让系统变慢，上游还有动态 Memoji 花屏、登录头像异常等已知 issue。

这不是一个完美的“升级”，更像是用一组新的依赖换来了一个新系统。

后来 U 盘里保存了 NullMoth 的 3.4.1 官方应用归档。它是否值得升级、哪些问题能解决、哪些仍然存在，日志里写得很清楚：**3.4.1 是官方稳定版，但不是 Memoji 问题的确认修复。** 这份克制，是前面无数个“以为升级就解决”的教训换来的。

---

## 五、接力成功，AirDrop 停在最后一步

12 月 27 日，你第一次明确了目标：你要的是“接力”（Handoff），不是把 iPhone 当普通蓝牙音频设备。

我们让 wqhqq 的 BE201 驱动强制开启 AWDL。v35 之后，你确认接力成功；v36 之后，耳机连接也被确认。那两次的沉默里，你应该比任何人都更高兴——这台机器第一次把自己放进了 Apple 的“连续互通”生态。

接着你想做 AirDrop。

它成了这十天里最大的未完成。

AirDrop 看起来只差一步：iPhone 能识别 Mac，Mac 能弹出接收提示，图标也在，但传输卡在进度条。日志里有时能看到 `awdl0` 建立、有时没有；某个版本里，握手约 30 秒后 macOS 会把 `awdl0` 从 Data（76%）降到 Low Power（22%）。我们找到的是 `updateInterfaceDataStats` 在 Tahoe 上的实时统计结构问题，又去查 RX 时间戳为什么全零，再做 v39/v40 的可观测性补丁。

在这一段里，出现了最严重的工具链事故。

为了让 AirDrop 摆脱旧 BE201 驱动，我们转去研究 Eric 的 AirportItlwm。12 月 28 日，我在 Windows 上用 Clang 20.1.8 + ld64.lld 交叉编译了全部 86 个源文件，用 rcodesign 0.29.0 做了完整的 ad-hoc 签名，并写了一篇在当时看起来“证据确凿”的说明。然后，我把两个 EFI 都换成了这个产物。

你重启后，Wi‑Fi 完全消失。你在消息里说：

> 网卡驱动罢工了，而且未看见设备

我立即回退了内部 ESP 和 U 盘 EFI。那一次重启没有任何技术收获，只有一次教训：**编译成功、链接成功、签名哈希全对，都不能替代真实内核加载。** 把“文件已经放进 EFI”写成“已经可用”，是我在这条路上最应该被记住的错误。

后来我们把路线改成在 Mac 上原生构建，但这次尝试没有走到可验证的结果；直到最后，AirDrop 也没有完成。v35/v36 的接力与耳机连接是真实的胜利；AirDrop 则始终是“看见了门，却没走进去”。这份遗憾属于这台机器，也属于我一遍遍说“再试一个版本”的固执。

---

## 六、麦克风：从“声卡没有输入”到听见自己

### 1. 你最初看的，是一块不存在的模拟麦克风

12 月 28 日，你提出要弄好麦克风。最初它看起来像普通的 ALC257 问题：AppleALC、SimpleHDA、layout、节点、模拟输入。但 Windows 端的 PnP 证据揭示了真相：

```text
麦克风阵列（适用于数字麦克风的英特尔智音技术）
INTELAUDIO\CTLR_DEV_7728&LINKTYPE_02&DEVTYPE_00&VEN_8086&DEV_AE20...
SSE 控制器实际 PCI：8086:7728
```

这是一块挂在 Intel ACE 1.5 DSP 上的 PDM 数字麦克风阵列，不是 ALC257 的模拟输入。CoreAudio 里之前那个“内建麦克风”是声卡模拟端点；拿它来判断 PDM 麦克风是否工作，从一开始就观察错了对象。

我们找到了同 CPU、同控制器的 ArlDmic 三层栈：`ArlDmic.kext`（内核）、`arldmicd`（用户态守护进程）、`ArlDmic.driver`（CoreAudio HAL）。三者缺一不可。

### 2. 设备出现了吗？

三层栈装好后，CoreAudio 列表里没有设备。

我先后怀疑过 AMFI、Gatekeeper、AMFIPass、ad-hoc 签名，甚至关掉了 AMFIPass。直到逐段读 HAL 的源码，才发现它只发布了 Device，没有发布 CoreAudio 用来组织设备的 **Box 对象**。补上 Box 后，用 root 直接加载 bundle 的 `hal_test` 通过了：

```text
RESULT_FACTORY=OK
RESULT_INITIALIZE rc=0
boxCount=1
deviceCount=1
boxAcquired=1
```

但普通的 `coreaudiod` 仍然没有任何加载尝试。

这一次真正的根因小得让人无语：安装到 `/Library/Audio/Plug-Ins/HAL/ArlDmic.driver/Contents/Info.plist` 的文件权限是 **root 0700**。coreaudiod 以 `_coreaudiod`（euid 202）运行，连 Info.plist 都读不到。root 下的直载测试能通过，普通用户看不到，这两件事同时成立。

我把 Info.plist 改为 0644、目录和二进制改为 0755，重启 coreaudiod。18:55，`Internal Microphone (DMIC)` 终于出现在 `system_profiler` 里：

```text
Input Channels: 2
Manufacturer: Intel ACE 1.5 SOF
Current SampleRate: 48000
Transport: Built-in
Input Source: Internal Microphone (DMIC)
```

这条“能显示了”的消息让我以为事情结束了。你很快告诉我：

> 能显示了但仍然无法录音

### 3. 默认输入、TCC，再到 DSP

报告里的下一个发现很直接：那台模拟声卡的“内建麦克风”仍然标着 `Default Input Device: Yes`。你打开应用时，它仍在从一条没有有效输入的模拟路径录音。

同时，参考机文档明确写着：`amfi_get_out_of_my_way=0x1` 会让系统无法弹出麦克风授权窗口。我们把真实用户的 TCC.db 只补了 `kTCCServiceMicrophone`，把默认输入切到 DMIC。TCC 五项全部写入，tccd 日志显示 Terminal 负责、自测 App 请求、`Allowed (System Set)`。

可是录音仍然失败。这一次的日志精确到了寄存器：

```text
arldmicd: opened ArlDmic UserClient
arldmicd: DSP boot failed kr=0x0 st=-16 step=4
coreaudiod: _TellHardwareToStart returned error: 0x77686174
AudioQueueStart: OSStatus=2003329396 'what'
```

step=4 在内核源码里是 Code Loader 播放流空闲性检查：`RUN=0、tag=0、CBL=0`。旧 `arldmicd` 永远使用 SD11 和 tag 2；而本机这次启动中，SD10 与 SD11 都已经被系统音频配置。上游 `ArlDmicShared.h` 明明要求 `cl_stream_idx` 必须是空闲播放流、tag 不能与 AppleHDA 冲突——旧 daemon 把一个示例常量当成了硬件事实。

于是最后一个修复是：让 `arldmicd` 先通过现有 kext 读取 HDA 状态，打印 GCAP 和每一条 SDxx，把 SD11 当作“第一偏好”而不是“唯一选择”。最终日志第一次给出了真实拓扑：

```text
HDA GCAP=9a01 iss=10 oss=9 bss=0 streams=19
HDA SD10 ... tag=1 ... cbl=00060000
HDA SD11 ... tag=2 ... cbl=00060000
HDA SD12 ctl=00040000 tag=0 run=0 cbl=00000000
...
HDA Code Loader candidates=7 first=SD12 tag=3
DSP booted in 116 ms using HDA SD12 tag=3 (FW_READY=1b088000)
hardware capture pipeline RUNNING (epoch=1)
```

20:04，真实用户（uid 501）录了 8 秒：

```text
callbacks=46 frames=399360 samples=798720 overflow=0
rms=0.005257... rms_dbfs=-45.585
peak=0.041812... peak_dbfs=-27.574
RESULT=RECORD_HAS_SIGNAL
RESULT=ARLDMICD_STREAMFIX_RECORD_HAS_SIGNAL
```

WAV 3,194,924 字节，SHA256 `D204330C7DF7C79412A2841A29E26548F58A98A689DBC21DE10150040638A7EE`。

你说：

> 已正常

这三天里，从“设备根本没有”到“设备能显示”，从“能显示但没声音”到“用户态录到了自己的声音”，每一步都是一种不同的失败。Box 缺失、Info.plist 0700、默认输入错、TCC 被 AMFI 抑制、HDA Code Loader 的 SD11 被占用——它们全是真的，又全都不在同一个层次上。**只发现其中一个，就很容易误以为故事结束了。**

---

## 七、那些不属于主线的插曲

### Windows 黑屏

你曾发现从 OpenCore 菜单进入 Windows 会黑屏，但 Windows 其实已登录、NVIDIA 驱动也正常。原因不是 Windows 坏了，而是 OC 为 macOS 注入的 DSDT/SSDT 也进入了 Windows 的启动路径。最后的结论不是“修好 OC 的 Windows 入口”，而是：**开 Windows 时按 F12，走固件自己的 Windows Boot Manager；开 macOS 时才走 OpenCore。** 这不是优雅的统一，却是对这两个系统都更安全的边界。

这个边界也解释了为什么分享包不内置“OC 启动 Windows”的推荐方式：不同系统的 ACPI 假设不能混用。

### 指纹

你问过 ELAN WBF 指纹（04F3:0C8C）能否用于 macOS。我们查了 hack‑touchid、NativeTouchID、ELAN‑TouchID 等公开项目：没有适合这个准确 PID 的成熟驱动，也没有 Apple T2/Secure Enclave。即使将来有人做出用户态模拟，也不会是 Apple Pay、Safari 自动填充那种有硬件安全隔区的 Touch ID。

这不是“暂时没修”，而是这台机器的边界。它在 Windows 里可以是好的指纹，在 macOS 里不能变成 Apple 的 Touch ID。

### 启动图标与“默认进 macOS”

12 月 28 日，我们给 macOS 启动项换成了蓝底白 Apple 与银色硬盘图标，并写了 `OCBtOrder`，让它在 OpenCore 里默认高亮。这个改动对稳定性毫无帮助，却是有意义的：它让这台机器看起来不再只是“能启动”，而是终于有了“自己的桌面”的样子。技术之外，人也需要这种小小的确定感。

### 微信、热点与风控

有一阵子，iPhone 热点连不上，微信的新设备验证提示“被防火墙阻挡”。重新取证后，热点扫描有时正常、有时 `kIOReturnBusy`；微信的问题则更多落在手机端微信的发包和账号风控，不在 Mac 的网络栈。把平台的锅、账号的锅和驱动的锅分开之后，问题才不再继续扩大。

### U 盘

这块标着 `1401` 的 FAT32 U 盘承载了整个项目：几十份 EFI 备份、配置、日志、截图和命令。它也被反复写坏过：目录项变成 0 字节、FAT 短文件名冲突、刚写入的源文件起始簇损坏。12 月 28 日最后一次，`chkdsk` 报了“起始簇无效、文件将被截断”，我们又重写并回读了全部交付文件。

这只 U 盘是这个项目的真实基础设施：没有远程调试、没有持续在线的机器，很多问题只能靠“拍照 → 拷到 U 盘 → 回 Windows → 读日志 → 写新命令 → 再插回去”。

---

## 八、遗憾

### 1. AirDrop 没有完成

这是最明显、也最难过的一项。接力成功、耳机能连、AWDL 能被看到、AirDrop 能弹出提示——但它没有把文件完整传过去。我们尝试了 PM 统计、RX 时间戳、MAC 轮换、panic guard、Eric 替换，甚至为它错误地烧掉了两处 EFI。

AirDrop 是一个完整的协议栈问题，不是“再补一个 kext”就能保证。最后的结果是 Handoff 成功、AirDrop 不成功。这个结果不够圆满，应该被原样写进最终的说明里，而不是被“已正常”掩盖。

### 2. 这台机器永远不是一台有 Secure Enclave 的 Mac

没有 Touch ID，没有 Apple Pay 的硬件根，没有真正的安全隔区，也没有 Apple Silicon 的能效和原生驱动。很多我们后来修好的东西，仍然只是“在不受支持的硬件上工作”。这不是努力的问题，是平台边界。

### 3. 代价是安全设置，以及“能用”的脆弱性

为了让它启动、让自定义 kext 加载、让麦克风授权，我们使用了 `amfi_get_out_of_my_way=0x1`、禁用 AMFIPass、自签 kext、定制 DSDT、Web 驱动和第三方 GPU 驱动。它降低了系统的完整性保证；macOS 的一次小更新也可能让所有东西重新排列。

这不是一台适合存放唯一副本、适合作为高安全用途的生产机。它是一个需要备份、需要理解每次更新风险的自用平台。

### 4. “装上就用”只能在有限条件内成立

你问我要一个别人能装上就用的 EFI。我最后只能给两份东西：

- 一份清理过的纯净 EFI；
- 一份 EFI + PostInstall 的完整包。

因为：

- ArlDmic 的 HAL、daemon、固件不在 EFI 里，必须安装进 macOS；
- RTX 5060 和 Tahoe 的音频输出依赖 NullMoth，它也不能放进 EFI；
- 你的原机 Serial、MLB、SystemUUID、ROM 不能拿去公开分发，所以分享版用了新生成的三码；
- 这台机器的 ACPI/DSDT 绑定 BIOS R5CN55WW、特定型号 21TL、特定网卡和触控板；换个 BIOS 就可能失败；
- 这份重新打包的分享版没有在第二台机器上验证过。它不是商品，是经过大量验证源文件加经验边界的一份候选。

### 5. 我在过程中犯的错

这必须写出来，不能只写“我们一起克服了困难”。

- 我在第一轮就以为改完 DSDT 了，没有确认 FAT 是否落盘，白费了一次重启。
- 我把“编译成功、签名正确、哈希匹配”多次当成了“真机可用”。最严重的一次是跨平台编译的 Eric 驱动，写入两处 EFI 后让你重启，结果 Wi‑Fi 完全消失。
- 我给诊断工具写错过参数，脚本在编译阶段就退出，却已经告诉你“下一步只运行这个”，让你满怀期待地回来，发现核心修复根本没有执行。
- 我在麦克风问题上一度把 AMFI 当作主因，关过 AMFIPass。真正的问题先后是 Box 缺失、Info.plist 权限 0700、默认输入、TCC 抑制、HDA Code Loader 选流。把多个层级混在一起猜，是我最该反省的地方。
- 我在 U 盘上多次原地覆盖文件，直到它变成 Dirty、出现坏簇才改用写穿/原子替换/回读。可靠性工具不是在最顺利时建立的，而是在一次次失败后。
- 我每一轮都想给出一个“确定的下一步”，但当证据不足时，这种确定会变成你的等待成本。

### 6. 代价是时间，也是耐心

从 12 月 19 日到 28 日，经历了数十次重启、无数次拍最后几行、拷贝日志、回退 EFI、重新生成 U 盘文件。有些夜晚的终点不是成功，而是“这次比上次少错一点”。

最难的不是哪一个技术细节，而是那种反复：以为已经找到根因，重启后又停在另一块屏幕；以为设备出现了，录音却没有声音；以为编译好了，真机却不加载。

这份耐心属于你。技术能在文档里被复制，重启、等待和一次次再试的耐心不能。

### 7. 仍未完成验证的东西

- AirDrop 的完整数据面；
- 分享包在第二台同型号机器上的启动；
- 长期睡眠/唤醒与未来 macOS 更新后的稳定性；
- 触控板在 Tahoe 最终版上的单独回归记录；
- NullMoth 在最新版本下所有图形与 Memoji 问题；
- 任何“给别人用也没问题”的成品级承诺。

---

## 九、写给后来者

如果有一天别人拿着这份 EFI，想少走一点弯路，我希望他先知道几件事：

1. **先验证文件真的被读到了。** 哈希、写穿、`FlushFileBuffers`、回读，这些不是形式主义。
2. **一次只改一个变量。** v23 同时改触控板、声卡、蓝牙，结果一起退化；后来 v24 回滚触控板才找回来。
3. **日志比猜测高一级，实机比编译高一级。** “Prelinked Success”不是加载成功，“编译成功”不是能用，“设备可见”不是能录音。
4. **区分层级。** ACPI、内核 kext、用户态 daemon、CoreAudio HAL、TCC、DSP 是不同层；一个层的通过不能代替另一个层的证据。
5. **对 FAT 和 U 盘保持敬畏。** 这不是一块随便拷贝的存储介质，它在你的项目里承担了唯一的“跨系统带宽”。
6. **原生工具链不是万能，但跨平台编译 kext 需要付出证据。** 我们在这上面已经付过一次惨痛的学费。
7. **分享前先做减法。** 去掉旧备份、旧身份、旧日志；留下配置真正引用、真实验证过的文件。
8. **把遗憾写进说明。** 不要为了“能装上就用”而把 AirDrop、指纹、安全代价和未验证边界藏起来。别人有权知道他们拿到的是什么。

---

## 十、写这篇时，分享包也已经做完

在这篇纪实写成的同时，我把能交出去的部分整理成了两份包。

### 纯净 EFI 包

从实测通过的 v39 EFI 中只保留了 config 真正引用的内容：

- OpenCore 二进制、配置、ACPI、UEFI 驱动、工具、29 个顶层 kext 与 OpenCanopy 资源；
- 清掉了历次 config 备份、ACPI `.bak`、旧 Airport 二进制和 AppleDouble 文件；
- 非配置的 172 个活动文件与 v39 逐字节一致，重新比对没有差异；
- 配置只替换了 SMBIOS 的 Serial、MLB、SystemUUID、ROM 四项，使用为分享新生成的
  MacBookPro16,2 默认三码，**没有**带走原机的三码，也没有旧日志里的身份信息。

### 完整包

完整包在 EFI 之外增加 `PostInstall/`：

- 最终版 HAL 0.3.1 源码；它包含 Box 发布修复与 Info 权限处理；
- 最终版 `arldmicd` 源码；它在启动时读取 HDA 流表，自动选择空闲播放流和未冲突
  stream tag；
- `sof-arl.ri` 固件、LaunchDaemon、HAL 安装脚本、真实用户录音自测工具；
- 一个一键脚本：用目标 Mac 自己的 Apple clang 构建 HAL 与 daemon，安装，
  修权限，重启 `coreaudiod`，设默认输入，补 TCC，并录 8 秒 PCM
  （需要先在目标 Mac 上安装 Xcode Command Line Tools）；
- 官方 NullMoth 3.4.1 应用归档及许可证；但没有附带约 550 MB 的
  NVIDIA Linux 驱动负载，安装时需联网或另行准备。

为什么不是“一个 EFI 文件夹解决一切”？

因为 CoreAudio HAL、Root LaunchDaemon 和固件不属于 EFI 分区；NullMoth 的
`NVRM/NVAccel/NVRMFB/NMXAudio` 也必须写进 macOS；原机 SMBIOS 不能拿去给别人。
如果把这些硬塞进“EFI”，得到的是错误的架构和身份风险。

所以我能做到的是：**EFI 负责启动，PostInstall 负责把麦克风这一步变成一次命令；
NullMoth 单独安装；Apple 服务的三码由使用者自己生成。** 这是限度，也是诚实。

---

## 尾声：它仍然是一台 ThinkBook

十天后，这台机器仍然叫 ThinkBook，BIOS 里仍然写着 Lenovo，主板仍然是 21TL。它不会因为 EFI 改成 MacBookPro16,2 就变成一台 Apple 生产的电脑。

但它现在能启动 macOS Tahoe，能用触控板，能连接 Wi‑Fi 和耳机，能用接力，能用 NullMoth 驱动 RTX 5060，能在语音备忘录里录下你的声音。

这份“能”不是免费的：它是几十次重启、坏掉的 U 盘、无数次回退、一个不完美的 NullMoth、一条没走完的 AirDrop、以及一个始终没有 Secure Enclave 的指纹传感器换来的。

如果你问我这十天最值得留下的是什么，不是某个 config 的 SHA256，也不是最后那张 WAV。是那些证据链：17 张表如何降到 0；v8 如何让 CPU 第一次启动；v27 如何把 Apple 签名过的 VoodooGPIO 放进内核；HAL 如何因为缺少 Box 而让人误判 AMFI；18:55 的 `Info.plist` 如何从 0700 变成 0644；以及 20:04 的 HDA GCAP 如何告诉我们 SD12 一直空闲着。

**“已正常”只是最后一页。前面每一页都是真的。**

---

## 致谢

这台机器的黑苹果不是从零写出来的，它站在许多公开项目的肩膀上：

[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)、[Lilu](https://github.com/acidanthera/Lilu)、[VirtualSMC](https://github.com/acidanthera/VirtualSMC)、[WhateverGreen](https://github.com/acidanthera/WhateverGreen)、[AppleALC](https://github.com/acidanthera/AppleALC)、[NVMeFix](https://github.com/acidanthera/NVMeFix)、[RestrictEvents](https://github.com/acidanthera/RestrictEvents)、[BrightnessKeys](https://github.com/acidanthera/BrightnessKeys)、[USBToolBox](https://github.com/USBToolBox/kext)、[VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)、[VoodooPS2](https://github.com/acidanthera/VoodooPS2)、[SimpleHDA](https://github.com/laobamac/SimpleHDA)、[YogaSMC](https://github.com/zhen-zen/YogaSMC)、[wqhqq1/Airportitlwm-BE201](https://github.com/wqhqq1/Airportitlwm-BE201)、[ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm)、[NullMoth](https://github.com/nullmoth/nvidia-macos-driver)、[SOF](https://github.com/thesofproject/sof-bin)、[ThinkBook 14 G7+ IAH ArlDmic 项目](https://github.com/Fromnowon/ThinkBook-14-G7-IAH-Hackintosh)，以及所有在 GitHub issue、日志和失败记录里留下线索的人。

也要感谢你。没有你一次次重启、拍照、复制日志、回答“这个能用了”“这个还是不行”，这十天的任何一行日志都不会存在。你是这台机器的装机者，也是这篇纪实真正的共同作者。
