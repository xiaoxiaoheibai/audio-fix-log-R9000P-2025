# R9000P 2025 (ALC287) 四个扬声器 Linux 音频总结

## 硬件情况

- ALC287 codec，两个独立 DAC（Node 0x02 → Front，Node 0x03 → Rear）
- 四个物理喇叭：两个主单元（Pin 0x14）+ 两个低音单元（Pin 0x17）
- 硬件层面支持四通道输出

## Linux 现状

- Linux 通用 HDA 驱动（snd-hda-intel）没有对 ALC287 做特殊 fixup
- Pin 0x17（Bass Speaker）被写死在 Front 通道，无法作为独立 Rear/LFE 使用
- `analog-surround-40` 下 Rear 通道无物理输出
- `analog-surround-21` 下 Bass Speaker 走 LFE，但普通音乐 LFE 内容少
- `analog-stereo` 下两个 pin 都走 Front L/R，四个喇叭同时响但共享同一条信号

## 根本原因

Windows 下有 Realtek UAD 驱动 + 联想调音配置文件（DSP 分频、EQ），
Linux 只有通用 HDA 驱动，没有这套 DSP 管线。

## 折腾过的方案

1. hdajackretask remapping → 不生效，ALC287 不支持独立 Rear 路由
2. EasyEffects + LSP Graphic EQ → 插件识别问题，配置太折腾（ai不行，毕竟我一争就是两天）
3. PipeWire filter-chain 分频方案 → 过于复杂，放弃（我不会，让ai做TA又没有实力）

## 可能的根治方法

- 给内核 `sound/pci/hda/patch_realtek.c` 写 ALC287 fixup，映射 Bass Speaker 到 Rear
- 需要内核声卡维护者（Takashi Iwai）合入主线
- 或者等社区有人为 R9000P 写补丁

## 结论

两个喇叭在 Linux 上能响，但无法达到 Windows 下的分频效果。
