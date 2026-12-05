# 照片配文写手 · Photo Caption Writer（中文版）

> 照片放进来，配文选项出去，还与平台相配。

| 项目 | 内容 |
| --- | --- |
| 分类 | 创意（creative） |
| 类型 | 提示词包（prompt） |
| 版本 | 1.0.0 |
| 包含 | 提示词文本 |

## 它是做什么的

照片配文写手是一个提示词包，专为那种照片已经就绪、文字却还没着落的时刻而备。每张照片给出五个选项：直截了当、幽默、极简、问题驱动、讲故事，匹配你的语气和发布平台，话题标签单独列出，绝不硬塞进配文里。

## 包含内容

- 五个风格各异的配文选项
- 与你过往帖子相匹配的语气
- 单独列出的话题标签
- 不编造照片细节

## 示例

输入：一张黄金时刻的露台照片，用于 Instagram。

输出（节选）：

```
1. 直截了当："September evenings on the deck."（九月的傍晚，在露台上。）
2. 幽默："The deck has entered its golden era."（这露台进入了它的黄金时代。）
3. 极简："Golden hour, earned."（黄金时刻，挣来的。）
4. 问题："Where are you watching the sun go down tonight?"（今晚你在哪里看日落？）
5. 故事："Three summers of projects and this is the payoff..."（三个夏天的折腾，这就是回报……）

话题标签：#goldenhour #decklife #newengland …
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/photo-caption-writer/SKILL.md`（保留 name / description 头信息与正文），装好后它会告诉你触发语。原版为提示词包，亦可按原版方式保存为 `~/workspace/prompts/photo-caption-writer.md` 直接调用。

触发语：「给这张照片写配文」「帮我想几条照片文案」。

## 安全说明

它根据你提供的照片和背景信息写配文。绝不发布任何东西。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Photo Caption Writer](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/photo-caption-writer.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: photo-caption-writer
description: 为一张照片写与发布平台相配的配文选项。触发语：「给这张照片写配文」「帮我想几条照片文案」（英文原版为提示词包，无固定触发语：把提示词连同照片和发布平台一起贴给 Muse 即可）。

# 照片配文写手

这个提示词包为一张照片写配文。把提示词连同照片、以及照片要发布到哪里，一起贴给 Muse。

> 为这张照片写 5 条配文选项，用于 [Instagram / X / Facebook]。风格要混搭：一条直截了当，一条幽默，一条极简（6 个词以内），一条带问题以带动回复，一条讲故事（2–3 句）。规则：匹配我的语气，[自行描述，或说「匹配我最近 3 条帖子的语气」]；配文本身不放话题标签（另行列出 5–8 个）；除非我要求，不要用表情符号；绝不编造照片里看不见的细节，不确定某样东西是什么时，就写得笼统一些。
