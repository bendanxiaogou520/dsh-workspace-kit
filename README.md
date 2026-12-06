<div align="center">

# DSH Workspace Kit

**Scripts and skills that keep an AI assistant's workspace from forgetting.**
**让 AI 助手记住你、管好文档、并且真的把备份推上去。**

[中文](#中文) · [English](#english)

</div>

---

## 中文

### 这是什么

一套跑在 AI 编程助手工作空间里的运维脚本 + 技能。

AI 助手最大的毛病是**会忘**：上下文一压缩、会话一换，昨天定下的规则、上周踩过的坑全没了。这套东西处理"记忆"这件事的三个具体故障：

| 故障 | 表现 | 脚本 |
| --- | --- | --- |
| 记忆膨胀 | 索引文件越写越长，每轮都塞进上下文，同一条事实还写了两遍 | `check_memory.py` |
| 项目页失忆 | 接手旧项目要从头顺读几千字，不知道看到哪了 | `check_pages.py` |
| 备份假象 | 本地天天 commit，远端一周没动，脚本还告诉你「已同步」 | `sync-to-github.ps1` |

### 三个脚本

**`check_memory.py`** — 六项体检：体积、单条长度、索引条数、重复、漏更新、日志超期。
只读只提示，`--fix` 只做一件事：把超期日志搬进归档。

**`check_pages.py`** — 给每个项目页顶部自动生成「速览块」：状态、规模、未完成待办、最近 5 条进度、**带真实行号的章节导航**。
接手时先读那 30 行，再按导航跳读，不用顺读几千字。

**`sync-to-github.ps1`** — 自动 commit + 推送，带系统代理自动探测、15 秒超时快速失败、推完再向远端确认一次。

> ### 这个脚本里有个真实的坑
>
> 早期版本用 `git log @{u}..HEAD` 判断「有没有东西要推」。如果分支**没有设置上游跟踪**，这条命令直接报错、错误又被 `2>$null` 吞掉 —— 结果永远显示「already in sync」。
>
> 作者的文档备份因此**整整七天没推上去**，本地 commit 攒了 61 个，而每次运行都告诉他「已同步，无需推送」。
>
> 现在的版本会显式检查上游：没有就自动 `--set-upstream-to`，实在不行就明确报错让你 `git push -u`。
>
> **教训：任何「什么都没发生」的判断，都要先确认判断本身没失败。**
>
> 同一类问题还有两个，都在 2026-11-26 修掉：
>
> **① 远程校验没走代理。** 推送走的是探测到的代理，推完的确认却直连 `git ls-remote`。直连取不到结果 → 确认行被静默跳过 → **推送明明成功了，看起来却像失败**。现在复用同一个代理。
>
> **② 索引表只认 3 列。** `check_memory.py` 读索引条数时写死了「第 3 格必须是数字」，遇到两列表格（`| 项目 | 30 |`）会**静默跳过整行** —— 检查看起来在跑，实际上一个数都没核对。**这种「假检查」比没有检查更危险**，因为它给了虚假的安心。现在 2 列和 3 列都认。

### 技能已独立成仓

技能不再放在本仓库，统一移到 **[dsh-skills](../dsh-skills)** —— 那里有 8 个技能，本仓原来的这两份也在其中（`android-webview-app`、`dsh-plugin-recovery`）。

本仓库只保留三个脚本。

### 用法

```bash
# 放进你的工作空间
cp scripts/* <workspace>/tools/

python tools/check_memory.py
python tools/check_pages.py --fix
powershell -File tools/sync-to-github.ps1
```

脚本默认假设这样的目录结构（目录名可用环境变量覆盖）：

```
<workspace>/
  profile.md              # 身份档案
  memory/
    MEMORY.md             # 索引（纯路由表，目标 <=12K 字符）
    journal.md            # 最近 3 天日志      <- DSH_MEM_JOURNAL
    archive/              # 超期归档           <- DSH_MEM_ARCHIVE
    tech/                 # 技术专题（单文件 <=25K） <- DSH_MEM_TECH
    lessons/              # 行为规则（可选）
  projects/*.md           # 一条项目线一页
  .git/
```

### 阈值（`check_memory.py` 顶部，觉得吵就调）

| 常量 | 默认 | 含义 |
| --- | --- | --- |
| `MAX_MEMORY_CHARS` | 12000 | 索引上限。超了说明又在往里塞正文 |
| `ITEM_MAX["项目"]` | 300 | 项目钩子单条上限（一行就够） |
| `ITEM_MAX["技术"]` | 400 | 技术钩子单条上限 |
| `TECH_FILE_MAX` | 25000 | **单个 tech 文件上限**，超了该拆专题 |
| `RECENT_KEEP_DAYS` | 3 | 日志保留天数 |
| `DUP_RATIO` | 0.30 | 重叠率超过算"抄" |

### 适配说明

- `check_pages.py` 完全自适应：根目录从脚本自身位置推出来，拷到哪都能跑。
- `check_memory.py` 认的是 MEMORY.md 里的固定小节标题（档案/偏好/学业/项目/技术/其他），改几行正则就能用在别的格式上。目录名走环境变量，不用改代码。
- `sync-to-github.ps1` 只依赖 git 和一个配好的 origin，分支名自动读取。
- **`--fix` 不生成 `.bak`**：只搬日志，不备份。改文件前要留退路就自己复制一份。

### 适配说明

- `check_pages.py` 完全自适应：根目录从脚本自身位置推出来，拷到哪都能跑。
- `check_memory.py` 认的是 MEMORY.md 里的固定小节标题，改几行正则就能用在别的格式上。
- `sync-to-github.ps1` 只依赖 git 和一个配好的 origin，分支名自动读取。

<sub>从一个真实用了 40 多天的 AI 工作空间里长出来的，不是设计出来的。</sub>

---

## English

### What this is

Ops scripts and skills for an AI assistant's long-term workspace.

The hard problem isn't writing code — it's **memory**. Compress the context or start a new session, and yesterday's rules and last week's mistakes are gone. These three scripts target the three ways that breaks:

| Failure | What it looks like | Script |
| --- | --- | --- |
| Memory bloat | The index file grows every day, loads on every turn, and duplicates itself | `check_memory.py` |
| Project amnesia | Picking up an old project means scrolling thousands of words to find where you were | `check_pages.py` |
| Fake backups | Commits every day, remote untouched for a week, and the script says "already in sync" | `sync-to-github.ps1` |

### The scripts

**`check_memory.py`** — seven checks: size, per-entry length, index counts, per-file tech size, duplication, staleness, log age. Read-only by default; `--fix` only archives old logs (no `.bak`).

**`check_pages.py`** — writes a "summary block" at the top of every project page: status, size, open TODOs, last five progress notes, and a section index **with real line numbers**. Read 30 lines instead of 5,000.

**`sync-to-github.ps1`** — commits and pushes with automatic proxy detection, a 15-second fast fail instead of a multi-minute hang, and a post-push remote confirmation.

> ### The bug worth reading
>
> The early version decided "is there anything to push?" with `git log @{u}..HEAD`. With **no upstream branch configured**, that command errors out and the error was swallowed by `2>$null` — so it always reported "already in sync".
>
> The author's documentation backup sat **seven days / 61 commits** behind, while every run cheerfully said there was nothing to push.
>
> Now it checks the upstream explicitly and sets it when missing.
> **Lesson: any "nothing happened" verdict has to confirm that the check itself didn't fail.**
>
> Two more of the same family, both fixed on 2026-11-26:
>
> **1. The remote check bypassed the proxy.** The push went through the detected proxy, but the confirmation afterwards called `git ls-remote` directly. Direct connections returned nothing, the confirmation line was silently skipped, and **a successful push looked like a failure**. It now reuses the same proxy.
>
> **2. The index parser only accepted three columns.** `check_memory.py` hard-coded "the third cell must be a number", so a two-column table (`| Items | 30 |`) was **skipped silently** — the check appeared to run while verifying nothing. **A fake check is worse than no check**, because it buys false confidence. Both shapes are accepted now.

### Skills moved

The skills now live in **[dsh-skills](../dsh-skills)** — 8 skills, including the two formerly kept here (`android-webview-app`, `dsh-plugin-recovery`).

This repo keeps only the three scripts.

### Usage

```bash
cp scripts/* <workspace>/tools/

python tools/check_memory.py
python tools/check_pages.py --fix
powershell -File tools/sync-to-github.ps1
```

MIT licensed. Issues and PRs welcome.

<sub>Grown out of 40+ days of real use, not designed in advance.</sub>
