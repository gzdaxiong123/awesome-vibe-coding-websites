> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 学生研究生院学术简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [FULL_NAME] 打造的双模式学术简历与精简 1 页行业实习简历，[FULL_NAME] 是一位虚构的 [DEGREE_TRACK] 申请者，专注于 [RESEARCH_FOCUS]。将所有学术字段——教育背景、GPA 与荣誉、附有 BibTeX 字符串的同行评审论文、研究实验室职位、系统/ML 项目、助教经历、奖学金以及技术技能——集中到单个 `src/content.ts` 文件中，便于 2 分钟内完成编辑。页眉中直接设有醒目的实时分段切换器：**Full Academic CV**（展示全部论文，附 Venue 徽章、Abstract 折叠面板和一键 Copy-BibTeX 按钮，以及 Lab Research Experience、Teaching & Mentorship、Fellowships & Grants、Selected Graduate Coursework 和 Academic References）对比 **1-Page Industry Resume**（自动提炼为一份清晰、招聘者可直接使用的 1 页工程布局，优先呈现 Production Engineering Internships、Top 3 Impact Projects、Condensed Selected Papers 和 Core Systems Stack）。一个醒目的 'Print / Save PDF' 按钮会激活干净的 `@media print` A4/Letter 样式表，以精确分页和零 UI 装饰打印当前激活的模式。

- 受众：MS/PhD Computer Science 申请者、本科生研究者、AI/ML 研究实习生和大学教职候选人。
- 目标：维护单一事实来源，既能打动 PhD 招生委员会，也能打动硅谷工程招聘者，而无需维护两份独立的 LaTeX/Word 文件。
- 语气：学术、利落、深度技术化——经典学术专著与现代软件工艺的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/newsreader（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务器代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/newsreader（400、500、600）、@fontsource/inter（400、500、600、700）以及 @fontsource/jetbrains-mono（400、500）。
  - 将所有候选人资料数据、4 篇带 BibTeX 的虚构同行评审论文、3 个研究实验室、4 个可筛选的工程项目、教学经历、奖学金、课程作业和技术栈保留在 src/content.ts 中。
  - 包含一份简洁的 @media print 样式表，将当前模式（完整学术简历或 1 页行业简历）整洁地打印在 A4/US Letter 上，并隐藏浏览器界面元素。

## 变量
- [FULL_NAME] — 申请人全名（默认："Maya Subramanian"）。虚构的计算机科学研究生申请人姓名
- [DEGREE_TRACK] — 项目与大学（默认："B.S. / M.S. Computer Science · Alder State University"）。虚构的大学学位路径
- [RESEARCH_FOCUS] — 研究兴趣（默认："Efficient LLM Inference, Compilers & Distributed Systems"）。主要研究生研究兴趣
- [GPA_SUMMARY] — GPA 与荣誉（默认："3.96 / 4.00 · Summa Cum Laude · Dean's Fellow"）。GPA 与学术荣誉字符串
- [EMAIL] — 学术邮箱（默认："maya.subramanian@aldercs.example"）。虚构的大学邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/student-grad-school-academic-cv（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 档案白（Archival White）`#FCFBF8` — 主暖色学术页面画布
- 牛津墨（Oxford Ink）`#161B22` — 主展示字体与高对比度印刷文本
- 学术钴蓝（Scholarly Cobalt）`#1D4E89` — 主 Print/PDF 按钮、激活模式切换与论文链接
- 学术酒红（Academic Burgundy）`#7D2E3B` — 第一作者 / Best Paper / Fellowship 高亮徽章
- 羊皮纸色调（Parchment Tint）`#F2F0E9` — BibTeX 代码抽屉、课程胶囊标签与项目指标芯片
- 细线（Fine Rule）`#E2DFD7` — 清晰的 1px 专著分隔线

### 字体排印
- 学术衬线体候选人姓名、论文标题与章节标题：Newsreader（OFL），字重 400/500/600
- 结构化项目符号、项目描述与清晰 UI 控件：Inter（OFL），字重 400/500/600/700
- GPA、BibTeX 条目、课程代码（CS-642）与基准延迟：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：桌面端为清晰的 980px 居中学术文档纸张，具有明确的视觉层级，390px 移动端无水平溢出。
- 圆角：干净的 6px 编辑风格卡片与清晰的胶囊模式切换器。
- 动效：在 Full Academic CV 与 Concise 1-Page Industry Resume 之间即时平滑切换布局，并提供触感式 Copy-BibTeX 确认；遵循 prefers-reduced-motion。
- 图像：纯字体排印的学术优雅感，搭配清晰的等宽 BibTeX 抽屉与微妙的行内 SVG 学术引用/项目架构指示符 — 零库存照片。

## 页面与区块
### [FULL_NAME] — 学术简历与履历（`index.html`）
1. **双模式粘性页眉与打印 PDF 栏（打印时隐藏）** — 左侧：[FULL_NAME] 衬线徽标 + 当前模式胶囊标签。中间：高可见度分段切换器，在 **Full Academic CV** 与 **1-Page Industry Resume** 之间实时切换（立即变换可见区块与密度）。右侧：'Print / Save PDF' 学术钴蓝按钮，调用 window.print()，工具提示注明 'Prints active mode cleanly to A4/Letter'。
   布局：粘性 62px 栏，对齐 980px 容器；在移动端干净堆叠，并在 @media print 中完全隐藏。
   动效：清晰的分段胶囊滑动。
2. **学术刊头、教育背景与 GPA 荣誉横幅** — 精致专著式页眉：[FULL_NAME] 使用 Newsreader 字体，[DEGREE_TRACK]、[RESEARCH_FOCUS]、[GPA_SUMMARY]、点击复制 [EMAIL]，以及简洁的个人资料链接标签（Scholar、GitHub、ORCID — 安全的锚点/复制操作）。其后是结构化教育背景区块，列出 B.S./M.S. 学位、论文标题、导师姓名和荣誉徽章。
   布局：980px 清晰细线边框页眉。
   动效：复制邮箱确认反馈。
3. **同行评审论文，带复制 BibTeX 与摘要抽屉** — 展示 4 篇原创虚构系统/ML 论文（学术 CV 模式下显示完整列表；行业简历模式下显示前 2 篇精选亮点），带筛选胶囊（All、First Author、Systems、ML Efficiency）。每篇论文在共同作者中以粗体突出 [FULL_NAME]，会议徽章（例如 'SysML Symposium · Oral'、'MLComp Workshop · Spotlight'），可展开的 'Abstract' 与 'View BibTeX' 抽屉，以及一键 'Copy BibTeX' 按钮，带实时 'Copied!' 状态。
   布局：980px 编号论文索引（`[P1]`–`[P4]`），配简洁等宽会议标签。
   动效：平滑的 BibTeX 抽屉展开。
4. **研究实验室经历与可筛选工程项目** — 结构化研究实验室与系统实习时间线（Systems Optimization Lab、Cloud Runtime Research Intern、Distributed Compilers Group），带量化加速数据与开源产物。其后是 4 张交互式工程项目卡片（可按 Rust/C++、PyTorch/CUDA、Compilers 筛选），带可展开的技术架构摘要、基准加速胶囊和简洁模态预览。
   布局：上方 1 列时间线，下方 2 列项目卡片网格（在 1-Page Industry Resume 与打印模式下折叠为干净的单列项目符号）。
   动效：清晰的分类筛选过渡。
5. **教学、奖学金、精选课程与技术栈** — 完整学术 CV 模式展示研究生助教经历（3 门课程及学生评价评分）、奖学金与研究资助（3 项奖项）、精选研究生课程网格（含课程代码与成绩），以及技术栈（Languages、ML/Systems Frameworks、Profiling Tools）。1-Page Industry Resume 模式干净地精简为技术栈 + 顶级荣誉，使整个导出的 PDF 舒适地容纳在一页清晰页面内。极简页脚含 [FULL_NAME] 与 [EMAIL]。
   布局：干净的 2 列收尾区块，在打印时无缝线性化。
   动效：无。

## 资源
- 图标：lucide-react（ISC）用于 graduation-cap、book-open、copy、check、printer、code-2、award 和 file-text 图标。
- 字体：通过 @fontsource/newsreader、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做
- 不要复制真实的大学名称、真实的学术论文、真实的教授或真实的学生。
- 不要破坏分页，也不要在 @media print 中让交互按钮保持可见。
- 不要在简历或 PDF 的任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接都必须是 '#section' 或 './index.html'。
- 不要加载外部 CDN 字体或外部图片 URL；dist/ 中不要有 source maps。
- 不要在页脚或徽章上显示版权年份或具体日历年（使用学期标签，如 'Fall Term · Graduate'，或论文索引 `[P1]`–`[P4]`）。

---
— Prompt by VibeFather · https://vibefather.ai/t/student-grad-school-academic-cv · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
