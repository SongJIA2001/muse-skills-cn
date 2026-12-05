# PIL 个人 Instagram 图书馆 · PIL: Personal Instagram Library（中文版）

> 把你收藏的 Instagram 帖子变成你自己电脑上一座私密、可搜索的图书馆。

| 项目 | 内容 |
| --- | --- |
| 分类 | 效率（productivity） |
| 类型 | Muse 技能（skill） |
| 版本 | 0.1.1 |
| 包含 | 指令、Python 包、本地数据库、MCP 服务器 |

## 它是做什么的

PIL 把你收藏的 Instagram 帖子变成一座可以搜索的私人图书馆。它把你的收藏合集和帖子复制到你电脑上的一个 SQLite 数据库里。它用视觉模型逐条阅读每篇帖子，添加摘要、要点和标签。然后 Muse 就能从这座图书馆里回答问题。

这不是一个纯粹的「一贴即用」技能。粘贴进来的 source 只是指令文件。真正能跑的代码是作者 GitHub 仓库里的一个 Python 包和一组脚本，设置过程会把它们装到你的电脑上。Muse 在下载或运行任何东西之前都会先问你。

你在自己的浏览器里关联你自己的 Instagram 账号。大型图书馆的提取很慢，所以 Muse 会在后台运行它，完成后告诉你。你可以把图书馆导出为 JSON 文件、HTML 仪表盘，或一个可安装的网页应用。一个只读的本地 MCP 服务器让 Muse 和其他 AI 客户端可以实时查询它。

## 包含内容

- 收藏合集与帖子的导入步骤，可安全断点续跑
- 视觉 AI 提取：摘要、要点、操作方法步骤和链接
- 来自文案关键词和文件夹名的打标签
- 导出：JSON、HTML 仪表盘和可安装的网页应用
- 可选的手机发布步骤：发布到你自己拥有的静态托管
- 只读 MCP 服务器，带五个工具：search_posts、get_post、list_folders、list_tags、library_stats

## 示例

输入：「设置 PIL 并索引我的收藏帖子。」

输出：Muse 检查 instagram-cli 是否列出了你的账号。如果没有，Muse 给你一个链接，让你在浏览器里连接 Instagram。然后它按顺序运行导入、提取和打标签，构建网页应用，并发给你一个 zip 文件，附三个安装步骤。之后你问「哪些收藏帖子提到了酸面包？」，Muse 搜索图书馆并列出匹配的帖子。

## 安装

把本仓库的 `SKILL.md` 内容交给你的 Muse，让它按 skill 规范创建到 `~/workspace/skills/pil/SKILL.md`（保留 name / description 头信息与目的、工具、首次运行、授权、操作规则各节），装好后它会告诉你触发语。

注意：这个技能还需要作者仓库 [pjpoulose/PIL](https://github.com/pjpoulose/PIL) 里的代码（一个 Python 包和若干脚本，本页的 source 并不包含它们）。在克隆、下载、安装或运行任何东西之前，Muse 必须先确切告诉你它将抓取和运行什么，并等你点头。绝不要在聊天里向它提供密码或令牌。

## 安全说明

这不是一个纯粹的一贴即用技能。下面的 source 只是指令文件。设置过程还会克隆作者的 GitHub 仓库、安装一个 Python 包和「mcp<2」依赖，并可能运行该仓库的 bootstrap 脚本。那部分代码不在本条目里，我们也没有审查过它。

它通过 instagram-cli 读取你自己的 Instagram 收藏帖子。你在浏览器里关联账号。source 称 Muse 绝不经手你的密码或令牌。

它在你的电脑上写一个 SQLite 数据库，以及 JSON、HTML 和应用导出。深度阅读步骤调用 instagram-cli 的 media-understanding，所以帖子内容会被那个工具处理，而不只是在你的机器上。

可选的手机步骤会把应用包发布到你选定的静态托管，需要你的托管令牌，令牌保存在本地配置文件里。把这一步看作上传你的图书馆。提交者所称「没有数据离开机器」并不覆盖这一步。

本地 MCP 服务器是只读的。Muse 在下载或运行任何东西之前都会先问你。

## 来源与致谢

本中文版套用自 [jongouveia/muse-skills](https://github.com/jongouveia/muse-skills) 中的条目 [PIL: Personal Instagram Library](https://github.com/jongouveia/muse-skills/blob/main/src/content/entries/pil-personal-instagram-library.md)（原作者：pjpoulose，源仓库：https://github.com/pjpoulose/PIL），结构与内容口径与原版保持一致，仅作中文转写。

---

## 技能全文（SKILL）

name: pil
description: 构建并查询个人 Instagram 图书馆（Personal Instagram Library）：把你收藏的 Instagram 帖子导入本地 SQLite 数据库，用视觉 AI 对它们做深度提取，再通过一个只读的本地 MCP 服务器实时查询这个图书馆。当用户想索引、搜索自己的 Instagram 收藏帖子，或就其内容提问时使用（原文为用途说明，无固定触发语）。

# PIL：个人 Instagram 图书馆

## 目的

把用户的 Instagram 收藏帖子变成一个私密、可查询的知识库，完全存放在用户自己的机器上：导入 → 深度提取 → 打标签 → 导出，外加一个只读 MCP 服务器，让 Cursor、Claude Code 或 Claude Desktop 可以实时查询它。

## 工具

辅助脚本都在 `bin/` 里，通过 `bin/pil_common.py` 共享配置。配置的解析顺序是：`PIL_CONFIG` 环境变量、`./pil.config.json`、`~/.config/pil/pil.config.json`（复制 `pil.config.example.json` 即可开始）。数据库是 `<data_dir>/pil.sqlite`；首次运行时会自动应用 `schema.sql`。

- `bin/ingest_saved.py [collection_id]`，第 1 步：收藏合集 → `folders`，收藏帖子 → `posts`/`post_folders`。通过游标文件支持断点续跑。
- `bin/extract_content.py`，第 2 步：视觉 AI 深度阅读（`instagram-cli media-understanding`）→ `knowledge` 行（摘要、要点、操作方法、链接）外加标签。支持断点续跑；每批 25 条。
- `bin/tag_all.py`，第 3 步：为标签少于 3 个的帖子打程序化标签（文案关键词 + 文件夹名）。
- `bin/export_web.py [output_path]`，第 4 步：导出静态 JSON，供任何 AI 工具手动使用。文案会被截断成片段，绝不逐字导出。
- `bin/export_html.py [output_path]`，第 5 步：自包含的 HTML 仪表盘（`pil_library.html`）：答案优先的搜索，带内联引用、来源卡片、结果太少时的兜底和追问提示，外加房间、标签、排序、阅读笔记。可从磁盘离线使用；用户可以把它当作网页应用放在桌面上。
- `bin/export_pwa.py [output_dir]`，第 6 步：可安装的 PWA 包（`index.html` + `manifest.json` + 离线 service worker + 图标），支持浏览器真正的「安装」提示，外加一键启动器：Mac 的 `Start PIL.app` 构建器（无终端窗口）、Windows 隐藏控制台的 `Start/Stop PIL.vbs`，以及通用的 `Start PIL.command`。通过 localhost 提供服务；Chrome/Edge 会自动提示，Safari/Firefox 手动添加（见 README）。
- `bin/publish_pwa.py <pwa_dir> [--provider netlify|manual]`，第 7 步：把 PWA 包发布到用户自己的私有静态托管，供手机安装；会写出 `phone.json` + `phone-qr.png`，让桌面端 PWA 显示一个带二维码的「把 PIL 装到手机上」面板。令牌存放在本地配置的 `publish` 部分，绝不提交。见 `MOBILE.md`。
- `bin/mcp_server.py`，基于 stdio 的只读 MCP 服务器。工具：`search_posts`、`get_post`、`list_folders`、`list_tags`、`library_stats`。

需要：`python3`、`instagram-cli`（见 Instagram 技能）、`pip install "mcp<2"`。

## 首次运行：为用户完成设置

当用户让你设置 PIL 时（例如粘贴了 README 里的提示词）：

1. 克隆仓库（或拉取最新），并在其中工作。Python/git/依赖可以由你来运行 `bootstrap.sh` / `bootstrap.ps1`，或者手动完成安装步骤。
2. 关联 Instagram：`instagram-cli accounts` 必须列出他们的账号。如果没有，获取连接 URL（`instagram-cli connect-url`），让用户在自己的浏览器里完成关联，然后重新检查。绝不要自己经手密码或令牌。
3. 按顺序运行流水线；每一步都支持断点续跑：`ingest_saved.py` → `extract_content.py` → `tag_all.py`。大型图书馆的提取很慢；在后台运行，完成后汇报。
4. 用 `export_pwa.py` 构建应用，然后**交付它**：把 PWA 文件夹打包成 zip，放进用户的文件区，并随回复一并附上，附上 3 个安装步骤（解压 → 双击 Start PIL → 点击安装）。同时运行 `export_web.py` 并附上 `web_data.json`：那是用户交给其他任何 AI 工具的文件。
5. 提供手机步骤：`publish_pwa.py` 需要他们的托管令牌；通过安全凭据流程收集，绝不在聊天里收。发布后，确保二维码/URL 送达他们手中（重新提供文件夹服务，或直接发送代码）。

每个阶段都让用户知情；只向用户索取只有他们能做的事情。

## 授权

用户自行关联自己的 Instagram 账号。`instagram-cli accounts` 必须列出它；该输出中的 `user_fbid` 作为 `account_id` 写入 `pil.config.json`。绝不索取、经手或存储密码、令牌或会话数据。流水线只读取用户自己的收藏帖子。

## 操作规则

1. **代码共享，数据留在家里。** 绝不复制、上传或提交用户的 `pil.sqlite`、导出文件、文案或账号 ID。这个包只包含代码、schema、配置示例和文档。
2. MCP 服务器在构造上就是只读的（SQLite `mode=ro`、仅 SELECT 的工具）。绝不添加写入工具。
3. 按顺序运行流水线：导入 → 提取 → 打标签。导入之后的任何时间都可以导出。
4. 深度提取的标题在 `extract_content.py` 里做了归一化（`_normalize_labels`）：各节读作 Context / Moment / Significance / Origin。不要重新引入「Cultural」这个词。
5. 保持这个文件精简。安装/使用文档在 `README.md` 里；每个客户端的 MCP 接线说明在 `references/mcp_clients.md` 里。
