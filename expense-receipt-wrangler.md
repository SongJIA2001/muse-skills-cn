# 支出收据整理员 · Expense Receipt Wrangler（中文版）

> 给收据拍张照；它记下商家、日期、总额和类别。

| 项目 | 内容 |
| --- | --- |
| 分类 | 理财（money） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 指令、工作流、支出日志 |

## 它是做什么的

支出收据整理员把收据照片变成一份持续更新的 CSV 日志。给收据拍张照，它提取商家、日期、总额和类别，向 expenses.csv 追加一行，并用一行确认。随时可以要一份支出汇总。

## 包含内容

- 收据字段提取（商家、日期、总额、支付方式）
- 你的类别列表（设置一次，反复使用）
- 工作区里的 expenses.csv 日志
- 被要求时按类别出的支出汇总

## 示例

输入：一张 Market Basket 收据的照片。

输出：

```
Logged: Market Basket, $87.43, groceries
```

（已记录：Market Basket，87.43 美元，食品杂货。）

expenses.csv 增加一行：

```
2026-09-09,Market Basket,groceries,87.43,debit,receipt-0912.jpg
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/expense-receipt-wrangler/SKILL.md`（保留 name / description 头信息与目的、工作流、输出约定、操作规则四节），装好后它会告诉你触发语。

触发语：「记一下这张收据」「加上这笔支出」「追踪这张收据」。

## 安全说明

只读取你在聊天里给它的收据照片。在你的工作区里写一个 CSV 日志。绝不移动或删除你的照片。什么都不发送到任何地方。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Expense Receipt Wrangler](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/expense-receipt-wrangler.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: expense-receipt-wrangler
description: 把收据照片变成一份持续更新的支出日志：商家、日期、总额和类别追加到一个 CSV 里。触发语：「记一下这张收据」「加上这笔支出」「追踪这张收据」（英文原版触发语：log this receipt / add this expense / track this receipt）。

# 目的

让记账零负担：保持一份持续更新的支出日志。用户拍一张收据照片；这个技能提取字段并追加一行。

# 工作流

1. 读取收据照片。提取：商家名称、交易日期、总金额，以及照片上显示的支付方式。
2. 从用户的类别列表中分配一个类别。请用户把列表设置一次；在此之前使用：食品杂货、餐饮、交通、家居、健康、娱乐、其他。
3. 如果任何字段读不出来，只向用户询问那个字段。绝不猜金额。
4. 向工作区的 expenses.csv 追加一行：日期、商家、类别、总额、支付方式、照片文件名。
5. 用一行确认回来：商家、总额、类别。
6. 被要求时（「汇总一下我的支出」），按用户点名的日期范围按类别汇总。

# 输出约定

- expenses.csv：date,merchant,category,total,payment_method,photo
- 确认：每张收据一行
- 汇总：所请求范围内的类别总额，纯文本

# 操作规则

- 绝不猜总额或日期。照片不清楚时就问。
- 绝不移动、重命名或删除收据照片。
- 日志只存在于用户的工作区里。什么都不发送到任何地方。
- 绝不索要银行登录信息或卡号；照片是唯一的输入。
