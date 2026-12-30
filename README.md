# Hikaru no Go – Insei Choujou Kessen (PS1) | 棋魂 ～院生顶上决战～ 简体中文补丁

**ヒカルの碁 ～院生頂上決戦～ · Simplified Chinese translation patch**

**Phase 3.2 · SLPM-87199 · Unofficial test patch / 非官方测试版**

适用于日版《ヒカルの碁 ～院生頂上決戦～》。仅含补丁和配套文件，不含游戏镜像或 BIOS。

## 中文安装说明

1. 下载并解压 **Hikaru-CN-PS1-v3.2-BPS.zip**。准备自己备份的日版原始单轨 BIN，大小为 539,821,632 字节，CRC32 为 `7F88E34C`。
2. 用支持 BPS 的工具（例如 Floating IPS），选择应用补丁，依次选择 `Hikaru-CN.bps` 和原版 BIN。不要选择 CUE，也不要叠加在旧版汉化镜像上。
3. 另存为 `Hikaru-CN.bin`，与压缩包中的 `Hikaru-CN.cue` 放在同一目录。汉化后 BIN 的 CRC32 应为 `3A700CD8`。
4. 备份记忆卡，用模拟器打开 CUE，从头启动。旧版即时存档可能保留旧字库和菜单。

已汉化剧情对白、对局提示、菜单和部分图像文字。3.2 改进了标题菜单、棋盘大小、确认按钮和对局辅助设置的可读性。保留日文及英文姓名输入。部分图像仍为日文，尚未完成全流程测试。

## Installation

1. Download and extract **Hikaru-CN-PS1-v3.2-BPS.zip**. Use your own unmodified single-track Japanese BIN for SLPM-87199 (539,821,632 bytes, CRC32 `7F88E34C`). The download contains no game image or BIOS.
2. In a BPS patcher such as Floating IPS, choose Apply Patch. Select `Hikaru-CN.bps` and your original BIN. Do not patch a CUE or a previously translated image.
3. Save the output as `Hikaru-CN.bin` alongside the included `Hikaru-CN.cue`. The patched BIN should have CRC32 `3A700CD8`.
4. Back up your memory card and open the CUE in your emulator. Cold boot to avoid loading older fonts or menus from a save state.

The patch translates dialogue, match prompts, menus and selected graphics into Simplified Chinese. Version 3.2 includes the larger title menu and improves board sizes, confirmation buttons and match controls. Japanese and English name entry remain available. Some artwork remains Japanese. Tested in DuckStation with partial campaign coverage.

## SHA-256

```text
e8a9b59477cd4c33bcccc98563a0a9958f38ef43d3ff7803336fb701b1e5c9d4  Hikaru-CN.bps
252e9520f0ecdc0eb0b9674b18b6de20cd1c934b1579da4af60c9e0168bc2e74  Hikaru-CN.cue
```
