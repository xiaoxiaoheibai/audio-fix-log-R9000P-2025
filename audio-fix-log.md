# R9000P 2025 Linux 低音扬声器修复记录

> 生成时间: 2026-07-15 19:01
> 内核版本: 7.1.3-zen1-1-zen
> 机器: 联想拯救者 R9000P 2025 (ADR10 / 83LV)
> CPU: AMD Ryzen 9 8945HX

---

## 一、问题发现过程

### 1.1 初始音频硬件检查

用户好奇自己的音频硬件配置，进行了以下诊断：

```bash
lspci | grep -i audio
# 结果:
# - AMD Ryzen HD Audio Controller (板载声卡, Realtek ALC287)
# - NVIDIA GB206 HD Audio Controller (显卡 HDMI/DP 音频)
```

```bash
cat /proc/asound/cards
# 结果:
# Card 0: Generic (显卡 HDMI)
# Card 1: Generic_1 (ALC287 板载声卡)
```

```bash
aplay -l
# 结果:
# Card 1, Device 0: ALC287 Analog — 主音频设备
```

### 1.2 CS35L56 调查

用户询问是否有 Cirrus Logic CS35L56 智能放大器。进行全面检查：

- `lsmod | grep cs35l56` → 未加载
- `dmesg | grep -i cirrus` → 无日志
- `/sys/bus/soundwire/devices/` → 空
- ACPI 设备列表 → 无 Cirrus Logic 条目

结论：R9000P 2025 没有 CS35L56，而是用 Realtek ALC287 + Awinic AW88399 方案。

### 1.3 扬声器数量确认

用户指出机器有 4 个物理扬声器（2 个主扬声器 + 2 个低音），但 codec 只有两个节点：

- **Node 0x14**: Speaker, Stereo Amp-Out → 左右主扬声器
- **Node 0x17**: Bass Speaker, Stereo Amp-Out → 左右低音扬声器

每个节点是立体声的，一个节点管一对扬声器，共 4 个物理单元。

### 1.4 扬声器测试

使用 `speaker-test` 逐声道测试 4 声道输出：

```bash
speaker-test -D hw:1,0 -c 4 -t sine -f 800 -s 1  # 主扬声器 OK
speaker-test -D hw:1,0 -c 4 -t sine -f 800 -s 2  # 低音 — 无声
speaker-test -D hw:1,0 -c 4 -t sine -f 100 -s 3  # 低音 — 无声
speaker-test -D hw:1,0 -c 4 -t sine -f 100 -s 4  # 低音 — 无声
```

发现低音声道完全无声。进一步检查发现 Node 0x17 没有 EAPD（External Amplifier Power Down）引脚，无法通过 HDA 标准方式控制功放电源。

---

## 二、根因分析

### 2.1 硬件架构

R9000P 2025 的音频系统不是传统的纯 HDA 方案，而是 HDA + I2S 混合架构：

```
ALC287 (HDA 总线)
  ├── Node 0x14 → 主扬声器 (模拟信号, HDA 直驱)
  └── Node 0x17 → 未实际引出 (codec 中存在但主板未连接)

CPU (I2S 数字音频)
  └── AW88399 ×2 (I2C 地址 0x34, 0x35)
       └── 低音扬声器 ×2
```

- AW88399 是上海艾为 (Awinic) 的智能功放芯片，自带 DSP
- 通过 I2S 接收数字音频，通过 I2C 配置和控制
- ACPI 设备 ID: `AWDZ8399`
- 需要专用固件: `aw88399_acf.bin`

### 2.2 Linux 缺少的驱动

7.1.3 主线内核已包含基础的 `CONFIG_SND_SOC_AW88399`（SoC/SSP 路径），但缺少以下关键组件：

1. **HDA Side Codec 桥接驱动**: `SND_HDA_SCODEC_AW88399_I2C` — 让 ALC287 作为 HDA 主 codec 与 AW88399 副 codec 协同工作
2. **AW88399_LIB**: 共享库，提供 AW88399 的通用功能
3. **ACPI 扫描表更新**: 让内核识别 `AWDZ8399` 设备
4. **ALC287 I2S 路由配置**: 配置 codec 内部 I2S 接口连接 AW88399

---

## 三、修复方案

参考 [Nadim Kobeissi 的项目](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga) 以及 [Marco Giunta 的 AMD 适配 fork](https://github.com/MarcoGiunta/16iax10h-linux-sound-saga)。

### 3.1 已完成的准备工作

1. 安装编译依赖：
   ```bash
   sudo pacman -S git base-devel
   ```

2. 下载内核源码：
   ```bash
   mkdir -p ~/build/kernel
   cd ~/build/kernel
   wget https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.1.3.tar.xz
   tar xf linux-7.1.3.tar.xz
   ```

3. 放置 AW88399 固件：
   ```bash
   sudo cp aw88399_acf.bin /lib/firmware/
   # 文件: /lib/firmware/aw88399_acf.bin (152416 bytes)
   ```

4. 应用内核补丁：
   ```bash
   cd ~/build/kernel/linux-7.1.3
   patch -p1 < 16iax10h-audio-linux-7.1.3.patch
   ```

5. 生成内核配置：
   ```bash
   zcat /proc/config.gz > .config
   make olddefconfig
   ```

### 3.2 内核配置确认

以下选项已正确配置为 `m`（模块）：

```
CONFIG_SND_SOC_AW88399=m
CONFIG_SND_SOC_AW88399_LIB=m
CONFIG_SND_HDA_SCODEC_AW88399=m
CONFIG_SND_HDA_SCODEC_AW88399_I2C=m
```

### 3.3 编译状态

内核已编译完成（时间: 2026-07-15 18:46 - 18:55），产物：

| 文件 | 路径 | 大小 |
|------|------|------|
| 内核镜像 | `arch/x86/boot/bzImage` | 16 MB |
| AW88399 SOC 模块 | `sound/soc/codecs/snd-soc-aw88399.ko` | 631 KB |
| AW88399 HDA 模块 | `sound/hda/codecs/side-codecs/snd-hda-scodec-aw88399-i2c.ko` | 423 KB |

---

## 四、安装新内核

> **以下步骤尚未执行，请在新终端中操作。**

```bash
# 1. 安装模块
cd ~/build/kernel/linux-7.1.3
sudo make modules_install

# 2. 安装内核
sudo cp arch/x86/boot/bzImage /boot/vmlinuz-linux-aw88399

# 3. 生成 initramfs
sudo mkinitcpio -k 7.1.3 -g /boot/initramfs-linux-aw88399.img

# 4. 更新引导
# 如果用 systemd-boot，编辑 /boot/loader/entries/ 下新增条目
# 如果用 GRUB: sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### 4.1 引导条目示例 (systemd-boot)

创建 `/boot/loader/entries/aw88399.conf`:
```
title   Arch Linux (AW88399)
linux   /vmlinuz-linux-aw88399
initrd  /initramfs-linux-aw88399.img
options root=YOUR_ROOT_PARTITION rw
```

> 用 `findmnt /` 查看根分区，替换 YOUR_ROOT_PARTITION。

---

## 五、恢复方法

### 5.1 如果新内核无法启动

重启时在引导菜单选择原有的 `Arch Linux (zen)` 条目即可。原内核和模块完全未被修改。

### 5.2 如果音频仍然不工作

检查 AW88399 模块是否正确加载：
```bash
dmesg | grep -i aw88399
lsmod | grep aw88399
aplay -l
```

### 5.3 完全回滚

删除新内核文件即可：
```bash
sudo rm /boot/vmlinuz-linux-aw88399
sudo rm /boot/initramfs-linux-aw88399.img
sudo rm /boot/loader/entries/aw88399.conf
sudo rm -rf /lib/modules/7.1.3/
```

---

## 六、涉及的系统变更汇总

| 操作 | 类型 | 可逆 |
|------|------|------|
| 安装 git, base-devel | 系统包 | 可卸载 `sudo pacman -Rsn` |
| 创建 ~/build/kernel/ | 用户文件 | 直接删除 |
| `/lib/firmware/aw88399_acf.bin` | 固件 | 可删除 |
| 编译产物 (bzImage, .ko) | 临时 | `make clean` 清理 |
| 新内核安装 | 系统 | 见第五节回滚步骤 |

---

## 七、参考链接

- [Nadim Kobeissi: 16IAX10H Linux Sound Saga](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga)
- [Marco Giunta fork (AMD 适配)](https://github.com/MarcoGiunta/16iax10h-linux-sound-saga)
- [内核补丁文件](~/build/kernel/linux-7.1.3/16iax10h-audio-linux-7.1.3.patch)

## 八、内核安装与引导配置

### 安装内核模块
```bash
cd ~/build/kernel/linux-7.1.3
sudo make modules_install
```
模块安装到 `/lib/modules/7.1.3/`

### 复制内核镜像
```bash
sudo cp arch/x86/boot/bzImage /boot/vmlinuz-linux-aw88399
```

### 生成 initramfs
```bash
sudo mkinitcpio -k 7.1.3 -g /boot/initramfs-linux-aw88399.img
```

### 更新 GRUB
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
GRUB 自动检测到新内核，生成了启动条目。

## 九、如何恢复

如果新内核无法启动或出问题：

1. 重启，在 GRUB 菜单选择原有的 `linux-zen` 内核启动
2. 删除新内核文件：
   ```bash
   sudo rm /boot/vmlinuz-linux-aw88399
   sudo rm /boot/initramfs-linux-aw88399.img
   sudo rm -rf /lib/modules/7.1.3
   ```
3. 重新生成 GRUB 配置：
   ```bash
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```
原有内核 (`linux-zen` 和 `linux-lts`) 完好无损，随时可以回退。

---

## 十、模块安装修正 (2026-07-15 晚)

### 10.1 问题

首次重启进入新内核后，`/proc/asound/` 目录不存在，ALSA 声音子系统完全未启动。`lsmod | grep snd` 无任何输出。

排查发现 `/lib/modules/7.1.3/kernel/sound/` 下 0 个 `.ko` 文件——`make modules_install` 只创建了空目录结构，未实际拷贝模块。

### 10.2 修正

```bash
cd ~/build/kernel/linux-7.1.3
sudo make modules_install    # 重新安装
sudo mkinitcpio -k 7.1.3 -g /boot/initramfs-linux-aw88399.img  # 重新生成 initramfs
```

模块正确安装到 `/lib/modules/7.1.3/kernel/sound/`，包括：
- `snd-soc-aw88399.ko`
- `snd-soc-aw88399-lib.ko`
- `snd-hda-scodec-aw88399-i2c.ko`
- `snd-hda-scodec-aw88399.ko`

无需更新 GRUB（引导条目路径未变）。

---

## 十一、最终验证与结论

### 11.1 验证过程

重启后：

1. `dmesg | grep -i aw88399` 显示两颗芯片均成功绑定：
   - `AW88399 Bound - channel 0` ✓
   - `AW88399 Bound - channel 1` ✓
   - `AW88399 HDA side codec registered successfully` ✓

2. `aplay -l` 显示听音设备正常，Bass Speaker 和 Speaker Surround Phantom Jack 均已出现

3. `speaker-test -D hw:1,0 -c 2 -t sine -f 800` → 主扬声器正常

4. 寄存器监控：播放音乐期间 AW88399 寄存器 `01:` 从 `0800` 变为 `2911`，芯片活跃

5. 实际播放视频/音乐：**低音恢复，整体声音与 Windows 下体验一致**

### 11.2 为什么声道测试 -s 2/-s 3 无声但正常播放有低音

AW88399 的 DSP 内置分频算法——它从主立体声流（声道 0/1）中自动提取低频信号后驱动低音单元，不需要操作系统走独立 LFE 声道（声道 2/3）。

- `speaker-test -s 2/-s 3`：把信号灌进独立 LFE 通道 → AW88399 不从那里取信号 → 无声
- 正常播放视频/音乐：AW88399 DSP 从 2 声道立体声流中实时提取低频 → 低音单元正常工作

Windows 下四个扬声器也是这个原理，都是 DSP 内部处理，不是操作系统分声道驱动。

### 11.3 结论

**任务成功。AW88399 驱动正常工作，低音扬声器已恢复。**
原有内核 (`linux-zen` 和 `linux-lts`) 完好无损，随时可以回退。

---

## 十二、同类问题参考：ThinkBook 16p G6 IAX / Legion 7 (Reddit)

### 12.1 帖子来源

Reddit r/Ubuntu: [SOLVED] Lenovo ThinkBook 16p G6 IAX / Legion 7 — 同样的 4 扬声器问题，Linux 下低音不工作。

### 12.2 关键区别：CS35L56 vs AW88399

|  | Reddit 帖子 | 本机 R9000P 2025 |
|---|---|---|
| 低音功放芯片 | Cirrus Logic **CS35L56** | Awinic **AW88399** |
| 解决问题方式 | 解压 `.zst` 固件 + 软链接 | 编译打了 HDA 桥接补丁的自定义内核 |

联想在不同机型上混用了不同供应商的智能功放，但问题本质相同：Linux 驱动链路不通（HDA 侧到 I2C/SoundWire 侧的桥接缺失）。

### 12.3 对未来的积极信号

1. CS35L56 方案已在 SOF 音频驱动 + 内核 6.x 下测试通过，说明上游对这类智能功放的固件加载机制已成熟。
2. AW88399 的 base 驱动（`aw88399.c`）已在 Linux 7.1.3 主线内核中，由 awinic 员工 Weidong Wang 提交（2023.10 V2 → 2025.10 V3 合入）。
3. 本机缺失的只是 **HDA 桥接补丁**（nadimkobeissi / Marco Giunta），base 驱动已就位。
4. **一旦 HDA 桥接补丁合入主线，Arch 官方内核更新后自动生效，不再需要手动编译内核。**

### 12.4 AW88399 base 驱动合入时间线

| 日期 | 事件 |
|---|---|
| 2023-10-24 | V2 提交到 ALSA 邮件列表 |
| 2024-09 | Mark Brown (ALSA maintainer) review |
| 2025-06 | V3 单 patch 版 |
| 2025-10-28 | V3 0/7 重构版提交 |
| 之后 | 合入 Linux 主线（7.1.3 已包含） |

### 12.5 待办：HDA 桥接补丁上游合入

目前 HDA 桥接补丁尚未提交到 ALSA 邮件列表走正式 review。可选方案：

- **自动编译脚本**：每次 linux-zen 更新后自动拿新版本源码、打补丁、编译安装
- **AUR 包**：如果有人打包成 `linux-aw88399`，yay -Syu 自动跟进
- **等待上游**：关注 nadimkobeissi/16iax10h-linux-sound-saga 仓库动态

---

## 十三、声音配置建议

> 2026-07-15 补充

### 13.1 现状：无需额外配置

AW88399 的 DSP 会自动从立体声流中提取低频信号驱动低音单元，不需要手动走独立 LFE 声道。这就是为什么：

- `speaker-test -s 2/-s 3`（独立 LFE 通道测试）没声音
- 正常播放视频/音乐低音正常

**DSP 自动分频是最接近 Windows 体验的方式，不必折腾。**

### 13.2 调低音量

```bash
alsamixer -c 1
```

找到 `Bass Speaker`，左右键选中，上下键调节。当前默认 43/87，可拉到合适水平。

### 13.3 装 EasyEffects 做 EQ

```bash
sudo pacman -S easyeffects
```

PipeWire 下的图形化均衡器。可以给内置扬声器加预设曲线（压低中频、拉高低频），网上有 AutoEQ 预设可直接导入。

### 13.4 可选：切换 surround40 profile

声卡支持 `analog-surround-40`，切过去后 PipeWire 输出独立 4 声道：

```bash
pactl set-card-profile alsa_card.pci-0000_06_00.6 output:analog-surround-40
```

恢复立体声：

```bash
pactl set-card-profile alsa_card.pci-0000_06_00.6 output:analog-stereo+input:analog-stereo
```

**注意**：这可能打乱 AW88399 的 DSP 算法，效果未必比立体声模式好。不建议长期使用。

### 13.5 多内核共存说明

- 自定义内核模块在 `/lib/modules/7.1.3/`
- Zen 内核模块在 `/lib/modules/7.1.3-zen1-1-zen/`
- 引导文件独立命名（`vmlinuz-linux-aw88399`），互不覆盖
- GRUB 菜单里自由切换，切回 zen 即恢复原始状态

---

## 十四、自定义内核下 NVIDIA 独显恢复

**日期**：2026-07-17

### 14.1 问题

切换自定义内核 `7.1.3` 后，系统默认使用核显（AMD iGPU），NVIDIA 独显未加载。检查发现：

```bash
dkms status
# nvidia/610.43.03: 已为 6.18.38-1-lts 和 7.1.3-zen1-1-zen 编译
# 缺少 7.1.3（当前运行的自定义内核）
```

原因：DKMS 只在安装或内核更新触发时才自动编译模块。自定义内核是手动装的，DKMS 不知道它的存在，所以没给 `7.1.3` 编译 nvidia 模块。

### 14.2 解决方法

```bash
sudo dkms install -m nvidia -v 610.43.03 -k 7.1.3
```

这条命令手动触发 DKMS 为内核 `7.1.3` 编译并安装 nvidia 模块。编译完成后重启，nvidia 模块自动加载，独显恢复正常。

### 14.3 原理

DKMS（Dynamic Kernel Module Support）是一个框架，能在每次内核更新时自动为所有已注册的模块重新编译，确保模块与当前内核匹配。当你手动安装自定义内核时，DKMS 不会被触发，需要手动跑 `dkms install` 补齐。

### 14.4 恢复 / 回滚

切回 zen 内核不受影响——DKMS 已经为 `7.1.3-zen1-1-zen` 编译好了 nvidia 模块，正常加载。如果以后自定义内核版本升级，重复此命令（替换 `-k` 参数為新版本号）即可。
