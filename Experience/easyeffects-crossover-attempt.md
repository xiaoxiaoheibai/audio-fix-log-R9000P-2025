# EasyEffects 分频尝试记录 — 失败总结

> 日期：2026-07-05  
> 环境：联想 R9000P / Arch Linux / ALC287 / 四扬声器

---

## 背景

R9000P 有四个物理扬声器单元：两个高音单元（Pin 0x14）和两个低音 Bear 单元（Pin 0x17），共用 ALC287 codec 的 **2 个 DAC**。

在 Windows 下 Realtek 驱动内置 DSP 分频器（crossover），高频送 Pin 0x14、低频送 Pin 0x17，四喇叭各司其职。Linux HDA 通用驱动没有这个 DSP 管线，四个喇叭要么都拿同样的全频信号，要么低音单元收不到有效信号。

## 思路

用 **EasyEffects** 的 Crossover 插件做软件分频：`analog-stereo` 下通过分频器把低频路由到 LFE 通道（→ Pin 0x17），中高频留在 Front 通道（→ Pin 0x14）。

## 尝试过程

| 步骤 | 操作 | 结果 |
|------|------|------|
| 1 | 安装 `easyeffects` (v8.2.7) | ✅ |
| 2 | 安装 `calf`（含 Calf Crossover） | ❌ Calf 是 LV2 格式，EasyEffects 8.x 不吃 |
| 3 | 删除 calf，装 `lsp-plugins-lv2` | ❌ 同样是 LV2，EasyEffects 不认 |
| 4 | 删除 lsp-plugins-lv2，装 `lsp-plugins`（GStreamer 版） | ⚠️ GStreamer 能识别 4 个 crossover 插件，但 EasyEffects UI 里搜不到 |
| 5 | 清缓存 `~/.cache/easyeffects` 重启 | ❌ 依然搜不到 |
| 6 | 搜 "lsp"、"crossover"、"graphic" 全试过 | ❌ 均无结果 |

## 失败原因

**EasyEffects 8.2.7 的插件加载机制不暴露 LSP Crossover 插件**，尽管 GStreamer 底层能识别它们。这可能是版本兼容性问题——EasyEffects 过滤了某些插件类型，或者 Crossover 不在它支持的插件分类里。

## 已知可行替代方案（未尝试）

1. **降级 EasyEffects** — 旧版（7.x）有原生 Crossover 支持，但可能需要降级大量依赖
2. **PipeWire filter-chain 手动配置** — 用 `pw-cli` 或 filter-chain 配置文件直接做分频，不依赖任何 GUI，但配置复杂
3. **LSP Crossover 独立运行** — 用 `lsp-plugins-standalone` 命令行启动 crossover，手动连接 PipeWire 节点
4. **等内核 fixup** — 给 `snd-hda-intel` 的 ALC287 写 fixup patch，从驱动层面解决。需要有人给 Takashi Iwai 报 bug 或自己写补丁

## 当前状态

- `easyeffects` 和 `lsp-plugins` 留在系统里，未卸载
- Profile 切回了 `analog-stereo`（四个喇叭都响，但低音单元被迫播全频）
- 低音 Bear 单元表现不如 Windows 下饱满

---

**一句话：EasyEffects 8.x + LSP Crossover 这条路径走不通。**
