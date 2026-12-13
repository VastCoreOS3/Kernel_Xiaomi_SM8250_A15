# kernel_xiaomi_sm8250_mod

只服务 **alioth**、只编 **MIUI / HyperOS**、源码**纯净**的内核仓库，基于 [LineageOS 22.1 小米 sm8250 内核源码](https://github.com/LineageOS/android_kernel_xiaomi_sm8250)。

---

## 一、支持的机型

| 机型代号 | 机型 | 平台 |
|---|---|---|
| `alioth` | 小米 11X / POCO F3 / 红米 K40 | SM8250（kona） |

**本仓库只支持 alioth，不提供其它机型的设备树、defconfig 或任何支持。**

## 二、这个仓库是什么、不是什么

| 是 | 不是 |
|---|---|
| alioth 的 MIUI / HyperOS 内核 | 没有 AOSP 变体（两者 display 驱动不同，AOSP 构建已移除） |
| 纯净源码（上游 + MIUI 显示与特性代码） | 没有 KernelSU / SukiSU / SUSFS / KPM，也没有手动注入的钩子 |
| 单一目标、单一 defconfig、可复现 | 没有多机型构建矩阵，也没有 `ksu` 参数 |
| 只放内核源码 | **不含构建脚本 / workflow**（已独立到 [kernel-build-scripts](https://github.com/VastCoreOS3/kernel-build-scripts)） |

因为不含 KernelSU，所以可以直接当官核平替，也可以配合 [APatch](https://github.com/bmax121/APatch) 使用。需要带 root 的版本，由构建仓库的 `with_mambosu` 开关在编译时注入。

## 三、为什么做这个内核

主要目的是修复[电量卡在 1% 的 bug](https://github.com/liyafe1997/Xiaomi-fix-battery-one-percent)（alioth 用的是 PM8150 即高通 GEN4 电量计，属于受影响机型），同时保持源码干净、任何人都能自行重编。

## 四、内核特性

1. USB 串口驱动（CH340 / FTDI / PL2303 / OTI6858 / TI / SPCP8X5 / QT2 / UPD78F0730 / CP210X）
2. 支持 EROFS
3. F2FS 开启 realtime discard，TRIM 闪存更彻底
4. 支持 CAN 总线与 USB-CAN 适配器（如 CANable）
5. zRAM 支持 LZ4 / LZ4HC / ZSTD 压缩算法

## 五、编译

构建逻辑已全部拆到独立仓库：[**VastCoreOS3/kernel-build-scripts**](https://github.com/VastCoreOS3/kernel-build-scripts)。

**用 GitHub Actions（推荐）**

在构建仓库的 Actions 里 Run workflow“Build Alioth Kernel”，三个参数：

| 参数 | 默认 | 说明 |
|---|---|---|
| `kernel_ref` | `android15-lineage22-mod` | 指向本仓库的分支 / tag / commit |
| `with_mambosu` | `true` | 是否集成 MamboSU（hookless KSU） |
| `make_zip` | `true` | 是否额外打 AnyKernel3 可刷入 zip |

**本地编**

```bash
git clone https://github.com/VastCoreOS3/kernel-build-scripts.git
cd kernel-build-scripts
git clone -b android15-lineage22-mod --depth 1 \
  https://github.com/VastCoreOS3/kernel_xiaomi_sm8250_mod.git kernel
export KERNEL_DIR="$PWD/kernel"

bash scripts/setup-env.sh      # 装依赖 + swap（桌面机可 SWAP_SIZE=0）
bash scripts/toolchain.sh      # proton-clang 20210522
WITH_MAMBOSU=false bash scripts/build.sh
bash scripts/pack.sh           # 可选：打成 anykernel3 zip
```

工具链固定 [proton-clang 20210522](https://github.com/kdrag0n/proton-clang/)，`LOCALVERSION` 默认 `-g<12 位提交号>`，`uname -r` 形如 `4.19.325-g92c089fc2d37-perf`。

## 六、持续集成

本仓库**不再包含任何 workflow**。CI 已迁到 [kernel-build-scripts](https://github.com/VastCoreOS3/kernel-build-scripts) 的 `.github/workflows/build.yml`，那边会把本仓库 checkout 到 `kernel/` 后依次执行 `setup-env.sh` → `toolchain.sh` → `build.sh` → `pack.sh`。

产物（artifact）：

- `Alioth_Kernel_<MamboSU|Stock>_<日期>-<短提交号>`：可刷入的 `Image`
- `Alioth_AnyKernel3_<MamboSU|Stock>_<日期>-<短提交号>`：可刷入 zip
- `build-log`：完整编译日志

因为 workflow 在另一个仓库里，**本仓库推送不会自动触发构建**，需要手动 Run（跨仓库自动触发需要 PAT + `repository_dispatch`）。

## 七、刷入须知

- **只适用于 MIUI / HyperOS。** 刷到 AOSP 系 ROM 上会没有显示（黑屏）。
- 刷机包只替换 `Image`，**不动 dtb / dtbo**。设备上的设备树仍来自原厂 `dtbo`，因此本仓库 `dsi-panel-*.dtsi` 里的面板参数改动**不会**随这个包生效；要用它们得单独刷编译产出的 dtb。
- zip **不含也不会刷** `dtbo.img`，请保留原厂 `dtbo`，或用你 ROM 自带的那份。本源码编出的 `dtbo` 有已知问题：锁屏时熄屏，屏幕可能瞬间跳到最高亮度。
- 属于 anykernel3 方式替换 boot 镜像，刷之前请先备份当前 boot 分区。

## 八、仓库关键路径

```
arch/arm64/configs/alioth_defconfig              # 编译配置
arch/arm64/configs/alioth_stock-defconfig        # 通过 /proc/config.gz 对外报告的 stock 配置
arch/arm64/boot/dts/vendor/qcom/alioth-*         # 设备树
arch/arm64/boot/dts/vendor/qcom/Makefile         # 只保留 ALIOTH 的 dtbo 条目
kernel/Makefile                                  # config_data.gz -> alioth_stock-defconfig
scripts/mkcompile_h                              # LINUX_COMPILER 字符串（构建脚本会打补丁固定）
```

构建脚本 / workflow 不在此仓库，见 [kernel-build-scripts](https://github.com/VastCoreOS3/kernel-build-scripts)。

## 九、致谢与许可

基于 LineageOS 22.1 sm8250 内核，fork 自 [@UtsavBalar1231](https://github.com/UtsavBalar1231/kernel_xiaomi_sm8250)，MIUI 特性代码与部分驱动来自该仓库；电量修复思路来自 [@liyafe1997](https://github.com/liyafe1997/Xiaomi-fix-battery-one-percent)。与内核本体一致，遵循 GPL-2.0。

欢迎提 Issue / Pull Request 反馈问题。
