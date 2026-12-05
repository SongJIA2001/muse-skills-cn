# 平替查找器 · Dupe Finder（中文版）

> 说出一个产品名；得到不坑的更便宜替代品。

| 项目 | 内容 |
| --- | --- |
| 分类 | 购物（shopping） |
| 类型 | 提示词包（prompt） |
| 版本 | 1.0.0 |
| 包含 | 提示词正文 |

## 它是做什么的

平替查找器是一个提示词包，专治「我真的需要买这个牌子吗？」这个问题。说出产品名，得到按性价比排序的更便宜替代品，附诚实的取舍说明；如果没有更便宜的能接近原版，它会直说，并告诉你买原版。

## 包含内容

- 按性价比（而非只按价格）排序的替代品
- 每个选项诚实的「相当 vs 不如」拆解
- 真实评价门槛；不要假货

## 示例

输入：「用平替查找器找 Dyson V15。」

输出（节选）：

```
1. Shark Stratos, $299 vs $749
   Matches: suction, laser head. Falls short: bin size,
   battery by ~15 min.

2. Tineco S11, $249 ...
   Matches: weight, attachments. Falls short: filtration.

Verdict: the Shark gets you 85% there for 40% of the price.
```

（1. Shark Stratos，299 美元 对 749 美元。相当：吸力、激光探头。不如：尘桶容量、续航少约 15 分钟。2. Tineco S11，249 美元……相当：重量、配件。不如：过滤。结论：Shark 用 40% 的价格给你 85% 的体验。）

## 安装

本条目是提示词包：本仓库的 `SKILL.md` 里就是提示词全文。按原版安装说明，把它交给你的 Muse，让它保存到 `~/workspace/prompts/dupe-finder.md`（文件夹不存在就新建），装好后它会把全文展示给你确认。使用时把提示词连同产品名一起粘贴给 Muse 即可。

## 安全说明

根据公开的商品信息和评价来比较产品。绝不购买任何东西。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Dupe Finder](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/dupe-finder.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: dupe-finder
description: 为某个产品寻找更便宜的替代品（平替）。把产品名连同本提示词一起粘贴给 Muse 使用（原版为提示词包，无独立触发语）。

# 提示词包说明

这个提示词包为某个产品寻找更便宜的替代品（「平替」）。把它连同产品名一起粘贴给 Muse。

# 提示词正文

> 帮我找 [产品] 的更便宜的替代品（「平替」）。对每个替代品给出：名称、价格、它在哪些方面与原版相当、又在哪些方面不如原版，对取舍要诚实。按性价比排序，而不是只按价格。规则：（1）只推荐有真实评价支撑的产品，不要只有 3 条评价的不知名无牌商品；（2）说出原版做得更好的地方：如果没有更便宜的能接近原版，就直说，并告诉我买原版；（3）不要冒充品牌的假货或仿品。
