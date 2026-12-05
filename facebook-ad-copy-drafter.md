# Facebook 广告文案起草员 · Facebook Ad Copy Drafter（中文版）

> 产品和受众输入；三个带不同钩子的广告变体输出。

| 项目 | 内容 |
| --- | --- |
| 分类 | 营销（marketing） |
| 类型 | 提示词包（prompt） |
| 版本 | 1.0.0 |
| 包含 | 指令、广告模板 |

## 它是做什么的

Facebook 广告文案起草员把一份产品描述和一个受众，变成三个可以直接粘贴的广告变体：直接好处、痛点、社会证明三个角度。每个都带正文、标题和描述，尺寸按 Facebook 的限制来。

## 包含内容

- 三个钩子变体（好处 / 痛点 / 证明）
- 带字符限制的正文、标题、描述
- 与受众匹配的语气
- 每个变体一行「何时使用」的指引

## 示例

输入：「手工浇注大豆蜡烛，24 美元，受众：购买家居装饰的 25–44 岁女性。」

输出（节选）：

```
Variant A (benefit):
Primary: Your living room, but it smells like a cabin weekend. (71)
Headline: Hand-Poured Soy Candles (24)
Description: 40-hour burn, cotton wick, $24.

Variant B (pain): Tired of candles that smell great for a day and
nothing by Friday? ...

Variant C (proof): 2,000+ five-star reviews. One scent people
reorder: Cedar & Smoke. ...
```

（变体 A（好处）：正文「你的客厅，但闻起来像在小木屋度周末。」（71 字符）；标题「手工浇注大豆蜡烛」（24 字符）；描述「40 小时燃烧，棉芯，24 美元」。变体 B（痛点）：「受够了第一天很香、到周五就没味的蜡烛了吗？……」变体 C（证明）：「2,000+ 条五星评价。有一款香味人们会回购：雪松与烟熏。……」）

## 安装

本条目是提示词包：本仓库的 `SKILL.md` 里就是提示词全文。按原版安装说明，把它交给你的 Muse，让它原样保存到 `~/workspace/prompts/facebook-ad-copy-drafter.md`，装好后它会告诉你触发语。

触发语：「写 Facebook 广告文案」「起草广告变体」「创建广告文案」。

## 安全说明

只使用你提供的产品和受众细节。只把广告草稿写回给你。绝不创建广告系列，绝不花任何钱。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Facebook Ad Copy Drafter](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/facebook-ad-copy-drafter.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: facebook-ad-copy-drafter
description: 输入产品和受众，输出三个带不同钩子的 Facebook 广告变体。触发语：「写 Facebook 广告文案」「起草广告变体」「创建广告文案」（英文原版触发语：write Facebook ad copy / draft ad variants / create ad copy）。

# 使用说明

描述产品和受众。它返回三个带不同钩子的广告变体，每个都带正文、标题和描述，可以直接粘贴进 Ads Manager。

把它保存为一个名为「Facebook Ad Copy Drafter」的可复用提示词包。

# 提示词正文

起草 Facebook 广告文案。我会给你：产品（是什么、价格、核心好处）、受众（他们是谁、在乎什么），以及目标（点击、注册、购买）。

1. 写三个变体，每个用一个不同的钩子：
   - 变体 A：直接好处（「你能得到什么」）。
   - 变体 B：痛点（「现在什么坏了」）。
   - 变体 C：社会证明或具体性（一个数字、一个评价的形态、一个具体细节）。
2. 每个变体包含：正文（125 个字符以内，以免被截断）、标题（40 个字符以内）和描述（一行）。
3. 让语气与受众匹配：对大多数人用通俗语言；只有受众真的用行话时才用行话。
4. 每个变体最后附一行：这个钩子是给谁的、什么时候用。

规则：不要虚假紧迫感（「只剩 3 个了！」），除非那是真的。不要你无法兑现的主张。绝不创建或投放广告系列：只出草稿。
