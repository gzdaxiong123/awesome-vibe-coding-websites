> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 表单调查构建器 Web 应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个明亮现代的交互式表单和问卷构建器 Web 应用，名为 [BRAND]，面向 [WORKSPACE_TEAM]，预加载 3 个可切换表单，以 '[DEFAULT_FORM]' 为首（外加 Event RSVP 和 Job Application）。包含一个 3 栏 Builder 视图，支持 12 种字段类型（short text、long text、multiple choice、rating scale、NPS 0-10、yes/no、dropdown、email、date、number、website、file chip）、重新排序、条件逻辑规则和主题强调色自定义器；一个实时的一次一题 Conversational Preview 播放器，带键盘快捷键，且会实际记录新提交；以及一个 Responses Dashboard，包含 SVG 汇总图表（NPS 仪表盘和评分分布条形图）、可搜索表格和真实 CSV 文件下载——全部持久化在 localStorage 中。

- 受众：构建问卷、入门测验和信息收集流程的 SaaS 产品经理、UX 研究员、增长营销人员和独立创始人。
- 目标：提供一个完整、有触感、明亮主题的 Typeform 级表单构建器、实时播放器和分析工作室，可离线运行或接入任何后端。
- 语气：明亮现代的工作室工艺、平易近人的清晰感、充满活力的靛蓝/橘色强调色。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/content.ts 中存储 3 个完整的预置表单（每个表单包含 6-8 个多样化字段、可用的条件逻辑规则和 12 条逼真的预置回复）；将表单编辑、新字段、主题切换和新提交的预览回复持久化到 localStorage，并提供可用的 RFC-4180 CSV 下载。

## 变量
- [BRAND] — 表单工作室名称（默认：“Formloom”）。虚构的 SaaS 表单构建器名称
- [DEFAULT_FORM] — 默认加载的表单标题（默认：“Q3 Product Experience & NPS Survey”）。主要预置表单标题
- [WORKSPACE_TEAM] — 工作区标签（默认：“Product Growth · Studio”）。紧凑页眉中的工作区副标题
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/form-survey-builder-web-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/form-survey-builder-web-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
