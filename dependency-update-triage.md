# 依赖更新分诊 · Dependency Update Triage（中文版）

> 把一份吓人的过期依赖清单，变成「现在可安全更新」「需要审查」和「暂缓」三个桶。

| 项目 | 内容 |
| --- | --- |
| 分类 | 开发（dev） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 指令、工作流、报告 |

## 它是做什么的

依赖更新分诊把 `npm outdated` 或 `pip list --outdated` 报告那堵吓人的墙，变成一份平静的计划。大多数开发者处理依赖更新只有两种方式：出于谨慎一年什么都不更新，或者一次全部更新、然后花一个周末解开坏掉的东西。这个技能提供了第三条路。它按跳跃类型给每个过期包分类，对重要的那些查更新日志和公告，然后把整份清单分进三个桶：现在可安全更新、需要审查、暂缓。补丁和安静的次要更新落进「现在可安全更新」，主要更新和来历不明的包落进「需要审查」，已弃用或冲突的包落到「暂缓」。

它绝不运行升级、绝不碰任何文件。它只读、只分类、只报告，然后按正确顺序把确切命令交给你，由你批准每一步。无聊的更新几分钟内就从你的心智负担里消失，有风险的那些则得到它们真正应得的关注，而不是你的笼统焦虑。

## 包含内容

- 解析 npm、pip、Cargo、Composer 等工具的过期输出的流程
- 给每个包做补丁、次要、主要跳跃分类
- 对主要跳跃审查更新日志和发布说明
- 弃用、撤回和安全公告检查
- 「现在可安全更新 / 需要审查 / 暂缓」分桶系统
- 按风险排序、带确切命令供批准的升级计划

## 示例

输入：粘贴进来的 `npm outdated` 输出，列了 5 个包。

输出：

```
Safe now (2)
- lodash: 4.17.20 to 4.17.21. Jump: patch. Note: patch release only.
- debug: 4.3.2 to 4.4.1. Jump: minor. Note: no breaking changes listed.

Needs review (2)
- express: 4.18.2 to 5.1.0. Jump: major. Note: major with migration guide.
- minimatch: 9.0.3 to 9.0.5. Jump: patch. Note: CVE fixed in latest, verify tests.

Hold (1)
- moment: 2.29.4 to 2.30.1. Jump: minor. Note: deprecated, plan a replacement.

Suggested order: run the safe-now patch, then the safe-now minor, then review express.
1. npm install lodash@4.17.21
2. npm install debug@4.4.1
3. Review the express 5 migration guide before upgrading.
```

（现在可安全更新（2）：lodash 4.17.20 → 4.17.21，补丁，仅补丁发布；debug 4.3.2 → 4.4.1，次要，未列破坏性变更。需要审查（2）：express 4.18.2 → 5.1.0，主要版本，带迁移指南；minimatch 9.0.3 → 9.0.5，补丁，最新版修复了 CVE，请验证测试。暂缓（1）：moment 2.29.4 → 2.30.1，次要，已弃用，规划替代品。建议顺序：先跑可安全更新的补丁，再跑次要更新，然后审查 express。第 3 步：升级前先看 express 5 迁移指南。）

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/dependency-update-triage/SKILL.md`（保留 name / description 头信息与目的、工作流、输出约定、操作规则四节），装好后它会告诉你触发语。

触发语：「帮我分诊一下依赖更新」「哪些依赖可以安全更新」「检查一下过期的依赖」。

## 安全说明

默认只读。它分类更新并写一份报告。除非你先逐条明确批准每个命令，否则绝不运行安装、升级或迁移命令，也绝不编辑包文件或锁文件。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Dependency Update Triage](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/dependency-update-triage.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: dependency-update-triage
description: 根据包管理器的输出，把过期依赖分类到「现在可安全更新」「需要审查」和「暂缓」三个桶里，并给出升级顺序。触发语：「帮我分诊一下依赖更新」「哪些依赖可以安全更新」「检查一下过期的依赖」（英文原版触发语：triage my dependency updates / which dependencies are safe to update / check outdated dependencies）。

# 目的

一份过期依赖清单是一堵版本号的墙，把真正重要的那两三个更新藏了起来。依赖更新分诊读这份清单，把每次版本跳跃分类为补丁、次要或主要，查清每个包已知的相关信息，然后把一切分进三个桶：现在可安全更新、需要审查、暂缓。结果是一份带操作顺序的升级计划，而不是猜谜游戏。

# 工作流

1. 收集过期清单。用户粘贴类似 `npm outdated`、`pip list --outdated`、`cargo outdated` 或 `composer outdated` 的命令输出，或者把助手指向项目目录、让它在那里运行只读的列表命令。
2. 对每个包，记录当前版本、最新可用版本和跳跃类型：补丁、次要或主要。
3. 对每次主要跳跃，查看真正的更新日志或发布说明。记录是否记载了破坏性变更、是否存在迁移指南、以及任何关联 issue 是否仍未关闭。
4. 检查每个包是否有弃用通知、被撤回的版本和已发布的安全公告。注明每条发现的来源。
5. 把每个包恰好分进一个桶：
   - 现在可安全更新：补丁或次要跳跃，没有公告、没有破坏性迹象。
   - 需要审查：主要跳跃、任何带未处理安全公告的包，或更新日志读不到的包。
   - 暂缓：已弃用的包、维护者已放弃的包，或已知与清单中另一个依赖冲突的更新。
6. 把「现在可安全更新」桶按风险从低到高排序：补丁在前，然后是版本距离最小的次要更新。
7. 按「输出约定」的结构写报告并发送。

# 输出约定

每个包一行，按桶分组，顺序为：现在可安全更新、需要审查、暂缓。每行包含：

- **包**：名称
- **当前到最新**：「1.4.2 到 1.4.9」
- **跳跃**：补丁、次要或主要
- **备注**：一句简短的分桶理由（例如「主要版本，带迁移指南」或「最新版修复了 CVE-2026-1140」）

最后给出建议顺序：先应用「现在可安全更新」，按风险从低到高，然后一次一个地处理「需要审查」。附上每一步的确切命令，好让用户批准并运行。

# 操作规则

- 未经用户先批准那条确切命令，绝不运行安装、升级或迁移命令。
- 绝不编辑 package.json、依赖清单文件、Cargo.toml、锁文件或 vendored 代码。分类是只读工作。
- 绝不编造更新日志内容。如果更新日志读不到，把包放进「需要审查」并说明更新日志未知。
- 把没有可读更新日志的主要跳跃当作「需要审查」，而不是「现在可安全更新」。
- 如果项目有测试套件，建议在每个桶处理完后、继续之前运行它，但未经批准不要运行。
