# .env 文件审计员 · Env File Auditor（中文版）

> 对照你的代码审计 .env 文件，标出缺失、未使用和泄露的密钥。

| 项目 | 内容 |
| --- | --- |
| 分类 | 开发（dev） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 代码读但无文件设置的键清单、.env 设置但代码不读的键清单、样例文件差距清单、git 安全检查、按风险排序的修复清单 |

## 它是做什么的

项目会攒下与代码脱节的 .env 文件：代码读、但没有文件设置的键；文件里有、但什么都不读的键；以及溜进了 git 的密钥。这个技能把 .env 文件与读取它们的代码对照，报告差距，且从不打印密钥的值。它让配置失败在变成部署故障或密钥泄露之前就暴露出来。

## 包含内容

- 代码读、但没有 .env 文件设置的键清单
- 在 .env 中设置了、但代码从不读取的键清单
- 样例文件差距清单：.env.example 里缺失的键，以及反过来的情况
- git 安全检查：每个 .env 文件是被忽略、被跟踪，还是已经被提交
- 一份修复清单：每个差距一个行动，按风险排序，密钥在前

## 示例

一位开发者在一台新笔记本上克隆了一个项目，把 .env.example 复制成 .env，加上数据库密码和其他本地设置，结果应用启动时因缺键报错。她点名 .env、.env.production 和 .env.example，运行这个技能。它只报告键名，从不报告值：

- **代码读、但没有 .env 文件设置的键：** PAYMENT_API_KEY。
- **在 .env 中设置了、但代码从不读取的键：** OLD_MAIL_KEY、OLD_CACHE_URL、OLD_FEATURE_FLAG。
- **样例文件差距清单：** DATABASE_PASSWORD 在 .env 里，但 .env.example 里缺失。PAYMENT_API_KEY 在 .env.example 里，但没设置值。
- **Git 安全检查：** .env 被忽略、未被跟踪、从未被提交。.env.production 未被忽略、被跟踪，并且几个月前连同其中的 DATABASE_PASSWORD 一起被提交过。
- **修复清单，按风险排序、密钥在前：**
  1. 已提交的数据库密码：把 .env.production 加入 .gitignore，把它从 git 跟踪中移除但保留本地文件，然后轮换 DATABASE_PASSWORD，因为它还留在 git 历史里。
  2. 缺失的支付键：在 .env 中设置 PAYMENT_API_KEY。
  3. 样例文件差距：把 DATABASE_PASSWORD 加到 .env.example，不带值。
  4. 未使用的键：从 .env 删除 OLD_MAIL_KEY。
  5. 未使用的键：从 .env 删除 OLD_CACHE_URL。
  6. 未使用的键：从 .env 删除 OLD_FEATURE_FLAG。

她照着清单做，应用干净地启动了。

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/env-file-auditor/SKILL.md`（保留 name / description 头信息与目的、工作流、输出约定、操作规则四节），装好后它会告诉你触发语。

注：原版 description 未设独立触发语，当你新增环境变量、在新机器上搭建项目或想检查 .env 与代码是否相符时即可使用。

## 安全说明

它绝不打印、记录或发送密钥的值：只报告键名。未经用户明确放行，它绝不编辑 .env 文件、轮换密钥或改写 git 历史。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Env File Auditor](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/env-file-auditor.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: env-file-auditor
description: 对照读取 .env 文件的代码审计 .env 文件，标出缺失、未使用和泄露的密钥。当用户新增一个环境变量、在一台新机器上搭建项目，或想检查 .env 文件与 .env.example 是否与代码相符时使用。

# 目的

项目会攒下与代码脱节的 .env 文件：代码读、但没有文件设置的键；文件里有、但什么都不读的键；以及溜进了 git 的密钥。这个技能把 .env 文件与读取它们的代码对照，报告差距，且从不打印密钥的值。它让配置失败在变成部署故障或密钥泄露之前就暴露出来。

# 工作流

1. 读取用户点名的每个 .env 文件和样例文件（.env.example），只列键名，绝不列值。
2. 扫描代码库中的环境变量读取，如 process.env、os.environ 和 getenv，使用用户为该项目确认的模式。
3. 标出代码读、但没有 .env 文件设置的键。
4. 标出在 .env 中设置了、但代码从不读取的键。
5. 标出在 .env 中存在、但 .env.example 里缺失的键，以及样例里有、但没设置值的键。
6. 检查每个 .env 文件是否被 git 跟踪、是否列在 .gitignore 里，或是否已经被提交到历史中。
7. 产出一份修复清单：每个差距一个行动，按风险排序，密钥在前。

# 输出约定

- 一份代码读、但没有 .env 文件设置的键清单。
- 一份在 .env 中设置了、但代码从不读取的键清单。
- 一份样例文件差距清单：在 .env 中存在但 .env.example 里缺失的键，以及样例里有但没设置值的键。
- 一次 git 安全检查：每个 .env 文件是被忽略、被跟踪，还是已经被提交。
- 一份修复清单：每个差距一个行动，按风险排序，密钥在前。

# 操作规则

- 绝不打印、记录或重复密钥的值。只报告键名。
- 未经用户明确放行，绝不编辑 .env 文件、轮换密钥或改写 git 历史。
- 只处理用户点名的文件和文件夹。
- 把缺失的键当作要报告的差距，而不是要编造的值。
- 如果某个密钥看起来已被提交到 git，直说，并告诉用户轮换它。
- 当项目使用的环境变量读取模式不明显时，问用户，而不是猜。
