<p align="center">
  <img src="assets/hero.png" alt="LaxMate poster" width="100%">
</p>

# LaxMate

**LaxMate** is a cozy custom Codex desktop pet. The pet itself is named **Lax**: a relaxed but reliable little work companion generated from image2-based cartoon character art.

**LaxMate** 是一个为 Codex 定制的桌面宠物项目。宠物本体名为 **Lax**，是一位有点松弛、但执行任务时很靠谱的卡通工作搭子。

<p>
  <img alt="Codex pet" src="https://img.shields.io/badge/Codex-Custom%20Pet-2f80ed">
  <img alt="Spritesheet" src="https://img.shields.io/badge/Spritesheet-1536%C3%971872-28a745">
  <img alt="Frames" src="https://img.shields.io/badge/Frames-57-f0ad4e">
  <img alt="Validation" src="https://img.shields.io/badge/Validation-Passing-brightgreen">
</p>

## Poster / 宣传海报

![LaxMate promotional poster](assets/promo-poster.png)

## Preview / 预览

![Lax contact sheet](assets/contact-sheet.png)

## Install / 安装

Copy the `lax` folder into your Codex pets directory:

把 `lax` 文件夹复制到 Codex 的本地宠物目录：

```bash
cp -R lax ~/.codex/pets/lax
```

Then restart or refresh Codex and select **Lax** from the pet list.

然后重启或刷新 Codex，在宠物列表中选择 **Lax**。

## Pet States / 宠物状态

| State | English | 中文 |
| --- | --- | --- |
| `idle` | Computer-ready idle, so active work never visually falls back to sleep | 电脑待机/工作姿态，避免工作中回落成睡觉 |
| `running-right` | Carrying a laptop while moving right | 抱着电脑向右移动 |
| `running-left` | Carrying a laptop while moving left | 抱着电脑向左移动 |
| `waving` | Lazy greeting | 懒懒挥手 |
| `jumping` | Startled small hop | 被叫醒的小弹跳 |
| `failed` | Sad failure state | 执行失败，伤心状态 |
| `waiting` | Waiting for user confirmation | 托腮/抱电脑等确认 |
| `running` | Using a laptop while executing a task | 正在使用电脑执行任务 |
| `review` | Happy success state | 执行成功，开心状态 |

## Files / 文件结构

```text
lax/
  pet.json
  spritesheet.webp
assets/
  hero.png
  promo-poster.png
  contact-sheet.png
  validation.json
```

## Validation / 校验

The pet was validated as a standard Codex pet spritesheet:

该宠物已按 Codex 标准动作表校验：

- `1536x1872` spritesheet
- 9 standard pet states
- 57 used animation frames
- transparent background
- no validation errors or warnings

## Credits / 制作说明

Character art was created with image2-based generation and assembled into a Codex-compatible animated pet.

角色视觉基于 image2 生成，并被整理为 Codex 可识别的动画宠物格式。
