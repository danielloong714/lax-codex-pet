<p align="center">
  <img src="assets/promo-poster.png" alt="Lax Codex Friend Gen 2 poster" width="100%">
</p>

# Lax Codex Friend

**Lax Codex Friend** is a custom Codex desktop pet. The pet is named **Lax**: a relaxed, round-glasses cartoon work buddy with laptop actions, three-line motion marks, yellow dash effects, and tiny sparkle accents.

**Lax Codex Friend** 是一个为 Codex 定制的桌面宠物项目。宠物本体名为 **Lax**：圆眼镜卡通小人，带电脑动作、三横线动效、黄色短划和小星星特效。

<p>
  <img alt="Codex pet" src="https://img.shields.io/badge/Codex-Custom%20Pet-2f80ed">
  <img alt="Generation" src="https://img.shields.io/badge/Version-Gen%202-2f855a">
  <img alt="Spritesheet" src="https://img.shields.io/badge/Spritesheet-1536%C3%971872-28a745">
  <img alt="Frames" src="https://img.shields.io/badge/Frames-57-f0ad4e">
  <img alt="Validation" src="https://img.shields.io/badge/Validation-Passing-brightgreen">
</p>

## Preview / 预览

The README character art below uses the real Gen 2 transparent PNG assets, not hallucinated poster characters.

下面展示的角色图都来自真实的 Gen2 透明 PNG 素材，不使用海报模型额外脑补出来的人物。

![Lax Gen 2 contact sheet](assets/contact-sheet.png)

## 9 Transparent States / 9 张透明状态图

<table>
  <tr>
    <td align="center"><img src="assets/states/running-right.png" width="150"><br><code>running-right</code><br>向右移动</td>
    <td align="center"><img src="assets/states/running-left.png" width="150"><br><code>running-left</code><br>向左移动</td>
    <td align="center"><img src="assets/states/waving.png" width="150"><br><code>waving</code><br>挥手</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/states/jumping.png" width="150"><br><code>jumping</code><br>跳跃</td>
    <td align="center"><img src="assets/states/failed.png" width="150"><br><code>failed</code><br>失败/伤心</td>
    <td align="center"><img src="assets/states/waiting.png" width="150"><br><code>waiting</code><br>等待确认</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/states/running.png" width="150"><br><code>running</code><br>工作中</td>
    <td align="center"><img src="assets/states/review.png" width="150"><br><code>review</code><br>成功/开心</td>
    <td align="center"><img src="assets/states/idle.png" width="150"><br><code>idle</code><br>电脑待机</td>
  </tr>
</table>

## Install / 安装

Copy the `lax` folder into your Codex pets directory:

把 `lax` 文件夹复制到 Codex 的本地宠物目录：

```bash
cp -R lax ~/.codex/pets/lax
```

Then restart or refresh Codex and select **Lax** from the pet list.

然后重启或刷新 Codex，在宠物列表中选择 **Lax**。

## State Contract / 状态说明

| State | English | 中文 |
| --- | --- | --- |
| `idle` | Computer-ready idle, so active work never visually falls back to sleep | 电脑待机/工作姿态，避免工作中回落成睡觉 |
| `running-right` | Carrying a laptop while moving right | 抱着电脑向右移动 |
| `running-left` | Carrying a laptop while moving left | 抱着电脑向左移动 |
| `waving` | Friendly wave | 懒懒挥手 |
| `jumping` | Startled small hop | 被叫醒的小弹跳 |
| `failed` | Sad failure state | 执行失败，伤心状态 |
| `waiting` | Waiting for user confirmation | 抱电脑等确认 |
| `running` | Using a laptop while executing a task | 正在使用电脑执行任务 |
| `review` | Happy success state | 执行成功，开心状态 |

## Files / 文件结构

```text
lax/
  pet.json
  spritesheet.webp
assets/
  promo-poster.png
  contact-sheet.png
  gen2-9states.png
  states/*.png
  validation.json
```

## Validation / 校验

The Gen 2 pet was validated as a standard Codex pet spritesheet:

Gen2 已按 Codex 标准动作表校验：

- `1536x1872` spritesheet
- 9 standard pet states
- 57 used animation frames
- transparent background
- no validation errors or warnings

## Credits / 制作说明

Character states were created with image2-based generation, then assembled into a Codex-compatible animated pet. The poster background uses image2 styling, while all visible character poses in the poster and README come from the real Gen 2 transparent PNG assets.

角色状态基于 image2 生成，并整理为 Codex 可识别的动画宠物格式。宣传海报使用 image2 氛围底图，但海报与 README 中可见的人物全部来自真实的 Gen2 透明 PNG 素材。
