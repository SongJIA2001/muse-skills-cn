# 预订跟踪器 · Reservation Tracker（中文版）

> 每周扫描收件箱；一份清单列出每一个即将到来的预订。

| 项目 | 内容 |
| --- | --- |
| 分类 | 效率（productivity） |
| 类型 | 工作流（workflow） |
| 版本 | 1.0.0 |
| 包含 | 指令、工作流、日程 |

## 它是做什么的

预订跟踪器每周日早上运行，扫描你的收件箱找确认邮件：餐厅、酒店、航班、租车——然后给你一份按时间顺序排列的清单，列出所有即将到来的预订，显示的地方附确认码。

## 包含内容

- 每周一次的确认邮件清扫
- 只保留未来、按时间顺序排列
- 从邮件里抓取确认码
- 安静的周只有一行

## 示例

输出：

```
Upcoming reservations
This week:
- Fri Sep 18, 7:30 PM, Row 34, Boston (4 people, conf #R8231)
Later:
- Oct 2–5, Hotel, Portland ME (conf #H99120)
- Oct 9, 6:10 AM, BOS → DEN (conf #AA4K2Q)
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按工作流规范设置到 `~/workspace/skills/reservation-tracker/SKILL.md`（保留 name / description 头信息与日程、触发、步骤、输出、规则），默认日程为周日当地时间 09:00，设置前先与你确认或修改这个时间，装好后它会告诉你任务名和确认好的日程。

触发语：「我有哪些预订」「即将到来的订位」「帮我跟踪我的预订」。

## 安全说明

按你设定的日程，通过助手自己已连接的账号读取你的收件箱。只把清单写回给你。绝不预订、更改或取消任何东西。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Reservation Tracker](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/reservation-tracker.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: reservation-tracker
description: 每周扫描收件箱，汇总即将到来的预订：餐厅、酒店、航班、租车，列成一份按时间顺序的清单。触发语：「我有哪些预订」「即将到来的订位」「帮我跟踪我的预订」（英文原版触发语：what reservations do I have / upcoming bookings / track my reservations）。

# 预订跟踪器

schedule: 每周，周日当地时间 09:00（cron: 0 9 * * 0）。在第一次定时运行前与用户确认时间。

trigger: 定时时间，或手动提出「我有哪些预订」的请求。

steps:

1. 在收件箱里搜索确认邮件：餐厅订位、酒店和航班确认、租车、活动门票。
2. 逐项提取：是什么、在哪里、日期和时间、人数或显示的确认码。
3. 只保留未来的预订。已经过去的全部丢弃。
4. 按时间顺序排序，最近的在前。
5. 按「输出」的格式写出清单并发送。如果没有即将到来的预订，用一行说明。

output:

- 每条预订一行：日期/时间、是什么、在哪里，有确认码则附上
- 粗略分组：本周 / 以后
- 安静的周：「No upcoming reservations found.」（没有找到即将到来的预订。）

rules:

- 只读。绝不预订、更改或取消任何预订。
- 每个预订用最新的一封确认邮件；忽略被取代的邮件。
- 如果一封确认邮件含义不清，标为「check manually」（手动核查），而不是猜。
- 只在确认好的日程或被要求时运行。
