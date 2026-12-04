> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 产品经理案例研究简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [PERSON_NAME]（[ROLE_TITLE]，常驻 [LOCATION]，目前就职于 [CURRENT_COMPANY]，核心影响力指标为 '[PRIMARY_KPI]'）打造的双模式交互式简历与产品案例研究展示页。网页视图将定制编辑风格的 SVG 肖像与不对称的高管影响力 KPI 栏相结合，并配有一条职业时间线，其中包含 3 张可点击的产品案例研究卡片（每张卡片展示一个由代码绘制的微型 UX 线框图预览，点击后打开完整模态框，内含问题、假设、可交互的前后线框图对比滑块以及经核实的指标提升），此外还包括产品理念原则、利益相关者推荐语以及招聘人员联系抽屉。页面包含可用的 'ATS Print Preview' 切换开关，以及清晰的黑白 A4 @media print 输出。

- 受众：招聘经理、VP/CPO 产品负责人以及高管招聘人员，用于评估高级、资深（Staff）和首席（Principal）产品经理。
- 目标：帮助产品经理凭借交互式成果证明立即脱颖而出，同时确保从完全相同的代码库生成干净、易扫读的 A4 ATS 简历 PDF。
- 语调：果断、以成果为导向、沉稳的高管式清晰表达，零空话套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (600, 700, 800)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将所有人物详情、KPI、4 个职业时间线角色、3 个深度产品案例研究（包含结构化的 Problem、Hypothesis、Before/After 线框规格、Trade-offs 和 Metric Lift）、4 条产品原则和 3 条利益相关者推荐语存储在 src/content.ts 中。
  - 实现一个专用的单色 A4 ATS 简历组件，在屏幕上切换 'ATS Print Preview' 时渲染，并通过 @media print 干净地渲染。

## 变量
- [PERSON_NAME] — 候选人全名（默认："Hannah Lin-Patel"）。虚构的 Staff Product Manager 姓名
- [ROLE_TITLE] — 目标 PM 职位（默认："Staff Product Manager · Activation & Monetization"）。职位与领域侧重
- [LOCATION] — 城市与工作偏好（默认："San Francisco, CA · Hybrid or Remote"）。地点字符串
- [PRIMARY_KPI] — 头条职业成果（默认："+$42M Incremental ARR"）。主打可衡量的产品指标
- [CURRENT_COMPANY] — 当前虚构公司（默认："Clearledger"）。虚构的 B2B SaaS 雇主
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/product-manager-case-study-resume（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/product-manager-case-study-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
