# AI 生成 App 界面廉价感 · Skill 备忘

> 来源：抖音「JamesMak1r」视频
> 原链接：https://www.iesdouyin.com/share/video/7717345708022498731/
> 整理时间：2026-12-10（12-10 补全片尾开源地址与用法）

## 一、视频主题

为什么 AI 写出来的 App 界面总有一股廉价感；作者用一个 Skill（技能）让界面瞬间变高级，手机、电脑通用，工具免费开源，开源地址放在视频片尾。

## 二、标签与方向

- 话题标签：VibeCoding、AI 实战、UI 设计、前端开发、苹果液态玻璃
- 适用场景：AI 辅助生成前端 / App 界面时，提升视觉质感，避免模板化、廉价观感。

## 三、开源仓库（已核实）

- **仓库**：https://github.com/GitUser-Ov/app-craft-pro （MIT 协议，V3.0 空间液态光学）
- **姊妹项目**：https://github.com/GitUser-Ov/web-craft-pro （解决 AI 网页的「静态 PPT 感」）
- **在线试玩**（免下载）：https://gituser-ov.github.io/app-craft-pro/
  - 手机端 iPhone 16 Pro：/iphone.html
  - 电脑端 Windows 11 Mica：/windows.html
- **仓库结构**：`SKILL.md`（Agent 执行总纲）、`STANDALONE_PROMPT.md`（网页版一键直用提示词）、`scripts/audit.mjs`（18 项质感体检）、`references/`（CSS 令牌、物理手感、去 AI 味、原生映射）。

## 四、三种极速用法

1. **网页版 DeepSeek / 豆包 / ChatGPT / Kimi（最简单）**：打开 `STANDALONE_PROMPT.md`，整段复制代码块发给 AI，底部写上想做的 App（如「做一个个人喝水与习惯打卡手机 App」），把生成的单文件代码存为 `app.html`，双击浏览器打开即可试。
2. **Agent Skill 接入（Codex / Claude Code / Antigravity / Cursor / Windsurf）**：`git clone https://github.com/GitUser-Ov/app-craft-pro.git`，把 `app-craft-pro/` 放进 `.agents/skills/` 或 `.claude/skills/`，或在对话里 `@app-craft-pro/SKILL.md` 自动生效。
3. **18 项自动体检**：`node scripts/audit.mjs <你的App文件.html 或 .tsx>`，交付前揪出套壳病、删除横线、假磨砂泛白、闭源字体、拖沓动画。

## 五、10 条规则速查（三大板块）

**01 第一眼质感 · 立体液态玻璃**
- 01 玻璃背后先铺 3–4 团低饱和彩色柔光，真玻璃才有光可折。
- 02 正面清透 + 顶左亮棱 + 同色焦散彩影；卡片中心不铺厚白底，底影不用死灰。
- 03 数学同心圆角：`R_inner = max(0, R_outer - Padding)`（如 20 − 8 = 12）。
- 04 守住二八配色：80% 卡片清透无色，全屏仅 1–2 块核心数据卡玻璃内部透彩光。

**02 物理手感 · 让人忍不住想点**
- 05 滑块与切页加水滴表面张力：滑动拉长变扁、撞边回弹两下、滑过刻度弯折放大、液桥拉丝啪断。
- 06 `0.20s` 原位缩放 + 零重影：压在 0.2s 左右（禁 >0.35s）；0–60ms 旧字彻底隐去，100–200ms 浮出新字。
- 07 跨区域大操作给飞行轨迹：点击引起顶栏变化时，发射液态小水滴跨屏撞入再展开浮窗。

**03 还原人味 · 去 AI 味清单**
- 08 完成任务禁用横线划掉，改翡翠星花微光 + 标题柔和退后 + 盖「完成于 09:41」时间戳。
- 09 克制会呼吸的数据组件：砍掉无用千颗粒子，改 `tabular-nums` 等宽滚轮 + 晃动玻璃液面水杯 + 极简 24h 表镜。
- 10 `<1 秒` 仪式感棱镜开屏：启动别让用户对着转圈圈发呆，用不到 1 秒棱镜聚光丝滑进主页。

## 六、待补充

- 实际套用后的界面对比与效果记录（自己跑一次后补）。
- 若用 Claude Code / Codex 接入，记录本机安装路径与生效方式。

## 参考链接

- 原视频：https://www.iesdouyin.com/share/video/7717345708022498731/
- 开源仓库：https://github.com/GitUser-Ov/app-craft-pro
- 在线试玩：https://gituser-ov.github.io/app-craft-pro/
