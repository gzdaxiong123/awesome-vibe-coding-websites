> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 物理手势任务工作区

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款由物理驱动、面向个人任务与专注工作区的应用，名为 [BRAND]，服务于 [WORKSPACE_OWNER]（当前冲刺为 '[FOCUS_SPRINT]'，每日目标为 '[DAILY_GOAL]'）。功能包括：弹簧动画的指针拖拽排序任务、横向滑动 / 弹弓拉拽完成手势，并配有清脆的程序化 Web Audio 音效（点击时选择启用，顶栏始终显示静音开关）、带触感刻度的优先级拨盘滑块（P1/P2/P3）、Today / Upcoming / Someday / Archive 视图、可用的 ⌘K 快速捕获命令面板、可交互的 25 分钟 Focus Session 计时器与实时 SVG Daily Momentum Ring，以及日光/暗色主题切换——预置 8 个逼真的虚构任务，并持久化在 localStorage 中。

- 受众：打造触感生产力工具和手势丰富网页应用的产品设计师、工程师、创始人和创意技术专家。
- 目标：展示清脆的弹簧物理、物理手势和克制的 Web Audio 反馈如何将日常任务工作区变成令人难忘的产品。
- 基调：沉静的工作室工艺、触感精准、愉悦但无干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 创建一个零依赖的 Web Audio 微音效模块（src/soundEngine.ts），在优先级拨盘 / 重新排序拖放时合成柔和的木质棘轮咔嗒声，在弹弓拉伸时合成微妙的弹性张力咔嗒声，在任务完成时合成干净温暖的双音和声提示音——首次点击时惰性初始化，静音时严格静音。
  - 在 src/content.ts 中存储 8 个真实的预置任务，分布在 Today、Upcoming 和 Someday 以及冲刺元数据中，并将所有添加、重新排序、完成、主题和声音静音状态持久化到 localStorage。

## 变量
- [BRAND] — 工作区应用名称（默认：“Tactil”）。虚构的触感任务工作区名称
- [WORKSPACE_OWNER] — 工作区用户名（默认：“Theo Alverez”）。虚构的设计师/工程师所有者
- [FOCUS_SPRINT] — 当前冲刺标签（默认：“Design System Q3”）。简短的活跃项目标签
- [DAILY_GOAL] — 每日完成目标（默认：“5 tasks”）。动量环每日目标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/physics-gesture-task-workspace（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/physics-gesture-task-workspace?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
