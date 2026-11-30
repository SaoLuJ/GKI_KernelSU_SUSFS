# 红米 K80 Pro（miro）自编译内核 · SukiSU-Nova Built-in

[![Build](https://github.com/p90rushb666/GKI_KernelSU_SUSFS/actions/workflows/main.yml/badge.svg)](https://github.com/p90rushb666/GKI_KernelSU_SUSFS/actions/workflows/main.yml)
[![Release](https://img.shields.io/github/v/release/p90rushb666/GKI_KernelSU_SUSFS?label=release)](https://github.com/p90rushb666/GKI_KernelSU_SUSFS/releases)

> 基于 [WildKernels/GKI_KernelSU_SUSFS](https://github.com/WildKernels/GKI_KernelSU_SUSFS) 构建链，
> 为 **红米 K80 Pro（`miro` / `24122RKC7C`）** 定制的 GKI 6.6 内核。
> 根方案为 **SukiSU-Nova 内核内建（built-in）**，不是 LKM 模块。

---

> [!CAUTION]
> **刷机有风险，风险自负。** 仅适配 `miro`，其它机型刷入可能直接变砖。
> 刷前务必备份原厂 `boot`，并确认已解锁 BL。

---

## 一、当前版本

| 项 | 值 |
|---|---|
| 内核 KSU 版本 | `35127`（`dmesg \| grep 'welcome to KernelSU'` 可查） |
| 上游提交 | `dc687a3`（SukiSU-Nova `builtin` 分支） |
| 内核版本串 | `6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k`（与原厂**一字不差**） |
| SUSFS | `f98f082`（v2.4.0，builtin / GKI） |
| BBG | `48d9fde`（已修 `su` / `ksu` 域识别） |
| NoMount | `87b0596` |
| KPM | `kpm-ci` 滚动 tag，ABI 2，内核侧默认启用 |
| 管理器 | `com.sukisu.nova`，与内核版本同号时为最佳搭配 |

最新产物见 [Releases](https://github.com/p90rushb666/GKI_KernelSU_SUSFS/releases)。

---

## 二、适配范围

| 项 | 值 |
|---|---|
| 机型 | 红米 K80 Pro / `miro` / `24122RKC7C` |
| 系统 | HyperOS `4.0.3.0.XOMCNM`（Android 17 / API 37） |
| 内核 | `6.6.118-android15-8` |
| 根方案 | SukiSU-Nova，内核内建（`CONFIG_KSU=y`，非 LKM） |
| 管理器包名 | `com.sukisu.nova` |

> 说明：`android15` 是 GKI KMI 分支名，**不是**系统版本。本机系统实际是 Android 17。

---

## 三、特性

| 功能 | 状态 | 说明 |
|---|---|---|
| SUSFS | ✅ v2.4.0 | builtin / GKI，路径、挂载、kstat、uname、cmdline 全量 |
| BBG（Baseband Guard） | ✅ | 关键分区写入保护，`u:r:ksu:s0` 识别正常，`chmod persist` 被拦截 |
| KPM | ✅ ABI 2 | 静态注入 KernelPatch，管理器可加载 `.kpm` |
| NoMount | ✅ | 同步上游 `dev` |
| DroidSpaces | ✅ | 完整支持 |
| USB Arsenal | ✅ | |
| NTSync | ✅ | |
| Ptrace 补丁 | ✅ | |
| Unicode 修复 | ✅ | 不可见字符绕过修复 |
| 网络补丁 | ✅ | |
| 杂项优化 | ✅ | |

### 检测结果

春秋 / 小骨 / duck / maple / Luna —— 当前版本全绿。

> 上一版（35127 初版）maple 曾报 `path_quorum_confirmed: /sys/module/kernelsu`，
> 原因是上游把 `block_modules` 参数的 sysfs 权限从 `0` 改成了 `0440`，
> 内核因此为内置模块建出 `/sys/module/kernelsu`（`755 root:root`，普通应用可 `stat`）。
> 本仓库在构建期把权限改回 `0`，目录不再生成。详见「构建期补丁」第 3 条。

---

## 四、构建期补丁（三处，只影响能否编过 / 是否留痕）

本仓库**不修改** SukiSU 的运行时逻辑，SELinux 行为保持官方原样。所有改动都在
`.github/scripts/` 里以幂等脚本形式存在，锚点不匹配会直接失败，不会静默跳过。

| # | 文件 | 改动 | 原因 |
|---|---|---|---|
| 1 | `kernel/kbuild-config/compat.mk` | `KSU_COMPAT_HAS_SELINUX_STATE` 仅在 `< 6.4` 定义 | 6.4+ 仍声明 `struct selinux_state`，但 `avc_has_perm()` 已不带该参数；否则 `perm.c` 报 `expected 5, have 6` |
| 2 | `arch/arm64/configs/gki_defconfig` | 删除 `CONFIG_KALLSYMS_ALL=y` | `config KPM` 新增 `select KALLSYMS_ALL` 后该行成为冗余，Kleaf 的 `savedefconfig` 校验会失败 |
| 3 | `kernel/feature/module_blacklist.c` | `block_modules` 的 `perm` `0440` → `0` | 非零 perm 会让内核创建 `/sys/module/kernelsu`，是 maple 等检测器的直接指纹 |

第 3 条的代价：管理器「内核模块」页面的 `blocked-module` 标签读不到节点，**仅是提示性功能失效**，不影响 root、模块加载或任何实际能力。

---

## 五、下载

- **GitHub Releases**：每个版本一个 tag，附件包含 `boot` / `AnyKernel3` / `NoMount` / 管理器
- **Actions 产物**：最新一次成功 run 的 Artifacts

本地归档命名规则（构建时间精确到分钟 + 上游提交前 7 位）：

```
Release/20261130-2347-dc687a3/
├── boot_20261130-2347_6.6.118.img
├── AnyKernel3_20261130-2347_6.6.118.zip
├── NoMount-Metamodule-v2.3.1-87b0596.zip
├── Manager_SukiSU_Nova_35115_arm64-v8a.apk
├── 更新说明.md
└── SHA256SUMS.txt
```

> ⚠️ Actions 里的 `SukiSU_v4.x_...-release.apk` 包名是 `com.sukisu.ultra`，
> **不是**本内核预期的那条线，装了会并存且拿不到授权，请勿使用。

---

## 六、刷入

### 刷前自检（重要）

如果你之前用的是 **LKM 模式**，必须先还原 `init_boot` 为原厂，否则两套 root 打架：

```bash
lsmod | grep kernelsu      # 有输出 = 模块在跑（LKM）
ls -l /init.real           # 存在 = init_boot 被 LKM 改过
```

任意命中，先在管理器里「卸载 KernelSU」（会自动还原 `init_boot`），或刷回原厂 `init_boot`。

### 方式一：fastboot（推荐）

```bash
adb reboot bootloader
fastboot flash boot boot_20261130-2347_6.6.118.img
fastboot reboot
```

只刷 `boot` 分区，`init_boot` 不要动。

### 方式二：AnyKernel3

用 SukiSU 管理器、KernelFlasher、爱玩机工具箱等直接刷 AK3 压缩包，
会自动 split / repack 当前 boot 并保留原 ramdisk。

### 回滚 / 升级

```bash
fastboot flash boot boot_stock.img     # 回滚
```

升级直接重刷 `boot` 或 AK3，**不需要清数据、不需要重装模块**。

---

## 七、自行构建

`Actions` → `Build Kernel` → `Run workflow`：

| 参数 | 值 |
|---|---|
| `release_type` | `CI` |
| `kernel_build_version` | `6.6.x-android15` |
| `os_patch_level` | `118` |
| `page_size` | `4k` |
| `brand_name` | `gf72a02f47f4b-abogki551678766-4k` |
| `keep_kmi` | `true` |
| `root_flavor` | `SukiSU-Ultra` |
| `use_susfs` / `use_nomount` / `use_bbg` | `true` |
| `use_net` / `use_ds` / `use_usba` / `use_ntsync` / `use_ptrace` / `use_unicode` / `use_misc` | `true` |
| `use_perf` | `false` |

> `brand_name` 不能留空：留空会被 GitHub 当成"未填"，回退成 `Wild`，
> 编出 `...-android15-8-Wild`，自带指纹。必须是原厂后半段。

构建约 20–25 分钟（root 仓库用部分克隆，1 分钟级；内核编译 12–14 分钟）。

### 关于 KernelPatch 的校验

`kpm-ci` 是**滚动 tag**，上游会原地覆盖资产（实测 `#30` → `#75`）。因此本仓库不再钉死
`kpimg` 的哈希，而是：

1. 校验 `kpimg` / `kptools` 是合法 ARM64 ELF
2. 用同一个 release 里的 `SHA256SUMS` 校验 `.ko` 集合（`--ignore-missing`）
3. 把实际哈希写进构建报告 `kernelpatch.txt`，可回溯

需要严格锁定某个二进制时，把 `KPIMG_SHA256` / `KPTOOLS_SHA256` 填上即可（留空 = 接受重建）。

---

## 八、本仓库相对上游改了什么

| 文件 | 改动 | 目的 |
|---|---|---|
| `.github/actions/root-setup/action.yml` | 上游指向自建 Forgejo、分支 `builtin`；克隆改为 `--filter=blob:none` + 三次重试 | GitHub 镜像滞后；全量克隆会 `curl 56` 断线且要 15 分钟 |
| `.github/workflows/build.yml` | `PIN_SUKISU_ULTRA` 锁定上游提交 | 升级上游只改这一行 |
| 同上 | 新增「Align gki_defconfig with KPM selects」 | 补丁 2 |
| 同上 | 新增「Fix selinux_state compat probe」 | 补丁 1 |
| 同上 | 新增「Hide the built-in module from sysfs」 | 补丁 3 |
| 同上 | KPM 注入校验改为 ELF + `SHA256SUMS` + 记录实际哈希 | 上游重建资产不再打断构建 |
| `.github/scripts/ksu_fix_selinux_state_probe.py` | 新增 | 补丁 1 实现 |
| `.github/scripts/ksu_hide_block_modules_param.py` | 新增 | 补丁 3 实现 |

---

## 九、常见问题

**Q：管理器显示 KPM 不支持？**
内核只开 `CONFIG_KPM=y` 不够，KPM 引擎在 KernelPatch（`kpimg`）里。本仓库在打包前静态注入，
若显示不支持，看构建日志的 `Inject KernelPatch` 步骤。

**Q：内核 35127 和管理器版本号对不上？**
现在的计数是 `30000 + 提交数 - 4001`，与上游发布号同源；管理器若更新到更新的一版
（如 35127 之后的构建），也不必严格相等 —— **包名 `com.sukisu.nova` 对得上才关键**。

**Q：能不能装 `com.sukisu.ultra` 那个管理器？**
不建议。内核里写死的预期包名是 `com.sukisu.nova`，装另一个包会并存，且可能拿不到授权。

**Q：系统更新后 root 没了？**
OTA 会覆盖 `boot` 分区，重刷本内核即可，数据不受影响。

**Q：能和 LKM 版共存吗？**
不能。两套 root 会抢同一份 `/data/adb/ksu` 状态和 SELinux 策略。

**Q：为什么 `uname -r` 跟原厂一样？**
故意的。版本串对齐原厂是为了不暴露自编译指纹；KMI 保留，厂商模块正常加载。

**Q：`/sys/module/kernelsu` 还存在吗？**
不存在。`block_modules` 的 `perm` 改回 `0` 后内核不会创建该目录，
`ls /sys/module | grep kernelsu` 应为空。

---

## 十、致谢

- [WildKernels/GKI_KernelSU_SUSFS](https://github.com/WildKernels/GKI_KernelSU_SUSFS) —— 构建链
- [SukiSU-Nova](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU) —— 根方案
- [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) —— SUSFS
- [vc-teahouse/Baseband-guard](https://github.com/vc-teahouse/Baseband-guard) —— BBG
- [bmax121/KernelPatch](https://github.com/bmax121/KernelPatch) 与 [SukiSU_KernelPatch_patch](https://git.zako.shirkneko.top:20004/shirkneko/SukiSU_KernelPatch_patch) —— KPM
- [maxsteeel/nomount](https://github.com/maxsteeel/nomount) —— NoMount

---

## 十一、免责声明

- 本仓库仅供个人学习与自用，不提供任何形式的售后与担保。
- 刷机、解锁、回锁均可能导致数据丢失或设备损坏，风险自负。
- 请勿用于商业用途或二次倒卖。
- 原上游英文 README 保留在 [`README.upstream.md`](README.upstream.md)。
