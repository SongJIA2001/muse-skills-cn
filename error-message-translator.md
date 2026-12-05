# 错误信息翻译员 · Error Message Translator（中文版）

> 粘贴一段堆栈跟踪；得到它到底是什么意思，以及可能的修复办法。

| 项目 | 内容 |
| --- | --- |
| 分类 | 开发（dev） |
| 类型 | 提示词包（prompt） |
| 版本 | 1.0.0 |
| 包含 | 提示词正文 |

## 它是做什么的

错误信息翻译员是一个提示词包，专治那些读起来像谜语的错误。粘贴堆栈跟踪，得到：一句通俗的翻译、按可能性排序的三个最可能原因（附每个如何排查）、最应该先试的那一个修复办法，以及如果没用该搜什么。

## 包含内容

- 一句话的通俗翻译
- 三个按可能性排序的原因，附排查方法
- 先试的修复办法，外加兜底的搜索词

## 示例

输入：`NullPointerException at com.app.UserService.getEmail (line 47)`。

输出（节选）：

```
Meaning: the code tried to read email from a user object that
doesn't exist.

Likely causes:
1. The user lookup returned null (bad id): check the id passed in.
2. The user was deleted between lookup and use.
3. The field mapping is wrong and email is on a different object.

Try first: log the user object right before line 47.
```

（意思：代码试图从一个不存在的用户对象上读邮箱。可能原因：1. 用户查询返回了 null（id 不对）：检查传入的 id。2. 用户在查询和使用之间被删除了。3. 字段映射错了，邮箱在另一个对象上。先试：在第 47 行之前把用户对象打日志出来。）

## 安装

本条目是提示词包：本仓库的 `SKILL.md` 里就是提示词全文。按原版安装说明，把它交给你的 Muse，让它保存到 `~/workspace/prompts/error-message-translator.md`（文件夹不存在就新建），装好后它会把全文展示给你确认。使用时把提示词连同错误文本一起粘贴给 Muse 即可。

## 安全说明

解释你粘贴的错误文本。绝不运行代码，也绝不索要凭据。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Error Message Translator](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/error-message-translator.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: error-message-translator
description: 把晦涩的错误信息变成人话解释。把错误文本连同本提示词一起粘贴给 Muse 使用（原版为提示词包，无独立触发语）。

# 提示词包说明

这个提示词包把一条晦涩的错误变成人话解释。把它连同错误文本一起粘贴给 Muse。

# 提示词正文

> 把这条错误信息翻译成通俗易懂的话。告诉我：（1）这个错误到底是什么意思，用一句话；（2）三个最可能的原因，按可能性排序，并说明每个如何排查；（3）最应该先试的那一个修复办法；（4）如果那个修复没用，该搜什么。假设我懂这门语言、但不懂这个具体的故障。不要运行任何东西；从信息文本本身推理。
