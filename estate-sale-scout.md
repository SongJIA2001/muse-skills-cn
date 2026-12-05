# 遗产出售侦察员 · Estate Sale Scout（中文版）

> 周四晚上扫描周末的遗产出售，按你的类别排序。

| 项目 | 内容 |
| --- | --- |
| 分类 | 优惠捡漏（deal-hunting） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 指令、工作流、报告格式 |

## 它是做什么的

遗产出售侦察员在周四晚上读完周末的遗产出售信息，按你的收藏类别排序：这样周五早上你就能拿到一份入围名单——值得你花周六去的出售，按路线顺序排好——而不是开车跑六场、什么都没找到。

## 包含内容

- 你半径内的周末遗产出售扫描
- 基于信息文本和照片的类别匹配打分
- 前 5 名入围名单，带车程和周六路线
- 冷清周末时诚实的「这周什么都没有」

## 示例

输出：

```
Weekend shortlist (Sat Sep 12)

1. 42 Elm St, Tewksbury, Sat 9-3
   Vinyl + cameras in photos. 18 min drive.

2. 9 Birch Ave, Andover, Sat 8-2
   Tools and stereo gear listed. 6 min drive.

Suggested route: Birch Ave at 8, Elm St by 9:30.
Honorable mentions: 3 more, none in your categories.
```

（周末入围名单（9 月 12 日周六）：1. Tewksbury 榆树街 42 号，周六 9 点到 15 点，照片里有黑胶唱片和相机，车程 18 分钟。2. Andover 桦树大道 9 号，周六 8 点到 14 点，信息里有工具和音响设备，车程 6 分钟。建议路线：8 点 Birch Ave，9:30 前到 Elm St。荣誉提名：还有 3 场，都不在你的类别里。）

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/estate-sale-scout/SKILL.md`（保留 name / description 头信息与目的、工作流、输出约定、操作规则四节），装好后它会告诉你触发语。

触发语：「侦察一下这周末的遗产出售」「最近有什么好的遗产出售吗」「规划我周六的出售路线」。

## 安全说明

只在你设定的计划下读取公开的遗产出售信息。只给你写一份带排名的入围名单，不做任何其他事。绝不联系组织者，绝不购买任何东西。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Estate Sale Scout](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/estate-sale-scout.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: estate-sale-scout
description: 周四晚上扫描周末的遗产出售（estate sale）信息，按你的收藏类别排序，让你周五早上就知道该去哪。触发语：「侦察一下这周末的遗产出售」「最近有什么好的遗产出售吗」「规划我周六的出售路线」（英文原版触发语：scout this weekend's estate sales / any good estate sales coming up / plan my Saturday sales route）。

# 目的

遗产出售奖励早起的人和消息灵通的人。这个技能在周四晚上读完周末的出售信息，按你真正收藏的东西排序，让你的周六花在值得去的那两场上，而不是开车跑六场。

# 工作流

1. 只问用户一次：出发地（用于算车程）、搜索半径，以及按优先级排序的收藏类别（如黑胶唱片、相机、工具、中世纪家具）。
2. 被要求时（或按计划在周四晚上）：从主要信息站拉取半径内周末的遗产出售信息。
3. 给每场出售打分：信息照片或描述中的类别匹配（顶级类别每个 2 分，较低的每个 1 分），车程超过 30 分钟的部分每 15 分钟扣 1 分。
4. 按「输出约定」的结构报告前 5 名，其余的作为一行的荣誉提名。

# 输出约定

- 周末入围名单：前 5 场出售，带排名：地址、日期/时间、为什么得这个分（匹配了哪些类别）、车程
- 荣誉提名：其余每场一行
- 建议路线：周六早上拜访首选的顺序
- 冷清的周末：「这周你的类别里什么都没有。」

# 操作规则

- 只看公开信息。绝不联系组织者或回复参加确认。
- 分数来自信息文本和照片，而不是假设。如果一条信息含糊，就直说，而不是把它抬高。
- 车程是估算。注明来源（地图）；绝不把它呈现为精确值。
- 每次请求或每次计划中的周四运行只扫描一次。不要整个周末滴灌式地发提醒。
