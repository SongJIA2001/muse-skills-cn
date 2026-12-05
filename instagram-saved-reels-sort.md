# Instagram 收藏短视频分类 · Instagram Saved Reels Sort（中文版）

> 把你 Instagram 收藏的 reels 分进你自己的主题收藏夹，一次两页。

| 项目 | 内容 |
| --- | --- |
| 分类 | 效率（productivity） |
| 类型 | Muse 技能（skill） |
| 版本 | 1.0.0 |
| 包含 | 指令、Python 脚本、设置、复核文件 |

## 它是做什么的

Instagram 收藏短视频分类把你收藏的 reels 分进由你定义的主题收藏夹。它以小批量工作：取两页你的收藏帖子，保留其中的 reels，为每条写一行摘要供复核。Muse 按你自己的分流规则给每条 reel 分配主题，然后把映射好的 reels 移进你的 Instagram 收藏夹。

主题只需设置一次。设置过程会列出你现有的收藏夹，在 Instagram 上创建缺失的那些，并把你的规则保存在一个由你编辑的文件里。没有可用描述的 reels 会留在「收藏」里。每一批之后，Muse 会报告有多少条 reels 移进了每个收藏夹、哪些 reels 没有动，以及原因。

这个技能需要通过 instagram-cli 连接一个 Instagram 账号。它还需要作者放在 GitHub 上的脚本，那些脚本不在下面的来源里。你确认第一批之后，定时运行就可以给新收藏归档，例如每周一次。

## 包含内容

- 一次性设置脚本，用于主题、收藏夹和分流规则文件
- 带纯文本复核文件的批次抓取
- 按你批准的映射移动 reels 的分类步骤
- 进度状态保存在 ~/.instagram-saved-reels-sort/，而不是 /tmp
- 针对餐厅类 reels 的可选餐厅档案

## 示例

输入：「整理我的收藏短视频。」

第一批之后的输出：

```
已移动：AI 14、食谱 9、旅行 6
留在收藏：5（3 条没有描述，2 条主题不明确）
```

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它创建到 `~/workspace/skills/instagram-saved-reels-sort/SKILL.md`（保留 name / description 头信息与目的、要求、设置、工具、工作流、输出约定、操作规则各节），装好后确认并告诉你触发方式。

注意：这个技能还会运行来自 https://github.com/chinami-michaels/instagram-saved-reels-sort 的脚本，下面的来源里不包含这些脚本。在克隆任何东西之前，让 Muse 先告诉你它将下载什么，并等你点头。把仓库克隆到 ~/workspace/skills/instagram-saved-reels-sort，把它的 SKILL.md 与本来源比对，如有不同要告诉你。逐个读 bin/ 里的每个脚本、在运行前告诉你它们做什么。在你说开始之前，不要运行设置。

## 安全说明

这不是一个纯粹的「一贴即用」技能。下面的来源只有 SKILL.md。它运行作者 GitHub 仓库里的三个 Python 脚本，你必须克隆那个仓库。在提交的版本中，脚本只调用 instagram-cli，只写入 ~/.instagram-saved-reels-sort/ 之下。那个仓库此后可能已经变化。

它需要一个通过 instagram-cli 连接的 Instagram 账号。它从不索要密码或令牌。

设置过程可能在你的 Instagram 账号上创建新收藏夹。分类会把收藏的 reels 加入你的收藏夹。来源称没有任何东西会被删除、取消发布或取消收藏，脚本中也没有删除调用。

Muse 通过 instagram-cli 的媒体理解功能读取 reel 摘要，因此 reel 内容会由那个工具处理。

第一批由你确认。之后，定时运行可以不再逐批复核地归档 reels。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [Instagram Saved Reels Sort](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/instagram-saved-reels-sort.md)（原作者：chinami-michaels），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: instagram_saved_reels_sort
description: 把 Instagram 收藏的 reels 分进用户自己的主题收藏夹，以小批量、可复核的方式进行。当用户要求整理收藏的 reels、运行定时整理或处理收藏积压时使用。需要已连接的 Instagram 账号（instagram-cli）。（英文原版 name：instagram_saved_reels_sort）

# Instagram 收藏短视频分类

## 目的

把收藏的 Instagram reels 从未分类的「收藏」堆里移进用户自己的主题收藏夹，一次两页，且在任何移动发生之前都有人工复核环节。它专为成百上千条收藏积压而设计，也适合轻量的定时运行，让新收藏持续归档。

## 要求

- 智能体环境中要有 `instagram-cli` 工具可用，且用户的 Instagram 账号已连接（`instagram-cli accounts` 必须能返回一个账号）。这个技能是为 Muse 构建的；在其他平台上，请替换为列出收藏帖子、描述媒体、管理收藏夹、在收藏夹之间移动帖子的等效命令。
- Python 3（仅标准库）。

## 设置（一次性）

1. 运行 `python3 bin/setup.py`。它会验证 Instagram 连接、列出用户现有的收藏夹，并引导你定义主题。
2. 用户为每个主题选一个简短的主题键（例如 `ai`、`recipes`、`travel`）。尚不存在的收藏夹会在 Instagram 上创建。
3. 设置会写入 `~/.instagram-saved-reels-sort/config.json`（账号 id 和主题键 → 收藏夹 id 的映射）和一份初始的 `~/.instagram-saved-reels-sort/my-collections.md`。
4. 用户把自己的分流规则（哪些 reels 去哪里，外加边界情况）写进 `my-collections.md`。带完整示例的模板见 `references/collections-template.md`。这个文件是每一批处理的事实来源；口味变化时保持它更新。

## 工具

辅助脚本在 `bin/` 里；所有状态（配置、游标、批次文件）都放在 `~/.instagram-saved-reels-sort/`，绝不放在 `/tmp`——`/tmp` 可能在毫无预警的情况下被清空，让你在整理中途丢失进度。

- 取一批：`python3 bin/fetch_batch.py fetch 2 <label>`：拉取 2 页收藏帖子（每页 50 条），保留 reels，运行媒体理解，写出 `<label>_reels.json` 和 `<label>_review.txt`，并推进 `cursor.txt`。
- 重新同步丢失的游标：`python3 bin/fetch_batch.py advance <pages>`：向前走 N 页，不做处理。
- 给一批分类：`python3 bin/sort_batch.py --batch <label> --map <map.json>`：按 `{media_id: theme_key}` 映射把 reels 移进收藏夹。

收藏夹映射和分流规则：用户的 `my-collections.md`（模板：`references/collections-template.md`）。带示例和故障排查的分步说明：`references/batch-procedure.md`。餐厅档案（可选加入，针对美食地点类 reels 的逐店卫生检查 + 评价趋势报告）：`references/dining-dossier.md`。

## 工作流

1. 取一批（`fetch 2 <label>`），然后读 `<label>_review.txt`。
2. 按用户的 `my-collections.md` 给每条 reel 分配一个主题键，或者不分配（留在「收藏」里）。
3. 把映射写到 `<label>_map.json`（`{"<media_id>": "<theme_key>"}`），运行分类器。
4. 报告每个收藏夹的移动数量，外加未分类的剩余项及原因。对每一批重复这些步骤。

## 输出约定

每一批之后：移进每个收藏夹的数量 + 留下未分类的 reels 清单（附原因，例如没有描述）。

## 操作规则

1. 每批两页：让复核保持在人能看完的规模。只有被要求时才继续下一批，或在完整的定时运行中继续。
2. 绝不移动没有任何可用描述、也推断不出内容的 reel；无法分类的 reels 留在「收藏」里。
3. 写操作只在收藏夹之间移动帖子：不会删除、取消发布或在全局取消任何收藏。在第一次分类之前，把这一点清楚地告诉用户。
4. 游标文件是进度的事实来源；如果它看起来过期了，用 `advance` 重新同步，而不是猜页数。
5. 在无人值守运行之前，先让用户确认第一批的移动。之后，定时运行（例如每周一次）可以处理自上一批以来收藏的全部内容，直到追平。
6. 餐厅档案是可选加入的：一批处理完之后，对任何被分进美食/餐饮收藏夹、且是关于某家具体餐厅的 reel，提议做一份档案，或按需运行。绝不为每条美食 reel 自动运行。
