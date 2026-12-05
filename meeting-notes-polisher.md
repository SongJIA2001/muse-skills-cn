# 会议笔记整理器 · Meeting Notes Polisher（中文版）

> 把原始会议笔记变成决策、有负责人的行动项和一份三行摘要。

| 项目 | 内容 |
| --- | --- |
| 分类 | 效率（productivity） |
| 类型 | 提示词包（prompt） |
| 版本 | 1.0.0 |
| 包含 | 提示词 |

## 它是做什么的

这个提示词包把一堆杂乱的会议笔记变成一份可以据此行动的记录。它提取出决策、带负责人和截止日期的行动项，以及会议留下的任何未决问题。最后是一份可以单独转发的三行摘要。

它按需运行一次，在你把笔记粘贴进聊天时触发。它从不碰日历或任务跟踪工具；产出由你复制到需要的地方。

没有点名负责人的行动项不会消失，也不会被猜一个名字。它留在名单里，标为「No owner assigned」，让你在会议决策无人跟踪之前就发现它。

## 包含内容

- 一个带 `[在这里粘贴原始会议笔记]` 槽位的填空式提示词模板
- 固定的输出格式：决策、行动项、未决问题、三行摘要
- 一条规则：不编造笔记里没写明的负责人、截止日期或决策

## 示例

**输入（节选）：**

```
Standup 9/8. Discussed the Q3 report delay. Sarah will pull the numbers by Friday.
Someone needs to email the client about the timeline. Still unclear if we're
using the old template or the new one.
```

**输出（节选）：**

```
## Decisions
- The Q3 report is delayed.

## Action items
- Pull the Q3 numbers | Owner: Sarah | Deadline: Friday
- Email the client about the timeline | Owner: No owner assigned | Deadline: No deadline set

## Open questions
- Are we using the old report template or the new one?

## Summary
The Q3 report is delayed and Sarah owns the numbers by Friday.
No one is assigned to email the client about the new timeline.
The report template to use is still undecided.
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按原样保存为可复用的提示词包（保留 name / description 头信息与提示词正文），装好后它会告诉你触发语。

触发语：「润色我的会议笔记」「整理这些笔记」「把我的会议笔记结构化」。

## 安全说明

只读取你粘贴到聊天里的笔记。它自己不写任何东西；只返回文本供你复制。绝不联系日历、任务跟踪工具或任何其他人。遇到缺失的负责人会标记出来，而不是猜一个。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Meeting Notes Polisher](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/meeting-notes-polisher.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: meeting-notes-polisher
description: 把原始会议笔记整理成决策、有负责人的行动项和三行摘要（提示词包）。触发语：「润色我的会议笔记」「整理这些笔记」「把我的会议笔记结构化」（英文原版触发语：polish my meeting notes / clean up these notes / structure my meeting notes）。

# 会议笔记整理器

把原始会议笔记粘贴到横线下方。把它们变成一份结构化的记录。

规则：

1. 把笔记读一遍。列出会议上做出的每一个决策。
2. 列出每一个行动项。每一项都给出任务、负责人和截止日期。
3. 如果一个行动项没有点名负责人，就在它旁边写「No owner assigned」（未指派负责人），而不是猜一个名字。
4. 如果一个行动项没有截止日期，就在它旁边写「No deadline set」（未设定截止日期）。
5. 列出笔记提出但没有回答的每一个未决问题。
6. 写一份三行的会议摘要。每行讲一个要点。
7. 不要添加笔记里没有写明的决策、行动项或问题。
8. 不要编造负责人、截止日期或下一步。

输出格式：

## Decisions（决策）

- [决策 1]
- [决策 2]

## Action items（行动项）

- [任务] | Owner: [姓名或 "No owner assigned"] | Deadline: [日期或 "No deadline set"]

## Open questions（未决问题）

- [问题 1]

## Summary（摘要）

[第 1 行]

[第 2 行]

[第 3 行]

--- NOTES ---

[在这里粘贴原始会议笔记]
