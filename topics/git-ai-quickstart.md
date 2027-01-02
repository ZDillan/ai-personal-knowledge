# AI 时代 Git 速通：非程序员版本管理与多 Agent 协作备忘

> 来源视频：抖音「鳕小堡Cody」《人人都能看懂的 AI 时代 Git 速通教程》
> 原始链接：https://v.douyin.com/L5PkgMx5Gh0/ ；解析后作品页：https://www.iesdouyin.com/share/video/7725647502527040806/
> 整理时间：2027-01-02
> 整理方式：平台返回的高质量文本（语音转写 + 画面文字识别）。同音错字按上下文校正，未逐帧核对；视频内容以“视频大意”表述，命令部分为 Git 官方文档等公开资料补充，不是视频逐字字幕。
> 适用对象：不写代码、但用 AI Agent 管理论文、文档、提示词或小项目的人。命令在 Windows 原生 PowerShell 或安装 Git 后自带的 Git Bash 中均可执行，不依赖 WSL。

## 0. 一句话结论

Git 不是程序员专属的“代码工具”，而是给任何纯文本文件（Markdown、LaTeX、提示词、配置、表格 CSV 等）做**存档、对比、分支试错和多人/多 Agent 协作**的版本管理工具。日常只需理解“工作区 → 暂存区 → 提交历史”三件事；让 AI 替你敲命令，你负责确认提交内容、处理冲突和检查结果。

## 1. 视频讲了什么（按原片顺序的大意）

1. **不写代码也值得学**：视频开场称，即使一行代码都不写，也建议掌握 Git。它能管理提示词、论文（LaTeX）、文档（Word）、PPT、设计图（PS）等内容的版本。
2. **起源**：Git 诞生于 2005 年。Linux 内核开发中多人同时改代码、最后要合并成一个版本，Linus Torvalds 因此做了 Git，后来成为全世界程序员的标配。
3. **安装与初始化**：Git 是命令行工具，按操作系统安装即可；能操作电脑的 AI 助手也可以代装。新建项目文件夹后，让 AI“使用 Git 管理当前项目”，初始化后文件夹里会出现隐藏的 `.git` 目录，以后的版本都存在这里；平时写文件的文件夹叫**工作区**。
4. **暂存与提交**：以论文为例，文件有 `论文.tex`、`参考文献.bib`、`走访笔记.md`。“暂存”就是选好这次准备提交的内容（视频大意：只暂存论文，参考文献和走访笔记先别动）；**提交（commit）**是按暂存区内容给项目拍一张快照。
5. **提交历史图**：每个提交是一个节点，节点之间的连线表示“这一版从哪一版接着改”。视频强调：所有命令本质上都在操作这张提交历史图，看懂它就掌握了 Git 的精髓。
6. **对比与找回**：想知道两版改了什么，用 **diff** 比较；纯文本文件（Markdown、LaTeX）能逐行列出改动，Word/PPT/PS 等二进制文件做不到逐行对比。
7. **分支**：主分支叫 `main`，习惯把确认能用的稿子放在上面；从 main 开一条分支专门改开头，分支像“游标/书签”，提交后只有当前分支的游标前进，main 保持不动，切回 main 仍是原稿。
8. **多 Agent 并行与 Worktree**：同一个文件夹同一时刻只能停在一条分支上；两个 Agent 各自拿着旧稿、整篇保存，后保存的可能覆盖前一个修改。解决办法是 **worktree**：给每条分支单独开一个文件夹，多个文件夹共用同一个 Git 仓库；Git 会阻止同一条分支被两个工作目录同时检出。两个 Agent 各自在自己的文件夹里提交，互不覆盖。
9. **合并与冲突**：把分支改动合回 main 叫 **merge**。如果 main 期间没动过，可直接快进合并；如果两边改了同一句话且改法不同，Git 无法自动决定保留哪种，就会报**合并冲突**。人工（或让 AI 辅助）选好保留内容、删掉冲突标记，重新暂存并提交，冲突即解决。
10. **远端备份与协作**：本地文件和 `.git` 历史在同一块硬盘上，硬盘损坏会一起丢；可在 GitHub 建**私有仓库**，把 main 推送（push）上去，论文和全部提交记录一起异地备份。也可使用国内的 Gitee（码云）或自建 GitLab。给协作者开权限后，对方用 clone 把仓库完整复制到自己电脑；commit 只保存在本地，push 之后别人才能看到，对方更新用 pull。视频中的例子：第一次只提交了论文、参考文献还留在本机，push 后师兄看不到；整理好再次提交并 push，师兄 pull 后才拿到。
11. **结尾的 AI 用法**：作者把整套操作写成一段提示词，让 Agent 在当前项目启用 Git、把规则写进 Agent 规则文件；规则落成 Markdown 文件后，换一个能读取该文件的 Agent 就不用重复交代。视频称更详细教程和提示词原文放在作者博客（本次未检索到该博客地址，见第 10 节）。

> 转写校正说明：语音文本中的 “gitup” 按上下文应为 **GitHub**；“国内的马云” 应为 **码云（Gitee）**；“po” 应为 **pull**；“簿刻” 应为 **博客**；结尾自称的同音词以账号名「鳕小堡Cody」为准。以上为整理者推断，非逐字字幕。

## 2. 必须先懂的 4 个概念

| 概念 | 通俗解释 | 你能看到的东西 |
| --- | --- | --- |
| 工作区 | 你平时打开、编辑文件的文件夹 | 论文、文档等真实文件 |
| 暂存区（index） | 这次提交“选了哪些改动”的临时购物车 | `git status` 中绿色的已暂存文件 |
| 版本库（`.git`） | 保存所有快照和历史的隐藏目录 | 文件夹里的 `.git` 文件夹，不要手动删改 |
| 提交（commit） | 一次存档快照，带一句说明 | 提交历史图上的一个节点 |

分支（branch）可以理解为指向某个提交的“书签/游标”；`main` 是默认主分支，建议始终保持可交付状态。

## 3. Windows 上从零开始（可直接照做）

### 3.1 安装 Git（已安装可跳过）

在 PowerShell 中执行（Windows 自带的 winget 包管理器，不需要 WSL）：

```powershell
winget install --id Git.Git -e --source winget
```

安装完成后**关闭并重新打开** PowerShell，验证：

```powershell
git --version
```

能看到类似 `git version 2.xx.x.windows.x` 即成功。也可以从官网下载安装包：<https://git-scm.com/install/windows.html>。安装向导中的选项默认即可，其中 “Git from the command line and also from 3rd-party software”（把 git 加入 PATH）保持勾选。

> 安装后开始菜单里会出现 **Git Bash**（类 Linux 终端）。下面的 `git` 命令在 PowerShell 和 Git Bash 里写法相同。

### 3.2 第一次使用：配置身份（只需一次）

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

- 不配置的话，第一次 commit 会报错 `Please tell me who you are`。
- `--global` 表示对这台电脑上所有仓库生效；只想给某个项目单独设置时，去掉 `--global` 并在该项目目录内执行。
- 查看当前配置：`git config --global --list`。

### 3.3 把一个已有文件夹变成 Git 仓库

```powershell
cd D:\你的\项目文件夹
git init -b main
```

- `git init` 会创建隐藏的 `.git` 目录；`-b main` 指定初始分支名为 main（旧版 Git 默认可能是 master，可在首次提交后用 `git branch -M main` 改名）。
- 之后这个文件夹就是**工作区**，所有提交历史存在 `.git` 里。

### 3.4 日常存档五步

```powershell
git status                         # 1. 看状态：哪些文件改了、哪些已暂存
git add 论文.tex                   # 2. 只暂存指定文件（也可 git add . 暂存全部，需先确认）
git status                         # 3. 再确认暂存区内容是否正确
git commit -m "写完第一章"         # 4. 提交快照，备注写清这次改了什么
git log --oneline --graph          # 5. 看提交历史图（节点+分支线）
```

查看改动细节：

```powershell
git diff                 # 还没暂存的改动（工作区 vs 暂存区）
git diff --staged        # 已经暂存、准备提交的改动
```

提交信息建议用“动作 + 内容”，例如 `写完第一章`、`补充参考文献 3 篇`、`修改摘要措辞`；一次提交只做一件事，方便以后找回。

### 3.5 撤销与找回（谨慎使用）

```powershell
git restore 论文.tex               # 丢弃该文件“尚未暂存”的修改，恢复到最近一次提交
git restore --staged 论文.tex     # 把已暂存的文件撤回到未暂存状态（不删文件内容）
```

- `git restore 文件名` 会**永久丢弃未提交的修改**，执行前确认；已经 commit 的内容不会被它删掉。
- 误删了已提交的文件：先 `git status`，再用 `git restore 文件名` 恢复；若文件从未提交，Git 无法找回，所以建议小步勤提交。
- 更老的写法 `git checkout -- 文件名` 仍可用，但新命令 `git restore` 语义更清楚。

## 4. 分支：放心试新写法

```powershell
git branch                          # 列出所有分支，当前分支前有 *
git switch -c 开头修改              # 新建并切换到“开头修改”分支（Git 2.23+）
git switch main                     # 切回 main
git merge 开头修改                  # 在 main 上把该分支合并进来
```

- 旧版本 Git 可用 `git checkout -b 开头修改` 代替 `git switch -c 开头修改`。
- 典型节奏：main 保持可用 → 开分支做实验/改稿 → 确认满意后合并回 main；不满意直接丢弃分支即可，不影响 main。
- 分支名用中文可以，但建议简短、见名知意（如 `开头修改`、`参考文献补充`）。

### 合并冲突怎么处理

`git merge` 后如果出现 `CONFLICT (content)`，按下面流程：

1. 打开冲突文件，找到三类标记：

   ```text
   <<<<<<< HEAD
   当前分支（如 main）的内容
   =======
   被合并分支的内容
   >>>>>>> 开头修改
   ```

2. 决定保留哪种写法（可让 AI 辅助分析两边差异并给建议，但最终由你确认），删掉 `<<<<<<<`、`=======`、`>>>>>>>` 三行标记和不要的内容。
3. 重新暂存并提交，告诉 Git 冲突已解决：

   ```powershell
   git add 论文.tex
   git commit -m "解决开头合并冲突：采用适老化表述"
   ```

4. 如果想放弃这次合并、回到合并前状态：`git merge --abort`。

## 5. 多个 Agent 并行：Worktree 独立文件夹

同一个文件夹同一时刻只能检出一条分支。两个 Agent 同时改稿时，给每个任务开一个独立工作目录：

```powershell
# 在仓库根目录执行：新建“小结分支”，并在同级的 ../论文-小结 文件夹中检出
git worktree add -b 小结分支 ../论文-小结

# 查看所有工作目录
git worktree list

# 任务完成、合并后，删除该工作目录
git worktree remove ../论文-小结
```

- 两个文件夹共用同一个 `.git` 仓库，不是两份独立历史。
- 同一条分支不能被两个 worktree 同时打开；Git 会直接拦截，这是保护机制，不是报错。
- 每个 Agent 在自己的文件夹里 `add → commit`，完成后回到主文件夹合并。
- 注意：worktree 只解决“多个文件夹同时工作”，**不解决同一文件同一行的合并冲突**；冲突仍按第 4 节处理。

## 6. 远端备份与协作：push / pull / clone

### 6.1 在 GitHub 建私有仓库并推送

1. 登录 GitHub → 右上 `+` → New repository → 名称如 `thesis` → 选择 **Private**（私有）→ 本地已有内容时可不勾选 README，避免首次提交冲突 → 创建。
2. 在本地项目目录执行（地址换成你自己的仓库地址）：

   ```powershell
   git remote add origin https://github.com/你的用户名/thesis.git
   git branch -M main
   git push -u origin main
   ```

- 首次 `push -u origin main` 会建立 main 与远端的跟踪关系；以后在 main 上直接 `git push` 即可。
- 推送后，论文和全部提交历史都在云端；这才是异地备份，只在本地 commit 不算备份。
- 国内网络可改用 Gitee（码云，<https://gitee.com>）建私有仓库，或团队自建 GitLab；命令完全一样，只是 remote 地址不同。

### 6.2 协作流程（对应视频里“师兄改参考文献”的例子）

```powershell
git clone https://github.com/你的用户名/thesis.git   # 协作者第一次拿到完整仓库
git pull                                             # 每次开工前先拉取别人的最新提交
git push                                             # 自己提交后推送到远端
```

- 你只 `git commit` 而没 `push`，协作者看不到；对方 `pull` 后才会拿到新文件。
- 协作者需要权限：GitHub 仓库 Settings → Collaborators → Add people；Gitee/GitLab 在成员管理中邀请。
- 推送被拒（`non-fast-forward` / `rejected`）通常是远端有别人的新提交：先 `git pull`，解决可能的冲突后再 `git push`。**不要对多人共享的分支盲目执行 `git push --force`**，这会覆盖别人的提交。

## 7. 让 AI 帮你管版本：可复制提示词与规则文件

> 说明：视频结尾提到作者把操作写成提示词、并把规则写进 Agent 文件，但本次提取的文本中**没有提示词正文**；公开检索也未定位到作者博客原文（见第 10 节）。以下是按视频流程补全的通用模板，可直接复制使用，并非作者原文。

### 7.1 一次性提示词（发给能操作电脑的 AI 助手）

```text
你是我的 Git 助手。我不会写代码，请用中文、按步骤操作；每次执行命令前，先告诉我要运行的命令和影响，操作后用 git status 和 git log --oneline --graph 验证结果。

项目目录：<填写文件夹完整路径，例如 D:\论文>
当前任务：<例如：把第一章的修改单独提交一版；或：让两个 Agent 分别改开头和小结>

规则：
1. 先运行 git status 和 git branch --show-current，汇报当前分支和改动，再动手。
2. 只暂存我明确指定的文件；未经我确认，不要用 git add . 加入全部文件。
3. 提交信息用中文，格式为“动作+内容”，例如“写完第一章”。
4. 我需要并行多个任务时，为每个任务新建分支，并用 git worktree 开独立文件夹；同一分支不要在两个文件夹同时检出。
5. 出现合并冲突时，先列出冲突文件、两边内容和你的建议方案，等我确认后再修改、add、commit。
6. 遇到删除文件、git reset --hard、git push --force、清理提交历史等不可逆操作，必须先停下说明风险并等我明确同意。
7. 发现 .env、密钥、证书、大文件或 node_modules 等依赖目录被暂存时，先提醒我，不要直接提交。
8. 完成后告诉我：改了哪些文件、提交 SHA（如有）、当前分支状态，以及下一步建议。
```

### 7.2 把规则固化进 AGENTS.md（换 Agent 不用重复交代）

在项目根目录新建 `AGENTS.md`（开放约定，被 Codex 等多数 AI 编程工具读取；Claude Code 对应 `CLAUDE.md`，部分工具读取 `.cursorrules`、`GEMINI.md`）。把上面的规则写进去，例如：

```markdown
# 项目协作规则（AI 助手必读）

- 我不会写代码：用中文说明每一步，先汇报再执行，操作后用 git status / git log 验证。
- 提交规范：只暂存指定文件；提交信息用中文“动作+内容”。
- 分支与并行：每个任务一条分支；多 Agent 并行时使用 git worktree 独立目录。
- 冲突处理：先展示两边内容和建议，经我确认后再解决并提交。
- 禁止未经确认的操作：git push --force、git reset --hard、删除提交历史、推送密钥或隐私文件。
- 本项目为论文/文档目录：优先使用 Markdown、LaTeX 等纯文本格式；大文件和二进制文件不进 Git。
```

文件随仓库一起提交后，任何能读取它的 Agent 进入该项目都会自动遵守；这正对应视频所说“把规则写进 agents，换个能读取这份文件的 agent 就不用再交代一遍”。

## 8. 常见报错与处理

| 现象（关键英文） | 通常原因 | 处理办法 |
| --- | --- | --- |
| `git : 无法将项识别为 cmdlet` / `git is not recognized` | 未安装，或安装后终端/编辑器未重启、PATH 未生效 | 确认安装完成，关闭所有 PowerShell/编辑器窗口重开；必要时重新安装并保持 “Add to PATH” 勾选 |
| `Please tell me who you are` / `user.name` 未配置 | 首次使用未设置身份 | 执行第 3.2 节的 `git config --global` 两条命令 |
| `nothing to commit, working tree clean` | 没有改动，或改动还没 `git add` | 先 `git status`；有改动则先暂存再提交 |
| `fatal: not a git repository` | 当前文件夹不是 Git 仓库，或进错目录 | `cd` 到项目根目录（含 `.git` 的那一层）；新文件夹先 `git init` |
| `Your local changes would be overwritten` | 本地未提交改动会被拉取/切换覆盖 | 先 `git commit` 或 `git stash` 保存，再 `git pull`/切换分支 |
| `! [rejected] ... non-fast-forward` | 远端有别人的新提交，本地落后 | `git pull` 合并后再 `git push`；不要直接 `--force` |
| `CONFLICT (content): Merge conflict` | 同一行两边改法不同 | 按第 4 节删除冲突标记、选择内容、`add` + `commit` |
| 中文文件名显示为 `\346\226\207...` 八进制转义 | Windows 默认关闭了中文路径显示 | `git config --global core.quotepath false` |
| `LF will be replaced by CRLF` 换行符警告 | Windows 与其他系统换行符不同 | 通常可忽略；Git for Windows 安装时一般已配置 `core.autocrlf=true` |
| 误删文件想找回 | 文件曾被提交 | `git restore 文件名`；已提交的历史版本可用 `git log` 找到对应提交 |
| 密钥/密码被提交进仓库 | 把 `.env`、`.key` 等提交了 | 立即从远端删除并**轮换密钥**；仅删文件不够，历史提交里仍存在，需清理历史（如 `git filter-repo`）并强推，此操作前先备份并确认 |
| 仓库越来越大、Word/PSD 改动看不出差异 | 二进制大文件不适合 Git 逐行对比 | 文档优先 Markdown/LaTeX；大文件、设计稿、视频用网盘或 Git LFS 等单独管理，不要频繁提交二进制 |

## 9. 视频未讲透、建议补充的点

- **小步提交**：一个任务/一章做完就提交，提交信息写清“为什么改”，回滚和对比都更容易。
- **main 保持可交付**：实验性改动放分支，确认后再合并；不要在 main 上直接堆未完成内容。
- **commit 与 push 是两回事**：本地提交只存在本机；异地备份和协作都要 `push`；协作者更新要 `pull`。
- **Git 不是网盘**：它擅长文本差异和版本历史，不擅长存大视频、设计源文件；重要文件仍建议另外备份（如私有远端 + 网盘/移动硬盘）。
- **公开仓库隐私**：不要把密码、密钥、证件、私人记录提交到 GitHub 等公开远端；本知识库本身也是公开仓库，遵循 README 的隐私原则。
- **分支命名与协作权限**：多人协作时分支名见名知意；给协作者最小必要权限，离开项目及时收回。

## 10. 待确认与未验证项

1. **作者博客与视频末尾提示词原文**：视频称详细教程和提示词放在博客，但本次公开检索未定位到博客地址，未编造内容；如从视频简介或评论区拿到链接，可补充到本文件第 7 节。
2. **本机实际状态**：尚未在这台 Windows 上验证是否已安装 Git、是否配置身份、是否已有远端仓库。需要时可让 AI 执行 `git --version`、`git config --global --list`、`git remote -v` 检查；任何初始化、提交、推送前会再确认。
3. **演示工具版本**：视频出现的 Codex、豆包工作、Claude 等工具界面与能力会更新；具体操作以各工具当前文档和 Git 官方文档为准。
4. **是否单独沉淀提示词模板**：目前 AI 提示词内联在本笔记第 7 节；如希望供所有项目复用，可另存为 `templates/git-agent-prompt.md`（需你确认后再建）。
5. **README 目录差异**：README 的目录树提到 `archive/` 历史备份目录，但本次列出仓库根目录未见该文件夹（可能为空目录或已移除）；未擅自修改，待你确认是否补建或更新说明。

## 参考链接

- 原视频（抖音短链）：<https://v.douyin.com/L5PkgMx5Gh0/>
- 作品页（解析后）：<https://www.iesdouyin.com/share/video/7725647502527040806/>
- Git 官方 Windows 安装说明：<https://git-scm.com/install/windows.html>
- Git 官方文档：git-worktree（多工作目录）：<https://git-scm.com/docs/git-worktree>
- AGENTS.md 开放约定：<https://agents.md/>
- GitHub Docs：关于合并冲突：<https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/about-merge-conflicts>
- Gitee（码云）：<https://gitee.com>
