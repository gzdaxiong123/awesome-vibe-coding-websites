> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 软件 AI 工程师双模式简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的双模式交互式在线简历与符合 ATS 规范的可打印 CV，[BRAND] 是位于 [LOCATION] 的 [ROLE_TITLE]，拥有 [YEARS_EXP] 年经验（联系方式：[EMAIL]）。Web 模式呈现锐利的深色/浅色开发者布局，包含可筛选技能矩阵、交互式 52 周 SVG 贡献热力图、可展开的项目架构卡片、开源亮点、出版物以及实时联系抽屉；点击 'Print / Save PDF' 即可通过 @media print 输出一尘不染的黑白 ATS 就绪 A4/Letter 简历。

- 受众：评估软件与 AI 工程候选人的工程经理、技术招聘人员和创始人。
- 目标：以可验证的技术深度在线上脱颖而出，同时为正式招聘流程提供干净的一键式 ATS 友好 PDF 简历。
- 语气：清晰、量化、工程严谨、易于浏览且谦逊。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）、@fontsource/space-grotesk（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 Tailwind darkMode: 'class'，默认使用清晰的石板色深色模式（#0B111A），并提供一个可用的浅色/深色切换开关，保存在 localStorage 中。
  - 将所有候选人信息（个人简介、链接、技能、经历要点、项目、开源、出版物、教育背景）100% 保存在单个 src/content.ts 模块中，由模板变量驱动。
  - 在 src/index.css 中编写专用的 @media print 样式表，使用 @page { size: A4; margin: 12mm 14mm; }，隐藏所有交互式网页界面元素（导航、主题切换、热力图提示框、展开按钮、联系模态框），强制纯黑墨水（#111111）打印在纯白（#FFFFFF）背景上，呈现清晰紧凑的单栏 ATS 打印布局（或干净地展开所有经历/项目详情），并对各个职位使用 break-inside: avoid，使导出的 PDF 可直接供招聘人员使用。

## 变量
- [BRAND] — 候选人全名（默认："Marcus Chen"）。虚构的候选人全名
- [ROLE_TITLE] — 标题职位（默认："Senior Full-Stack & AI Systems Engineer"）。目标工程职位名称
- [LOCATION] — 城市与工作偏好（默认："Seattle, WA · Open to Remote"）。页眉和打印版简历中的位置行
- [EMAIL] — 联系邮箱（默认："marcus.chen@example.dev"）。虚构的占位邮箱
- [YEARS_EXP] — 经验摘要（默认："9+ years"）。行业从业年限
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/software-ai-engineer-dual-mode-resume（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 石板黑曜（Slate Obsidian）`#0B111A` — 深色模式页面背景
- 表面石板（Surface Slate）`#121B28` — 深色模式卡片和吸顶页头
- 纸白（Paper Light）`#FAFBFC` — 浅色模式画布（打印模式下为纯 #FFFFFF）
- 电光青（Electric Cyan）`#06B6D4` — 主要技术强调色，用于激活的筛选器、热力图高活跃度单元格和架构链接
- 靛蓝信号（Indigo Signal）`#6366F1` — 次要强调色，用于 AI 系统标签和影响力徽章
- 翡翠在线（Emerald Live）`#10B981` — 可用性状态圆点和延迟/正常运行时间指标徽章
- 墨色文本（Ink Text）`#E2E8F0` — 深色模式正文（浅色模式下为 #0F172A，打印模式下为 #111111）

### 字体排印
- 姓名和章节标题：Space Grotesk（OFL），字重 600/700
- 经历要点和描述：Inter（OFL），字重 400/500/600
- 指标、日期、标签和代码标签：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：清爽的 max-w-[1040px] 居中编辑式简历容器，24px 水平内边距，清晰的 40px 章节节奏，可快速浏览的桌面端 2 列 bento/时间线布局，在移动端干净地折叠为 1 列，并适配整洁的 A4 打印。
- 圆角：锐利的工程感：卡片 12px，交互式筛选按钮和 Print PDF CTA 8px，热力图单元格和技能标签 4px。
- 动效：技能矩阵上 180ms 的细微筛选淡入淡出，项目架构分解上平滑的手风琴展开。
- 动效：在所有地方遵循 prefers-reduced-motion。
- 图像：干净的几何字母组合徽标、自定义 SVG 52 周贡献热力图（带悬停日期读数），以及可展开项目卡片内清晰的代码绘制迷你系统架构图。

## 页面与区块
### [BRAND] — [ROLE_TITLE] (`index.html`)
1. **带醒目打印 / 保存 PDF 操作的粘性工具头栏** — 紧凑的粘性顶栏（在 @media print 中隐藏），显示 [BRAND] 等宽字体徽标 + 可用状态圆点（'Available for Staff / Senior AI Roles'）、快速锚点链接（Experience、Architecture、Skills、Open Source、Education）、深色/浅色主题切换、'ATS Print Preview' 切换（让访客直接在浏览器中预览干净的 A4 纸张视图！），以及醒目的青色/石板色主按钮 'Print / Save PDF'，调用 window.print()。
   布局：粘性 top-0 z-40 h-14 backdrop-blur border-b；在移动端将姓名、主题切换和 'PDF' 按钮整齐保持在一行，零溢出。
   动效：干净的悬停状态。
2. **首屏个人资料与影响力摘要栏** — 左栏：清晰的几何字母组合头像 + 加粗候选人姓名 '[BRAND]'、副标题 '[ROLE_TITLE]'、所在地 '[LOCATION]'、2 句工程摘要，突出 [YEARS_EXP] 构建低延迟推理流水线、TypeScript Web 平台和分布式存储的经验，外加可交互复制的邮箱按钮（'[EMAIL] · Copy'）、GitHub/LinkedIn 占位链接和 'Contact Me' 快速抽屉触发器。右栏：一张清晰的 2x2 影响力遥测卡（'99.98%' 推理 SLA、'-64%' P99 RAG 延迟、'14M+' 每日 API 请求、'3.2k' GitHub stars），让招聘人员在 1440x900 的首屏就能看到具体的工程实力证明。
   布局：12 列网格（lg 下为 7/5，移动端堆叠），配以清晰的细线卡片边框。
   动效：复制邮箱的 toast 反馈。
3. **可交互筛选的技术栈矩阵与 52 周贡献热力图** — 双面板技术信号行：左面板是可筛选技能矩阵，带分类胶囊（'All'、'AI & LLM Systems'、'Backend & Data'、'Frontend & UI'、'Infra & Cloud'），展示分类技术及诚实的熟练度条/等级（Production Core / Daily Driver / Familiar）和使用年限。右面板渲染一个可交互的 52 周代码绘制 SVG 贡献热力图（跨 52 周 x 7 天的确定性真实提交模式），悬停或点击任意方块会在干净的等宽字体读数中显示确切日期和提交数，外加年度总贡献（'1,842 commits · 41-day longest streak'）。
   布局：12 列网格（lg 下为 6/6，移动端堆叠），对 SVG 热力图做干净的溢出处理，确保 390px 移动端永不溢出。
   动效：即时的技能筛选过渡和单元格悬停聚焦。
4. **工作经历时间线（量化影响）** — 3 个真实感虚构工程职位的按时间顺序时间线（'Staff AI Systems Engineer — Northbeam Cloud, 2024–Present'、'Senior Full-Stack Engineer — Redline Analytics, 2021–2024'、'Software Engineer — Quarry Data Labs, 2018–2021'）。每个职位显示公司、以等宽字体呈现的任职时长、技术栈标签、3–4 条高度量化的影响要点（加粗具体指标，如 '$420K/yr GPU cost saved'、'38ms P95 token TTFT'、'0-downtime Postgres migration'）以及可选的 'Highlight Architecture' 标签。
   布局：干净的左侧标线时间线堆叠，日期对齐清晰。
   动效：细微的悬停边框强调。
5. **可展开的系统架构项目拆解** — 三个精选工程项目（'Distributed Hybrid Retrieval Engine'、'Real-Time Agent Eval Harness'、'Zero-Copy Browser Telemetry Viewer'）。每张卡片显示摘要指标（延迟、吞吐量、技术栈），点击后平滑展开（项目 1 默认展开！），展示清晰的定制 SVG 架构流程图（Client -> Edge Cache -> Vector/BM25 Router -> Reranker）以及关键架构权衡和经验教训。
   布局：全宽堆叠或单列可展开工程案例卡片。
   动效：平滑的展开/折叠箭头和内容显现。
6. **开源亮点、出版物、教育背景与联系抽屉** — 双栏底部区块：左侧列出 3 个虚构开源库，含 star 数、语言圆点和一行用途描述；右侧列出 2 个技术博客/会议演讲（'Sub-50ms Hybrid Search on Commodity NVMe'、'Deterministic Streaming UI State Machines'）和教育背景（'B.S. Computer Science — Pacific Institute of Technology'）。页脚包含可选的 [CREDIT] 链接。点击 'Contact Me' 打开一个时尚的模态抽屉，含一键复制邮箱和本地消息编辑器（无需后端即可显示即时确认）。
   布局：桌面端 6/6 分栏，移动端干净折叠；在 @media print 下所有区块自动格式化为清晰的 ATS 单色布局。
   动效：模态淡入。

## 资源
- 图标：Lucide React 图标（lucide-react，ISC 许可证），用于 Print PDF、主题切换、复制、展开箭头、终端和链接。
- 字体：通过 @fontsource/space-grotesk、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要使用任何真实人物的姓名、照片或真实雇主的商标；不要提及 VibeFather（可选的 [CREDIT] 链接除外）。
- 不要省略醒目的 Print / Save PDF 按钮或专用的 @media print A4/Letter 单色 ATS 样式表。
- 不要让 52 周贡献热力图在 390x844 移动端造成页面横向溢出（用 overflow-x-auto 或响应式 SVG viewBox 包裹）。
- 不要加载 CDN 字体或生成 source map；在 vite.config.ts 中使用 base: './' 和 sourcemap: false。

---
— Prompt by VibeFather · https://vibefather.ai/t/software-ai-engineer-dual-mode-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
