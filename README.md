# Kernel_Xiaomi_SM8250_A15

面向 **小米 11X / POCO F3 / 红米 K40（`alioth`）** 的 MIUI / HyperOS 内核。基于 [LineageOS 22.1 的小米 sm8250 内核](https://github.com/LineageOS/android_kernel_xiaomi_sm8250)，只保留一台机器、只编一种显示栈、不注入任何 root 框架，并且把电量卡 1% 的问题在驱动层修掉了。

一句话选型建议：**想要一个能长期当官方内核替代品、随时能自己复现编译的 alioth 内核，用这个；想要 root、想要多机型、想要一键刷机脚本，这个仓库不提供。**

| 项目 | 值 |
|---|---|
| 内核版本 | 4.19.325（与上游 `lineage-22.1` 完全一致，未改版本号） |
| 平台 | 高通 SM8250 / kona，ARM64，8 核 |
| 机型 | `alioth`（小米 11X、POCO F3、红米 K40） |
| 基线 | LineageOS `android_kernel_xiaomi_sm8250`，fork 自 [@UtsavBalar1231](https://github.com/UtsavBalar1231/kernel_xiaomi_sm8250) |
| 分支 | `android15-lineage22-mod` |
| 编译入口 | `arch/arm64/configs/alioth_defconfig`（811 行，savedefconfig 形式） |
| 代码规模 | 74,825 个受版本控制文件：29,549 个 `.c`、26,321 个 `.h`、3,752 个 dts/dtsi |
| 许可 | GPL-2.0（见 `COPYING`） |

---

## 一、范围：是 / 不是

| 是 | 不是 |
|---|---|
| 只服务 `alioth` 一台机器 | 没有其它机型的设备树、defconfig 或构建矩阵 |
| 只走 MIUI / HyperOS 的显示与特性栈 | 没有可用的 AOSP 变体（AOSP 显示栈留在树里，但不参与编译；刷 AOSP 系 ROM 会黑屏） |
| 上游代码 + 小米特性代码，未塞第三方模块 | 没有 KernelSU / SukiSU / SUSFS / KPM，全树搜不到相关符号 |
| 单一 defconfig、单镜像、可复现 | 只有 7 个 `=m` 模块，其余全部内建，产物就是一份 `Image` |
| 只放内核源码 | 不含构建脚本与 workflow（已独立到 [kernel-build-scripts](https://github.com/VastCoreOS3/kernel-build-scripts)） |

正因为不含 root 框架，它可以当官方内核的平替直接刷，也可以配合 [APatch](https://github.com/bmax121/APatch) 使用。需要带 root 的版本，由构建仓库的 `with_mambosu` 开关在编译期注入。

---

## 二、源码是怎么拼起来的

这个树是“四层叠起来”的结构，理解分层比记单点特性更有用：

| 层 | 内容 | 位置 |
|---|---|---|
| AOSP 4.19 通用内核 | 调度、内存、VFS、网络协议栈等骨架 | `kernel/` `mm/` `fs/` `net/` `block/` `security/` |
| 高通 kona vendor 驱动 | 时钟、互连、IPA、CNSS、UFS、USB、电源、热管理 | `drivers/`（31,912 个文件） |
| techpack | audio / camera / display / video / data 独立打包的驱动 | `techpack/`（3,650 个文件） |
| 小米 MIUI 特性层 | 帧率提频、应用冻结、内存回收、功耗模型 | `drivers/xiaomi/`（约 3,300 行）、`drivers/staging/mi-reclaim/`、`drivers/staging/rtmm/`（合计约 1,350 行） |

几个值得知道的细节：

- **显示栈按配置二选一。** `techpack/display/Makefile` 里 `CONFIG_XIAOMI_MIUI=y` 时编 `msm-miui/`，否则编 AOSP 版 `msm/`。本仓库固定走 MIUI 分支，AOSP 那套只作为代码留存。
- **相机只启用小米那份。** `techpack/Kconfig` 提供 `TECHPACK_CAMERA_XIAOMI` 及 psyche / cas / tablet 变体，defconfig 只选 `TECHPACK_CAMERA_XIAOMI`。
- **小米特性层是编进内核的，不是模块。** `MIGT` 在帧绘制超时提频，`MILLET` 是 MIUI 应用冻结框架，`MI_FRAGMENTION` 是内存碎片模拟测试，`RTMM` 做运行时内存优化，`MI_RECLAIM` 做页回收；这些都要 `CONFIG_XIAOMI_MIUI` 才编译。
- **GKI 只是“留了个样子”。** `android/abi_gki_aarch64*` 符号表还在，但这是 vendor 内核，不走 GKI 启动链。

---

## 三、相对上游改了什么

> 说明：本仓库历史被压缩成了单一提交（`597e6a9`），`git log` 无法追溯改动过程。下表是拿工作树逐文件对照上游 `lineage-22.1` 分支、再读代码得出的结论，不是提交信息汇总。

| 改动 | 上游 | 本仓库 | 证据 |
|---|---|---|---|
| 机型裁剪 | 12 个 sm8250 机型的 dtbo（umi / cmi / apollo / cas / dagu / enuma / elish / lmi / munch / psyche / thyme） | 只剩 `alioth-sm8250-overlay.dtbo`，`dts/vendor/qcom/` 下也没有其它机型 dts | `arch/arm64/boot/dts/vendor/qcom/Makefile` |
| 机型开关 | `CONFIG_MACH_XIAOMI_SM8250` 统管全系 | `CONFIG_MACH_XIAOMI_ALIOTH` / `CONFIG_BOARD_XIAOMI` | 同上 + defconfig |
| 电池数据 | 指向 `umi_batterydata` | 指向 `alioth_batterydata`（FMT / GY 两颗 4520 mAh profile） | `alioth-sm8250.dtsi:535/610/680` |
| 触控 SPI 时钟 | 6 MHz | 10 MHz | `alioth-sm8250.dtsi:196` |
| 编译配置 | `arch/arm64/configs/vendor/kona-perf_defconfig`（742 行） | `arch/arm64/configs/alioth_defconfig`（811 行） | 两文件对比 |
| 新增能力 | 无 EROFS、无 F2FS 压缩、zRAM 非 ZSTD 默认、无小米相机 techpack | `EROFS_FS=y`、`F2FS_FS_COMPRESSION=y`、`ZRAM_DEF_COMP_ZSTD=y`、`TECHPACK_CAMERA_XIAOMI=y` | defconfig |
| 电量计逻辑 | 原始 QC 行为 | 新增低电高压平滑 + 快速掉电退出阈值 | `drivers/power/supply/qcom/qpnp-fg-gen4.c` |
| **未动** | — | `smb5-lib.c`、`qg-soc.c`、`scripts/mkcompile_h` 与上游**逐字节相同** | `diff` 校验 |

最后一行很关键：充电库和 SOC 计算库完全没动，说明“纯净”不是口号——修复只落在电量计的 SOC 跟踪环节，而不是到处打补丁。

---

## 四、核心改动：电量卡 1% 与低电断崖

`alioth` 用 PM8150B + `fg-gen4` 电量计。上游驱动在“低电量 + 大电流瞬间压降”场景下会把 SOC 直接压到 1% 甚至 0%，表现为**长时间卡 1% 然后突然关机**；反过来，开机瞬间的低压又可能被当成“电压极低”而进入快速掉电模式。修复思路来自 [@liyafe1997](https://github.com/liyafe1997/Xiaomi-fix-battery-one-percent)，本仓库落地为三处改动。

**1）低电高压平滑表**（`qpnp-fg-gen4.c:7040` 起，`fg_battery_soc_smooth_tracking()`）

```c
static struct LowSoc_HighVolt_Smooth lowsoc_highvolt_smooth[4] = {
	{0,    10},
	{3400, 30},
	{3500, 45},
	{3600, 60},
};
```

当 `batt_raw_soc == 0 && last_batt_soc > 1` 时，用 `time_since_last_change_sec / time` 取代默认的 `/60`；电压越高除得越多，SOC 下降被摊薄，避免“还剩 1% 却突然黑屏”。正常温区 / 大电流分支保持上游逻辑不动。

**2）快速掉电模式的退出阈值 3650 → 3700 mV**（`:1230` 附近）

电池电压回升到 3700 mV 以上就立即 `fg_gen4_rapid_soc_config(chip, false)` 退出 rapid SOC decrease，并复位 `vbatt_low`。上游只在低于截止电压时进入该模式、没有这个提前退出点，一次瞬时压降之后 SOC 就再也回不来。

**3）调试开关默认打开**（`:361`）

`fg_gen4_debug_mask` 从 `0` 改成 `FG_STATUS | FG_FVSS | FG_POWER_SUPPLY`，另外加了若干 `pr_info`（平滑入口、`vbatt_scale_mv`、`hw_country` 等）。

副作用要说清楚：**dmesg 会明显变吵**，高频路径上的打印有轻微开销。排障时是优点，日常使用可以 `dmesg -n 3` 降噪，或者把默认值改回 0 自己重编。

局限：这组表值是按 `alioth` 的 4520 mAh 电池 profile 调的，换电池、换机型不要照抄。

---

## 五、编译配置要点

`alioth_defconfig` 是 `savedefconfig` 产出的**差量**配置：没出现的开关一律取 Kconfig 默认值，所以不要用“没看到就等于关”的方式读它。

| 类别 | 关键开关 | 说明 |
|---|---|---|
| 调度 | `PREEMPT`、`SCHED_WALT`、`SCHED_TUNE`、`SCHED_CORE_CTL`、`CPU_BOOST`、`schedutil` | 高通 WALT 调度 + 交互提频 |
| 内存 | `MEMCG`(+SWAP)、`ZRAM`(默认 ZSTD)、`ZRAM_WRITEBACK`、`BALANCE_ANON_FILE_RECLAIM`、`HAVE_USERSPACE_LOW_MEMORY_KILLER` | zRAM 后端可选 lz4 / lz4hc / lz4kd / zstd（`lib/lz4kd/` 已在树内，仅默认未启用） |
| 存储 | `EXT4`、`F2FS`(+压缩)、`EROFS`、`EXFAT`、`SDCARD_FS`、`FUSE`、`OVERLAY_FS`、`INCREMENTAL_FS` | F2FS 默认带 realtime discard（沿用上游，非本仓库改动） |
| 外设 | `USB_SERIAL` 全套（CH341 / CP210X / FTDI / PL2303 / OTI6858 / TI / SPCP8X5 / QT2 / UPD78F0730）、`CAN` + 8 个 USB-CAN 驱动、USB gadget configfs | 串口板、CANable 这类调试设备可直接用 |
| 网络 | netfilter/iptables 全量、`WIREGUARD`、L2TP / PPTP、IPA3、CNSS2(QCA6390) | WireGuard、串口、CAN 上游已有，不是本仓库加的 |
| 安全 | SELinux + SMACK + AppArmor、`DM_VERITY(+FEC)`、`FS_VERITY`、`STATIC_USERMODEHELPER="/system/bin/micd"` | 与 MIUI 的启动校验链对齐 |
| 调试 | `DEBUG_INFO`、`KALLSYMS_ALL`、`PANIC_TIMEOUT=-1`、`CC_WERROR`、CORESIGHT 全套 | panic 后不自动重启，方便抓现场 |

产物形态：7 个 `=m`（WIL6210、WIGIG Sensing、MSM_11AD、DVB_MPQ 系列、MSM_RDBG、LLCC_PERFMON），其余全部 `=y`。换句话说，**日常使用时没有内核模块依赖，一份 `Image` 就是全部**。

---

## 六、`/proc/config.gz` 报的是原厂配置

`kernel/Makefile:132` 有一段特判：`CONFIG_MACH_XIAOMI_ALIOTH=y` 时，`config_data.gz` 被强制指向 `arch/arm64/configs/alioth_stock-defconfig`。

那份文件是 6,499 行的完整 `.config`，头部写着 `Linux/arm64 4.19.157`、`clang version 10.0.7 for Android NDK`——也就是 **MIUI 原厂内核的配置快照**，包含 `CONFIG_MIHW=y`、`CONFIG_PACKAGE_RUNTIME_INFO=y` 等原厂项。

结果就是：上层读 `/proc/config.gz` 看到的是原厂配置，而不是你实际编出来的配置。这是刻意的兼容处理，但意味着**不要用它核对本仓库编了什么**——要看真实配置，直接读 `alioth_defconfig`。

---

## 七、目录地图

```
arch/arm64/configs/alioth_defconfig          # 真实编译配置（savedefconfig）
arch/arm64/configs/alioth_stock-defconfig    # 对外“冒充”原厂的配置（见第六节）
arch/arm64/boot/dts/vendor/qcom/alioth-*     # 唯一保留的机型设备树
arch/arm64/boot/dts/vendor/qcom/Makefile     # dtbo 只留 ALIOTH 一条
drivers/xiaomi/                              # MIGT / MILLET / fragmention / pcost
drivers/staging/{mi-reclaim,rtmm}/           # MIUI 内存优化
drivers/power/supply/qcom/qpnp-fg-gen4.c     # 电量修复所在（7,809 行）
techpack/display/                            # MIUI 与 AOSP 两套显示栈，按配置二选一
techpack/camera-xiaomi/                      # 唯一启用的相机 techpack
kernel/Makefile                              # config_data.gz 的替换逻辑
build.config.*                               # 工具链与产物描述（clang r416183b、LLVM=1）
```

---

## 八、编译

构建逻辑全部在 [**VastCoreOS3/kernel-build-scripts**](https://github.com/VastCoreOS3/kernel-build-scripts)，本仓库只提供源码。

**GitHub Actions（推荐）**

在构建仓库 Run workflow “Build Alioth Kernel”，三个参数：

| 参数 | 默认 | 说明 |
|---|---|---|
| `kernel_ref` | `android15-lineage22-mod` | 本仓库的分支 / tag / commit |
| `with_mambosu` | `true` | 是否集成 MamboSU（hookless KSU） |
| `make_zip` | `true` | 是否额外打 AnyKernel3 可刷入 zip |

**本地编**

```bash
git clone https://github.com/VastCoreOS3/kernel-build-scripts.git
cd kernel-build-scripts
git clone -b android15-lineage22-mod --depth 1 \
  https://github.com/VastCoreOS3/Kernel_Xiaomi_SM8250_A15.git kernel
export KERNEL_DIR="$PWD/kernel"

bash scripts/setup-env.sh      # 依赖 + swap（桌面机可 SWAP_SIZE=0）
bash scripts/toolchain.sh      # proton-clang 20210522
WITH_MAMBOSU=false bash scripts/build.sh
bash scripts/pack.sh           # 可选：打成 AnyKernel3 zip
```

工具链固定 [proton-clang 20210522](https://github.com/kdrag0n/proton-clang/)；`build.config.common` 声明 `BRANCH=android-4.19-stable`、`LLVM=1`、`IN_KERNEL_MODULES=1`、`DO_NOT_STRIP_MODULES=1`（模块不 strip，保留符号）。`CONFIG_LOCALVERSION="-perf"`，`uname -r` 形如 `4.19.325-g92c089fc2d37-perf`，其中 `g` + 12 位短提交号由构建侧注入，`scripts/mkcompile_h` 本身没改。

---

## 九、刷入须知

- **只适用于 MIUI / HyperOS。** 刷到 AOSP 系 ROM 上会没有显示——显示栈是 MIUI 版，面板参数也是 mi 风格的。
- 刷机包只替换 `Image`，**不动 dtb / dtbo**。设备上的设备树仍来自原厂 `dtbo`，所以本仓库 `dsi-panel-*.dtsi` 里的面板参数改动**不会**随这个包生效，要用得单独刷编译产出的 dtb。
- zip **不含也不会刷** `dtbo.img`，请保留原厂那份。本源码编出的 `dtbo` 有已知问题：锁屏熄屏的瞬间屏幕可能闪到最高亮度。
- 本质是 AnyKernel3 方式替换 boot 镜像，刷之前先备份当前 boot 分区。

---

## 十、Root 与安全姿态

全树 `grep -ri` 搜不到 `kernelsu` / `sukisu` / `susfs` / `mambosu` 的任何符号，也没有手工注入的 hook。因此：

- 可以直接当官方内核平替，OTA 行为、SELinux 策略、dm-verity 链都不受影响；
- 需要 root 时用 [APatch](https://github.com/bmax121/APatch)（内核侧无痕），或在构建时打开 `with_mambosu` 让 CI 注入 MamboSU。

---

## 十一、已知限制

1. **提交历史被压缩成单个提交**，无法用 `git log` / `git blame` 追溯某项改动来自谁、为什么改；本 README 的差异结论来自逐文件对照，不是提交记录。
2. **AOSP 显示路径不编译**，两条显示栈只保留一条能用的。
3. **只支持 alioth**，同平台其它机型（umi、cmi、lmi 等）的设备树已删除，不要尝试套用。
4. **不含构建脚本**，`git push` 也不会自动触发构建（跨仓库触发需要 PAT + `repository_dispatch`）。
5. **电量补丁未上游化**，仍是本地 patch，逻辑与表值未经过大规模机型验证。

---

## 十二、致谢与许可

基于 LineageOS 22.1 sm8250 内核，fork 自 [@UtsavBalar1231](https://github.com/UtsavBalar1231/kernel_xiaomi_sm8250)，MIUI 特性代码与部分驱动来自该仓库；电量修复思路来自 [@liyafe1997](https://github.com/liyafe1997/Xiaomi-fix-battery-one-percent)；工具链使用 [proton-clang](https://github.com/kdrag0n/proton-clang/)。

与内核本体一致，遵循 GPL-2.0。欢迎提 Issue / Pull Request 反馈问题。
