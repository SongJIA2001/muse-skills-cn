# Git 提交信息写手 · Git Commit Writer（中文版）

> 你的 diff 进去，规范提交信息出来。

| 项目 | 内容 |
| --- | --- |
| 分类 | 开发（dev） |
| 类型 | 提示词包（prompt） |
| 版本 | 1.0.0 |
| 包含 | 提示词正文 |

## 它是做什么的

Git 提交信息写手是一个为「对着空白提交信息发呆」时刻准备的提示词包。粘贴你的 diff，得到一条规范提交信息：类型选得对、摘要是简短的祈使句、正文解释改了什么和为什么。混杂的不相关改动会被指出、建议拆分；任何看起来像密钥的内容会最先被点出来。

## 包含内容

- 选对类型的规范提交格式
- 讲清「什么和为什么」的正文，不注水
- 混杂改动的拆分建议
- 在其他任何事之前先做密钥扫描

## 示例

输入：一个给 API 客户端添加重试逻辑的 diff。

输出：

```
feat(api): retry failed requests with backoff

The client gave up on the first 500. Now it retries up to
3 times with exponential backoff, then surfaces the error.
```

（译注：提交信息正文按原文示例保留英文——type 与摘要遵循 conventional commit 的英文惯例。）

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它保存到 `~/workspace/prompts/git-commit-writer.md`（文件夹不存在就创建）。装好后它会向你确认，并把全文展示给你。

## 安全说明

它根据你粘贴的 diff 起草一条提交信息。绝不提交或推送任何东西。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Git Commit Writer](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/git-commit-writer.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: git-commit-writer
description: 把你的代码差异（diff）变成一条规范提交信息（conventional commit）。这是一个提示词包（prompt pack），不是对话技能。用法：把提示词连同 diff 一起粘贴给 Muse。

# 提示词正文

这个提示词包根据你的 diff 写一条规范提交信息。把它连同 diff 一起粘贴给 Muse。

> 为这个 diff 写一条规范提交信息（conventional commit message）。格式：
>
> type(scope): 简短的祈使句摘要，最长 72 个字符。然后是
>
> 2 到 4 行正文，解释改了什么、为什么改，而不是怎么改，
>
> 怎么改 diff 本身已经说明了。规则：(1) 选对类型
>
> （feat、fix、docs、refactor、test、chore）；(2) 如果 diff
>
> 混杂了不相关的改动，就指出来，建议拆成
>
> 两个提交，而不是硬写一条信息；(3) 在其他任何事之前，
>
> 先标出 diff 中任何看起来像密钥或凭据的内容；(4) 不用
>
> 「various」「updates」之类的填充词。不要执行提交；只写信息。
