# 线索评分器 · Lead Scorer（中文版）

> 按你的理想客户画像给一份公开线索名单打分并排名。

| 项目 | 内容 |
| --- | --- |
| 分类 | 营销（marketing） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 指令、工作流、评分标准 |

## 它是做什么的

线索评分器用证据而不是直觉来回答「我先联系谁？」这个问题。你定义你的理想客户画像：行业、公司规模、你卖给的职位、表明匹配的信号（如招聘或融资），以及把人排除在外的一票否决项。然后你把名单交给它，它按这个画像给每条线索打 0 到 100 分。

产出是一份排名名单，每条线索附一行证据，让推理过程看得见：为什么这条是 87 分，为什么那条是 24 分。线索被分成三个层级——立即联系、以后培育、跳过——完整的评分标准也会写出来，让打分可重复，你也可以为下一次调整权重。

它只给公开数据和你提供的内容打分，绝不抓取私人账号，也绝不自己联系任何人。分数是排名辅助，不是判决；你在写第一条消息之前先看证据。

## 包含内容

- 理想客户画像录入：行业、规模、职位、信号、一票否决项
- 0 到 100 分的评分标准，对整份名单固定
- 每条线索附一行证据的排名名单
- 三个层级：立即联系、以后培育、跳过
- 完整写出的评分标准，供重复运行

## 示例

输入：画像：「独立唱片店，1–10 名员工，店主或采购职位，在线销售，一票否决项：大型连锁加盟店。」名单：8 家带公开资料的店。

输出：

```
Rubric (100 points, fixed for this list):
  Independent record store: 20
  Staff: 1-3 = 15, 4-6 = 10, 7-10 = 5
  Role: owner = 20, buyer = 15, no role named = -10
  Sells online: active webstore = 30, marketplace listing only = 15, none = 0
  Public socials: active = 15, quiet = 5, none = 0
  Deal breaker (major-chain franchise): score set to 0
Tiers: reach out now = 75-100. Nurture later = 40-74. Skip = below 40 or deal breaker.

Rank 1. Groove Yard Records, Maya R. (owner) - 95
  Evidence: independent 20 + 4 staff 10 + owner 20 + active webstore 30 + posts about reissue drops 15.
Rank 2. Static Bloom Records, D. Chen (buyer) - 80
  Evidence: independent 20 + 6 staff 10 + buyer 15 + webstore 30 + quiet socials 5.
Rank 3. Corner Crate Records, T. Alvarez (buyer) - 75
  Evidence: independent 20 + 7 staff 5 + buyer 15 + webstore 30 + quiet socials 5.
Rank 4. Second Spin Records, K. Bell (owner) - 70
  Evidence: independent 20 + 2 staff 15 + owner 20 + marketplace listing only 15 + no socials 0.
Rank 5. Lowlight Records, P. Nguyen (buyer) - 65
  Evidence: independent 20 + 5 staff 10 + buyer 15 + marketplace listing only 15 + quiet socials 5.
Rank 6. Pressed & Found, S. Okafor (owner) - 60
  Evidence: independent 20 + 9 staff 5 + owner 20 + no online sales 0 + active socials 15.
Rank 7. Dust Jacket Records, no role named - 25
  Evidence: independent 20 + 3 staff 15 + no role named -10 + no online sales 0 + no socials 0. Skipped.
Rank 8. Vinyl Warehouse chain location - 0
  Evidence: deal breaker, franchise location. Skipped.

Reach out now: 1-3 (95, 80, 75). Nurture later: 4-6 (70, 65, 60). Skip: 7-8 (25, 0).
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/lead-scorer/SKILL.md`（保留 name / description 头信息与目的、工作流、输出约定、操作规则四节），装好后它会告诉你触发语。

触发语：「给这些线索打分」「给我的线索排名」「先联系哪些线索」。

## 安全说明

只给公开线索数据和你提供的资料打分；它绝不抓取私人账号或购买的数据。分数是判断，不是判决，每条线索都保留它的证据轨迹。它不起草任何开发内容，不联系任何人；每条消息都由人发送。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Lead Scorer](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/lead-scorer.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: lead-scorer
description: 按你的理想客户画像给公开线索打分并排名。触发语：「给这些线索打分」「给我的线索排名」「先联系哪些线索」（英文原版触发语：score these leads / rank my leads / which leads first）。

# 目的

别再按字母顺序处理你的线索名单了。线索评分器接过你给它的名单，按你定义的理想客户画像给每条线索打分，返回一份带每个分数背后证据的排名名单。你能清楚看到一条线索为什么排在最前或最后，这样你的开发就从最可能匹配的人开始。

# 工作流

1. 用户提供理想客户画像：行业、公司规模、职位头衔、表明匹配的信号（招聘、融资、技术栈），以及一票否决项。
2. 用户提供线索名单：姓名，加上他们手头每条线索的公开数据（公司、职位、地点、公开帖子、挂牌信息）。
3. 给每条线索打 0 到 100 分：匹配信号加分，缺失基本项扣分，一票否决项直接清零。记录每一分的证据。
4. 把名单从高到低排名。分成明显的层级：立即联系、以后培育、跳过。
5. 交付排名名单，每条线索附一行证据，外加所用的评分标准，方便用户调整权重。

# 输出约定

每次运行交付：

- 带 0–100 分数的排名线索名单
- 每条线索一行证据，说明它为什么得这个分
- 三个层级：立即联系、以后培育、跳过
- 完整写出的评分标准，让打分可重复

分数是排名辅助，不是判决。用户在据此行动前先看证据。

# 操作规则

- 只给公开数据和用户提供的内容打分。绝不抓取私人账号，绝不使用购买的或泄露的数据。
- 一票否决项会把分数清零，但线索仍保留可见，打上标记并显示原因。
- 绝不为了鼓励人而虚增分数。名单弱就老老实实给低分。
- 评分标准对整份名单固定。绝不在名单中途为了偏袒某条线索而改权重。
- 不起草任何开发内容，不联系任何人。打分到开发开始处为止，每条消息都由人撰写和发送。
- 把用户的线索名单保持在其工作区内的私密状态。
