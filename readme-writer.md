# README 写手 · README Writer（中文版）

> 指向一个仓库，得到一份真正的 README 草稿：安装、用法、配置。

| 项目 | 内容 |
| --- | --- |
| 分类 | 开发（dev） |
| 类型 | 提示词包（prompt） |
| 版本 | 1.0.0 |
| 包含 | 提示词文本 |

## 它是做什么的

README 写手是一个提示词包，适合那些还没有 README 的仓库。把代码指给它，你会得到一份真正的草稿：是什么与为什么、确切的快速开始命令、每个环境变量的说明、用法示例和开发设置。每条命令都来自仓库本身；任何无法核实的内容都会被标出来。

## 包含内容

- 「是什么与为什么」的开篇段落
- 经核实的快速开始命令
- 完整的配置与环境变量参考
- 用法示例和开发设置

## 示例

输入：一个小型 CLI 工具仓库，带 package.json 和 .env.example。

输出（节略）：

```markdown
# bill-tracker

监视周期性扣费并报告每月总额。

## Quickstart

npm install

cp .env.example .env

npm start

## Configuration

| Var | What it does |
| DATABASE_URL | Postgres connection [unverified] |
```

## 安装

本条目是提示词包：把 `SKILL.md` 里的提示词正文保存到 `~/workspace/prompts/readme-writer.md`（没有这个文件夹就新建一个）。使用时把提示词连同仓库路径或内容一起粘贴给 Muse 即可。

## 安全说明

根据你指向的仓库起草文档。绝不提交或发布任何东西。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [README Writer](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/readme-writer.md)（原作者：Muse Skills editors），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: readme-writer
description: 一个提示词包：指向一个仓库，生成一份真正的 README 草稿：安装、用法、配置。使用时把提示词正文连同仓库路径或内容一起粘贴给 Muse（本条目为提示词包，无固定触发语）。

# README 写手（提示词包）

这个提示词包根据一个仓库起草 README。

把这段提示词连同仓库路径或内容一起粘贴给 Muse。

> 为这个仓库写一份 README。结构：（1）一段话讲清是什么、为什么；（2）快速开始，从克隆到跑起来的确切命令；（3）配置，每个环境变量和配置文件及其作用；（4）用法，主要命令或 API，每个附一个示例；（5）开发，如何运行测试和参与贡献。规则：（1）每条命令都必须来自仓库本身（package.json、Makefile、文档），绝不编造命令；（2）任何你无法核实的内容标上 [unverified]；（3）保持易扫读：标题、代码块、段落不超过 4 行。不要提交；只起草。
