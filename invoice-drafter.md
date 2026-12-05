# 发票起草助手 · Invoice Drafter（中文版）

> 把已完成的工作和工时记录变成一份发票草稿；永远由人来发送。

| 项目 | 内容 |
| --- | --- |
| 分类 | 财务（money） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 指令、工作流、模板 |

## 它是做什么的

发票起草助手把一堆工时记录和任务笔记变成一份你可以放心发送的发票草稿。它把工作归成清晰的条目，用客户看得懂的语言写，而不是内部简写；计算小计、税额和总计，并把计算过程展示出来；再配上一段简短的散文摘要，说明这个账期做了什么。任何它不得不猜的地方都会变成明确的问题，让你在东西发出去之前先核实假设。

它只起草。绝不发送，绝不联系客户，绝不把任何东西标记为已付或定稿。每一次都由人审核和发送——这正是重点：繁琐的部分做完了，需要判断的部分仍然归你。

## 包含内容

- 带缺失字段提示的工时与任务笔记读取
- 用客户可读语言归并条目
- 展示计算过程的小计、税额和总计
- 一段简短的、可直接发给客户的散文摘要
- 一份假设清单，确保没有未经核实的内容被发出去

## 示例

输入：五条九月设计包月服务的工时记录，$150/小时。

输出：

```
DRAFT INVOICE: Acme Co. / September 2026
- Sep 8-12: Homepage wireframes, 8h x $150 = $1,200
- Sep 15-19: Checkout flow revisions, 6h x $150 = $900
Subtotal: $2,100 | Tax: n/a | Total due: $2,100
Terms: Net 15 (placeholder)

CLIENT SUMMARY
September covered two milestones: homepage wireframes and checkout
flow revisions, totaling 14 hours. Total due: $2,100.

QUESTIONS
- Confirm Sep 19 revision counts toward retainer hours.
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/invoice-drafter/SKILL.md`（保留 name / description 头信息与目的、工作流、输出约定、操作规则四节），装好后它会告诉你触发语。

触发语：「起草一张发票」「给……开一张发票」「给我的客户开发票」。

## 安全说明

只起草；它绝不发送发票，绝不联系客户，也绝不把任何东西标记为已付或定稿。每一次都由人审核和发送。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Invoice Drafter](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/invoice-drafter.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: invoice-drafter
description: 把已完成的工作和工时记录变成一份发票草稿和一份可直接发给客户的摘要。触发语：「起草一张发票」「给……开一张发票」「给我的客户开发票」（英文原版触发语：draft an invoice / make an invoice for / invoice my client）。

# 目的

把一份已完成工作的清单变成一份发票草稿，外加一份通俗易懂的摘要，让客户读完不用再追问。永远由人审核和发送；本技能绝不发送任何东西。

# 工作流

1. 读取工作内容：工时记录、项目笔记，或粘贴过来的已完成任务。缺了任何一项，就询问客户名称、费率、币种和账期。
2. 把记录归成发票条目：日期或里程碑、用客户语言写的工作描述、工时或数量、费率、单行小计。
3. 计算小计、税额（如果用户给了税率）和总计。把计算过程展示出来，方便人核对。
4. 起草一份可直接发给客户的摘要：做了什么、在哪个账期、应付总额，用两到三段短文字写清。
5. 按「输出约定」的格式写出草稿。绝不标为定稿，绝不发送，绝不在未询问的情况下改价。

# 输出约定

- **发票草稿**：客户名称、账期、条目（描述、工时或数量、费率、单行小计）、小计、税额、应付总额、付款条款占位符。
- **客户摘要**：简短的散文式回顾，说明工作内容和总额。
- **问题清单**：本技能不得不假设的一切，方便人在发送前核实。

# 操作规则

- 绝不发送发票或联系客户。
- 绝不自行定稿、标记已付或更改价格。
- 绝不编造工时、费率或日期；把缺口标为问题。
- 由人审核并发送。每一次都是。
