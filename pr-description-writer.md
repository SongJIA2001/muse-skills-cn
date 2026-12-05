# PR 描述撰写器 · PR Description Writer（中文版）

> 粘贴一份 diff，得到一条清晰的 PR 标题和描述。

| 项目 | 内容 |
| --- | --- |
| 分类 | 开发（dev） |
| 类型 | 提示词包（prompt） |
| 版本 | 1.0.0 |
| 包含 | 使用说明、PR 模板 |

## 它是做什么的

PR 描述撰写器把一份 diff 变成可以直接送审的 pull request：一条祈使语气的标题，加上一份覆盖「改了什么、怎么改的、测试情况、上线风险」的描述。再也不用交「fixed stuff」式的 PR 了。

## 包含内容

- 标题规则（祈使语气、72 字符以内）
- 改了什么 / 怎么改 / 测试 / 风险四段模板
- 「尚未测试」如实写明的处理
- 看不清就问一个澄清问题，不猜

## 示例

输入：一份给结账 API 客户端加指数退避重试的 diff。

输出：

```
标题：给结账客户端加指数退避重试

改了什么：结账客户端现在会在请求失败后用指数退避重试（3 次），
不再第一次超时就直接失败。起因是上周网关 502 激增。

怎么改的：把原有的 fetch 调用包进 lib/checkout-client.ts 的
withRetry 里；退避间隔可配置。

测试：为退避间隔加了单元测试；对预发网关手动验证通过。

风险 / 上线：无。重试有上限，幂等键本来就在发送。
```

## 安装

把 `SKILL.md` 保存为 `~/workspace/prompts/pr-description-writer.md`，之后在 Muse 对话里按触发语调用；也可以直接粘贴 SKILL.md 全文使用。

## 安全说明

只使用你粘贴进来的 diff 或摘要。只把草稿写回给你。不会替你开 PR，也不会推送代码。

## 来源与致谢

中文版译自 jongouveia/muse-skills 的「PR Description Writer」条目（作者：Muse Skills editors）：https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/pr-description-writer.md

---

## 技能全文（SKILL）

name: pr-description-writer
description: PR 描述撰写器：粘贴 diff、提交列表或改动摘要，得到一条祈使语气的 PR 标题和一份结构完整的描述（改了什么 / 怎么改 / 测试 / 风险）。触发语：「帮我写 PR 描述」「起草一个 pull request」「把这些改动总结成 PR」（英文原版："write my PR description", "draft a pull request", "summarize these changes for a PR"）

# PR 描述撰写器

使用方法：粘贴一份 diff、一份提交列表，或一段用大白话写的改动摘要。它按下面的模板返回 PR 标题和描述。

把它保存为一个可复用的提示词包，名为「PR 描述撰写器」（保存路径 `~/workspace/prompts/pr-description-writer.md`）。

## 提示词

为这个 pull request 写标题和描述。读我粘贴的 diff 或摘要，产出：

**标题：** 一行，祈使语气，72 个字符以内（写「Add retry logic to checkout」，不要写「fixed stuff」）。

**描述，按这个结构：**

- **改了什么（What）：** 2–3 句，改了什么、为什么改。
- **怎么改的（How）：** 一小段写做法，点名动到的关键文件或模块。
- **测试（Testing）：** 如何验证的（新增的测试、手动步骤，或如实写明「尚未测试」）。
- **风险 / 上线（Risk / rollout）：** 审查者要注意的事项：数据迁移、开关切换、破坏性变更。没有就写「无」。

规则：写成果，不要逐个文件流水账。改动从 diff 里看不清时，问一个澄清问题，不要猜。整份描述控制在 250 词以内。
