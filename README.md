# AI 个人偏好知识库

这个仓库用于保存个人背景、习惯、偏好与禁忌，供 AI 在对话中快速了解我。
文件为 Markdown 格式，不需要编程基础即可维护。公开仓库只放不涉及隐私的通用信息。

## 文件目录

```text
ai-personal-knowledge/
├── README.md                  # 本说明
├── profile/
│   ├── basic.md                # 基本信息
│   ├── preferences.md         # 回复风格、证据与风险处理偏好
│   ├── habits.md             # 日常作息、饮食、运动习惯
│   ├── health.md              # 健康通用注意项（不写病史细节）
│   ├── work.md                # 职业、技能、求职与协作偏好
│   └── topics.md               # 长期目标、常关注话题与设备资料摘要
├── templates/
│   ├── context-loader.md      # 给 AI 的加载提示词
│   └── program-prompt-template.md # 自用程序提示词模板
└── topics/
    ├── ai-app-ui-skill.md     # AI App UI 质感 Skill 备忘
    ├── claude-code-setup.md   # Claude Code 配置备忘
    ├── vibe-coding.md         # Vibe Coding 设计决策日志规则
    └── git-ai-quickstart.md   # AI 时代 Git 速通：非程序员版本管理、多 Agent 并行与常见报错
└── archive/                   # 历史版本与旧记录备份
```

## 使用方式

1. AI 对话前，先读取 `profile/` 下各文件作为背景；
2. 回复风格遵守 `preferences.md`；
3. 健康建议遵守 `health.md` 的通用注意项；
4. 做程序或小工具时，使用 `templates/program-prompt-template.md`；
5. 做 Vibe Coding / 网页或 App 功能时，遵守 `topics/vibe-coding.md` 的决策记录要求；
6. 文件里没有记录的信息不要臆测，先询问确认。

## 隐私原则

- 公开仓库不写：真实姓名、联系方式、详细住址、具体感情关系、私人记录、病史细节、用药信息、账号凭证、激活文件或破解副本。
- 健康部分只保留通用忌口和运动注意，不放具体诊断、指标或用药方案。
- 本机态、他机态和第三方资料必须标注来源与归属；敏感信息应另建私有仓库保存，不并入本仓库。

## 更新记录

- 2026-12-06：初始版本，包含基本信息、职业（邮政投递员）、爱好（篮球）、通用健康与偏好背景。
- 2026-12-12：完善求职、设备治理、网盘、AI 工具、证据优先、风险确认和 Windows 原生协作规则；更新 AI 加载提示词与 README 目录。
- 2026-12-31：新增 Vibe Coding 设计决策日志规则，要求记录未明示的品味、默认选择、备选方案与取舍。
- 2027-01-02：新增《AI 时代 Git 速通》整理笔记（基于抖音「鳕小堡Cody」视频提取并以官方资料补充），含 Windows 命令速查、多 Agent Worktree 并行、AI 协作提示词模板与常见报错处理；同步更新目录索引。
