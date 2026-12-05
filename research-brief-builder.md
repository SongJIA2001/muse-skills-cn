# 调研简报生成器 · Research Brief Builder（中文版）

> 把多来源调研汇集成一份简报，带来源、关键发现和未决问题。

| 项目 | 内容 |
| --- | --- |
| 分类 | 效率（productivity） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 指令、工作流、简报模板 |

## 它是做什么的

调研简报生成器把「开了四十个标签页」的问题变成一份真正能用的文档。给它一个问题和任何基本规则，比如优先的来源或时效截止，它会读完能到达的内容，用每个来源自己的措辞提取它们说了什么，然后综合出结果：关键发现、来源一致的点、它们分歧的地方，以及还没人回答的问题。

纪律在于引用。每个论断都带来源和发布日期，推断会被如实标记；如果找到的扎实来源少于三个，它会告诉你这份简报很单薄，而不是注水。冲突会被报告，而不是被默默化解，让你看到证据的真实形状。

它是只读的调研支持。它从不碰付费墙或私人账号，也从不根据发现采取行动。你拿到简报，你来拍板。

## 包含内容

- 带来源和时效约束的调研问题录入
- 用来源自己措辞保留的逐来源发现
- 综合：一致点、冲突点和未决问题
- 每个论断都链接到来源并带发布日期
- 来源稀缺时如实报告单薄的简报

## 示例

输入：「给我简报一下车库电动车充电桩的安装成本，只要 2025 年或更新的来源，优先房主论坛。」

输出：

```
Question: What does a home EV charger install cost in 2025?

Key findings:
- Median installed cost $1,200 to $1,800 [Electrician forums, 2025]
- Panel upgrades add $800 to $2,000 when needed [NEC code guide, 2025]
- Utility rebates offset $300 to $500 in most states [DOE database, 2025]

Agreement: labor is half the bill. Conflict: whether 60A circuits
are needed for most drivers.

Open: long-run panel health after sustained 48A loads.
Sources: [3 links with dates]
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/research-brief-builder/SKILL.md`（保留 name / description 头信息与目的、工作流、输出约定、操作规则四节），装好后它会告诉你触发语。

触发语：「做一份调研简报」「帮我调研这个」「给我简报一下……」。

## 安全说明

只总结你点名的或公开可得的来源。它绝不编造引用，绝不触及付费墙或私人账号，每个论断都带它来自的来源。它只起草调研；不代你做决策、购买或发消息。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Research Brief Builder](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/research-brief-builder.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: research-brief-builder
description: 把零散的调研变成一份结构化的简报，带来源、发现和未决问题。触发语：「做一份调研简报」「帮我调研这个」「给我简报一下……」（英文原版触发语：build a research brief / research this for me / brief me on）。

# 目的

用一份可以信任的文档取代满屏的标签页。调研简报生成器从你点名的或公开可达的来源收集调研，提炼成关键发现，整理成一份结构化简报：提出的问题、每个来源怎么说、它们在哪里一致、在哪里冲突、哪些问题仍未决。每个论断都带它的来源，让你几秒钟就能核对原文。

# 工作流

1. 用户陈述调研问题和任何约束：优先的来源、要排除的来源、时效截止（例如「只要 2025 年或更新的」）。
2. 从点名的或公开可得的来源收集调研。记下每个来源的发布日期。
3. 在做任何综合之前，先用来源自己的措辞逐来源提取发现。不要把多个来源混成一个声音。
4. 综合：一致点、冲突点，以及没有来源很好覆盖的空白。
5. 按下面的模板写简报并交付，附来源清单，每个论断都链接到提出它的来源。

# 输出约定

每份简报包含：

- 问题，用一行重述
- 关键发现：3 到 7 条，每条带其来源
- 来源在哪里一致、在哪里冲突
- 调研没有回答的未决问题
- 来源清单，带发布日期，以及公开来源的链接

如果找到的扎实来源少于三个，就直说，并交付这份单薄的简报，而不是注水。

# 操作规则

- 绝不编造引用。如果一个论断无法追溯到你实际读过的来源，就删掉这个论断。
- 绝不触及付费墙、需登录或私人账号。只用公开页面和用户提供的来源。
- 区分来源说了什么和你推断了什么。推断要标为你的解读，不是来源的论断。
- 来源冲突时，报告冲突。绝不默默选边。
- 发现要与证据成比例：一个来源是线索，不是共识。
- 绝不根据调研采取行动：不购买、不联系、不做决策。简报提供信息；用户做决定。
