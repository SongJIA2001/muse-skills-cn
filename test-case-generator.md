# 测试用例生成器 · Test Case Generator（中文版）

> 粘贴一个函数，得到包括你会跳过的边界情况在内的测试用例。

| 项目 | 内容 |
| --- | --- |
| 分类 | 开发（dev） |
| 类型 | 提示词包（prompt） |
| 版本 | 1.0.0 |
| 包含 | 提示词正文 |

## 它是做什么的

测试用例生成器是一个给「零测试的函数」用的提示词包。粘贴代码；得到正常路径、边界情况和错误情况的测试，每个名字都说明在验证什么，外加一个冲着那段代码里最可能藏着的 bug 去的测试。不可测的函数会得到一个重构建议，而不是脆弱的测试。

## 包含内容

- 带真实输入的正常路径测试
- 边界情况：空、null、零、边界值
- 带预期行为的错误情况
- 最可能藏 bug 的测试，附推理

## 示例

输入：一个 `calculateDiscount(price, code)` 函数。

输出（节选）：

```js
test('applies SAVE10 to a normal price', ...)

test('rejects an expired code', ...)

// 最可能的 bug：优惠码比较区分大小写，
// "save10" 会静默失败。这个测试把行为钉住。
test('handles lowercase promo codes', ...)
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它保存到 `~/workspace/prompts/test-case-generator.md`（文件夹不存在就建一个）。装好后它会确认已安装，并把全文展示给你。原文未设触发语，使用时把提示词连同函数代码一起粘贴即可。

## 安全说明

根据你粘贴的代码起草测试用例。绝不拿它们去运行任何东西。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Test Case Generator](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/test-case-generator.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: test-case-generator
description: 为一个函数生成测试用例：正常路径、你会跳过的边界情况和错误情况，每个测试都有说明在验证什么的名字。原文未设触发语，把提示词连同函数代码一起粘贴给 Muse 即可。

# 测试用例生成器

这个提示词包为一个函数生成测试用例。把它连同函数代码一起粘贴给 Muse。

> 用 [框架] 为这个函数写测试用例。覆盖：（1）带真实输入的正常路径；（2）边界情况：空、null、零、边界值和最大尺寸；（3）错误情况：无效输入，以及函数对每种输入应该怎么做；（4）一个针对最可能藏在这里的 bug 的测试，附注释说明为什么它最可能。规则：每个测试的名字要说明在验证什么；不测框架本身；如果函数按现在的写法不可测（隐藏依赖、没有接缝），就直说，并建议能解决问题的最小重构，而不是写脆弱的测试。
