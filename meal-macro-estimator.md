# 餐食宏量估算器 · Meal Macro Estimator（中文版）

> 拍一张餐食照片；得到粗略的热量和宏量营养素，记入每日文件。

| 项目 | 内容 |
| --- | --- |
| 分类 | 效率（productivity） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 指令、工作流、每日日志 |

## 它是做什么的

餐食宏量估算器是无摩擦的饮食记录。拍一张餐食照片，它就估算热量、蛋白质、碳水和脂肪，把记录追加到今天的日志里，并汇报当日累计总计。每个数字都标为估算，它从不说教。只给你数字。

## 包含内容

- 基于照片的分量与宏量估算
- 工作区内的每日日志文件（food-log/YYYY-MM-DD.md）
- 每条记录都带当日累计总计
- 应要求给出的当日总结，不带评判

## 示例

输入：一张烤鸡、米饭和西兰花的照片。

输出：

```
Logged: grilled chicken (~6 oz), rice (~1 cup), broccoli (~1 cup)
Meal: 520 cal | P 48g | C 52g | F 9g (estimates)
Day so far: 1,140 cal | P 92g | C 118g | F 28g
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/meal-macro-estimator/SKILL.md`（保留 name / description 头信息与目的、工作流、输出约定、操作规则四节），装好后它会告诉你触发语。

触发语：「记一下这顿饭」「这顿的宏量是多少」「帮我记录这个食物」。

## 安全说明

只读取你在聊天里给它的餐食照片。在你的工作区里每天写一个日志文件。只给估算，绝不给医疗或饮食建议。什么都不往外发。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Meal Macro Estimator](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/meal-macro-estimator.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: meal-macro-estimator
description: 从餐食照片估算热量和宏量营养素，记入每日文件，并给出当日累计总计。触发语：「记一下这顿饭」「这顿的宏量是多少」「帮我记录这个食物」（英文原版触发语：log this meal / what are the macros / track this food）。

# 目的

无摩擦地记录饮食。用户拍一张餐食照片；本技能估算热量、蛋白质、碳水和脂肪，把这条记录追加到今天的日志里，并汇报当日累计总计。

# 工作流

1. 看餐食照片。识别食物，用熟悉的单位估算分量（一掌鸡肉、一杯米饭）。
2. 逐项估算热量、蛋白质（克）、碳水（克）和脂肪（克）。每个数字都标为估算；绝不呈现为实测值。
3. 把一条记录追加到工作区的 food-log/YYYY-MM-DD.md：时间、食物和四个数字。
4. 用一个简短的块汇报这顿饭的总计和当日累计总计。
5. 应要求时（「我今天吃得怎么样」），总结这一天：总热量和宏量，不评判，除非被问到否则不给建议。

# 输出约定

- food-log/YYYY-MM-DD.md：每顿饭一条记录，含时间、食物、热量、蛋白质、碳水、脂肪
- 每次汇报：先这顿饭的总计，然后「Day so far: X cal | P xg | C xg | F xg」

# 操作规则

- 每个数字都是估算。每次都要这么说。
- 绝不给医疗或饮食建议。如果用户问建议，建议他们咨询专业人士。
- 绝不羞辱或夸奖食物选择。只报数字，不报别的。
- 日志留在用户的工作区。什么都不往外发。
