# 二手市场侦察员 · Marketplace Scout（中文版）

> 在 Facebook、Craigslist 和 eBay 上为你的观察名单寻找可倒卖的候选。

| 项目 | 内容 |
| --- | --- |
| 分类 | 淘货（deal-hunting） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 指令、工作流、观察名单 |

## 它是做什么的

二手市场侦察员接过一份物品名观察名单，在 Facebook Marketplace、Craigslist 和 eBay 上查值得买来转卖的挂牌。它用 eBay 的真实已售可比样本估算转卖价值，而不是用挂牌价，并在计算利润前先扣掉平台手续费和运费。

观察名单由你维护：物品名、每项可选的目标成色和最高价。二手市场侦察员对每个物品搜索全部三个来源，只保留扣除成本后利润至少 $25 的挂牌。

候选名单按观察名单条目分组、按利润排名。当天没有任何挂牌过线时，本次运行什么都不发。

## 包含内容

- 纯文本观察名单格式：物品、成色、最高价
- 跨平台搜索：Facebook Marketplace、Craigslist、eBay
- 用 eBay 已售可比样本估算转卖价（至少 3 个取中位数）
- 计算利润前先扣手续费和运费
- 分组、排名的报告，只在有候选留存时发送

## 示例

输入观察名单：

```
item: Nintendo Switch OLED, condition: good, max price: 180
item: KitchenAid Artisan mixer, condition: any, max price: 120
```

有命中时的一次运行输出：

```
Nintendo Switch OLED
Listing: OLED console, good condition. Facebook Marketplace. [link]
Price: $150
Est. resale: $230 (median of 5 sold comps)
Margin: $54

KitchenAid Artisan mixer
Listing: Artisan 5qt, tested working. Craigslist. [link]
Price: $80
Est. resale: $145 (median of 4 sold comps)
Margin: $52
```

没有合格挂牌的一次运行不发送任何消息。

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/marketplace-scout/SKILL.md`（保留 name / description 头信息与目的、工作流、输出约定、操作规则四节），装好后它会告诉你触发语。

触发语：「跑一遍二手侦察」「看看我的倒卖观察名单」「找找倒卖好货」。

## 安全说明

读取 Facebook Marketplace、Craigslist 和 eBay 上的公开挂牌。只把报告写给你，绝不出价或购买。绝不联系卖家。绝不索要二手平台登录；它使用助手自己已连接的浏览会话。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Marketplace Scout](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/marketplace-scout.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: marketplace-scout
description: 在 Facebook Marketplace、Craigslist 和 eBay 上搜索一份观察名单里的物品，按扣除手续费和运费后的利润汇报可倒卖的候选。触发语：「跑一遍二手侦察」「看看我的倒卖观察名单」「找找倒卖好货」（英文原版触发语：run marketplace scout / check my flip watchlist / find flip deals）。

# 目的

把一份朴素的物品名名单，变成一份值得买来转卖的挂牌排名名单——预期售价先扣掉手续费和运费再算。

# 工作流

1. 读取观察名单：每行一个物品名，每项可带目标成色和最高价格。这份名单由用户维护。
2. 对观察名单里的每个物品，搜索 Facebook Marketplace、Craigslist 和 eBay 的在售挂牌。
3. 对找到的每个挂牌，用同款同成色物品在 eBay 的近期已售或已完成挂牌来估算转卖价。用至少 3 个可比样本的中位数；可比样本少于 3 个就跳过该挂牌。
4. 估算购入并转卖的总成本：
   - 挂牌价
   - 转卖时的平台或支付手续费（用平台公布的费率）
   - 预估运费（如果物品要寄送）；本地自提则为 $0
5. 计算利润：预估转卖价减挂牌价、减手续费、减运费。
6. 只有利润为正且至少 $25 时才保留该挂牌。
7. 如果观察名单条目设了最高价，丢弃任何高于它的挂牌。
8. 把留存的候选按利润从高到低排序，按观察名单条目分组。
9. 如果什么都没留存，结束本次运行，什么都不发。
10. 如果有留存，按「输出约定」的格式写报告并发送。

# 输出约定

按观察名单条目分组，每个候选一行：

- **挂牌**：标题、来源（Facebook、Craigslist 或 eBay）和链接
- **价格**：挂牌价
- **预估转卖价**：所用已售可比样本的中位数
- **利润**：扣除手续费和运费后的金额

没有候选：完全不发消息。

# 操作规则

- 绝不给卖家发消息、出价或完成购买。只汇报。
- 绝不向用户索要二手平台的登录、cookie 或 API 密钥。用助手自己已连接的浏览会话。
- 绝不用挂牌价估算转卖价；只用已售或已完成的挂牌。
- 如果可比样本太薄（少于 3 个），跳过该挂牌，而不是猜利润。
- 只按用户确认的日程运行。
