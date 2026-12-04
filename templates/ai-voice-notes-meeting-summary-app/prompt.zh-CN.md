> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# AI 语音笔记会议摘要应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个真正的全出血响应式移动优先 AI 语音笔记与会议摘要 PWA，名为 [BRAND]，面向 [USER_NAME]（[WORKSPACE_LABEL]），预载以“[FEATURED_NOTE]”为首的逼真转录笔记。移动端使用简洁的 4 标签底部栏（Notes、Record、Actions、Search）；桌面端使用自适应分栏工作室（左侧边栏 + 笔记列表 + 当前笔记/录音台）。包含触感式模拟实时语音录音器，带动态 HTML5 canvas 波形、暂停/继续、时间戳书签以及即时 AI 合成到笔记库；带自定义 SVG 肖像头像的说话人分离转录、AI 执行摘要、持久化在 localStorage 中的可勾选行动项、交互式播放进度条、标签筛选、关键词搜索和可用的 Markdown（.md）导出。

- 受众：产品经理、创始人、记者、研究人员以及正在制作 AI 语音备忘录或会议助手移动应用原型的独立开发者。
- 目标：交付一个触感强、原生感强的移动优先 PWA 起步模板，可立即离线使用，具备模拟实时语音采集和丰富的会议合成。
- 基调：平静的深夜工作室音频工艺、清晰利落的排版、触感式的珊瑚/薄荷反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/content.ts 中存储 5 条逼真的种子语音笔记（包括 '[FEATURED_NOTE]'）、说话人分离的语音片段、AI 摘要、关键决策和 9 个可操作任务；将新录音、已勾选的操作、书签和编辑持久化到 localStorage。
  - 使用 requestAnimationFrame 在 HTML5 <canvas> 上模拟实时声学波形（在 prefers-reduced-motion 下提供干净的静态均衡器回退），以便无缝演示录音，而无需请求麦克风权限。

## 变量
- [BRAND] — 应用名称（默认："Cadence"）。虚构的 AI 语音笔记 PWA 名称
- [USER_NAME] — 工作区所有者姓名（默认："Samira Haddad"）。虚构的工作区用户
- [WORKSPACE_LABEL] — 工作区标签（默认："Product Strategy · Core"）。简短的工作区副标题
- [FEATURED_NOTE] — 顶部预选语音笔记（默认："Q3 Pricing Tier & Enterprise Packaging Sync"）。默认打开的会议摘要标题
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/ai-voice-notes-meeting-summary-app（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/ai-voice-notes-meeting-summary-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
