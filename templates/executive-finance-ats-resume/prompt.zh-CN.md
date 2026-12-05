> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 高管财务 ATS 简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [FULL_NAME] 打造的双模式在线高管简历与董事会简报，[FULL_NAME] 是一位虚构的 [ROLE_TITLE]，常驻 [LOCATION]。严格遵循双模式简历标准构建：将所有个人字段、职业里程碑、董事会席位、交易条目和认证集中在一个干净的 `src/content.ts` 文件中，让高管能在两分钟内替换自己的背景。网页视图呈现机构级瑞士网格的权威感，配有粘性页眉，其中包含醒目的 'Print / Save ATS PDF' 按钮、实时 'Web View / ATS Print Preview' 切换、量化的职业影响力记分板（$420M+ M&A executed、+640 bps EBITDA expansion、$185M debt/equity raised、3 global ERP migrations）、可筛选且可折叠的交易与转型台账（M&A、Capital Markets、FP&A Transformation）、董事会与顾问角色、高管能力矩阵，以及一个简洁的招聘人员联系与推荐请求弹窗。点击 Print / Save ATS PDF 会调用严格的单栏 `@media print` A4/US Letter 样式表（白底高对比黑色墨水、零分页断裂、零导航界面元素、机器可解析的章节顺序）。

- 受众：财务副总裁、CFO 候选人、企业发展负责人、私募股权运营合伙人以及高管寻访候选人。
- 目标：在线打动董事会董事和高管招聘人员，同时保证导出为 PDF 时 100% 干净的 ATS 解析。
- 语调：沉稳、以数字说话、权威——机构级瑞士金融精度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有候选人数据、KPI 指标、经历角色、6 条交易记录、董事会角色、教育背景以及 CPA/CFA 资质集中放在 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，隐藏所有交互式界面元素，并将简历格式化为清晰的 1-2 页单栏 ATS A4/US Letter 文档。

## 变量
- [FULL_NAME] — 高管全名（默认：“Catherine Halstead”）。虚构的财务高管全名
- [ROLE_TITLE] — 高管头衔（默认：“VP of Finance & Corporate Strategy”）。主要领导班子角色头衔
- [LOCATION] — 城市与流动性（默认：“New York, NY · Open to Global Board Roles”）。所在地与可到岗说明
- [EMAIL] — 联系邮箱（默认：“c.halstead@execbrief.example”）。虚构的高管邮箱
- [CREDENTIALS] — 资质头衔（默认：“CFA · CPA · MBA”）。专业财务资质
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/executive-finance-ats-resume（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色
- Cotton Archival Paper（棉质档案纸色）`#FAF9F6` — 网页主背景
- Obsidian Slate Ink（曜石石板墨色）`#12161D` — 主标题、数字与清晰的 ATS 打印墨色
- Sovereign Navy（主权海军蓝）`#18345E` — 主打印/PDF 按钮、激活的分类筛选与机构强调色
- Muted Bronze Rule（哑光青铜分隔线）`#8C6D46` — 章节索引标签与细线分隔符
- Stone Surface（石质表面色）`#F0EEE8` — 高管指标条与可折叠交易台账行
- Cool Hairline（冷调细线色）`#DCD9D0` — 严格的 1px 瑞士网格线

### 字体排印
- 候选人刊头与关键财务标题数字：Instrument Serif（OFL），字重 400
- 职业履历、项目符号、交易叙述与 ATS 打印正文：Inter（OFL），字重 400/500/600/700
- 财务指标（$M、bps、CAGR）、任期与交易标签：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：网页端采用清晰的 1080px 瑞士网格编辑栏（切换时变为干净的单栏 820px ATS 打印预览，在 @media print 下严格采用 A4/Letter 单栏）。
- 圆角：锐利的 4px-6px 建筑感边角，配 1px 细线边框；零气泡式徽章。
- 动效：平滑的可折叠交易详情手风琴与即时的 Web / ATS 预览模式切换；遵循 prefers-reduced-motion。
- 图像：零照片或头像（符合美国/国际高管 ATS 标准）——视觉权威来自清晰的瑞士字体排印、结构性细线分隔，以及 Web Impact 区块中一个微妙的几何内联 SVG EBITDA 利润率桥接迷你图表（在严格 ATS 打印中隐藏）。

## 页面与区块
### [FULL_NAME] — [ROLE_TITLE] (`index.html`)
1. **粘性高管操作栏（打印时隐藏）** — 左侧：字母组合徽章 + [FULL_NAME] 与 [CREDENTIALS]。中间：快速跳转链接（#impact 影响力、#experience 经验、#deals 交易、#board 董事会与资质）。右侧：分段式“Web Brief / ATS Preview”切换开关、打开招聘方咨询弹窗的“Contact”按钮，以及调用 window.print() 的醒目 Sovereign Navy（主权海军蓝）“Print / Save PDF”按钮。
   布局：粘性 60px 操作栏，对齐 1080px 网格，移动端布局简洁；通过 print:hidden 完全隐藏。
   动效：清晰的切换高亮。
2. **瑞士风报头与量化高管影响力记分板** — 顶部报头：超大号 Instrument Serif 字体的 [FULL_NAME]、[ROLE_TITLE]、[CREDENTIALS]、[LOCATION]，以及点击即可复制的 [EMAIL] 胶囊标签。下方：3 句话的高管简介摘要，随后是 4 列细线分隔的影响力记分板（“$420M+ M&A Executed”、“+640 bps EBITDA Expansion”、“$185M Capital Raised”、“42-Person Global Finance Org”）以及紧凑的内联 SVG 利润率扩张趋势条。
   布局：1080px 简洁 12 列瑞士风页头，零杂乱；打印时整齐折叠为经典 ATS 报头。
   动效：复制邮箱确认胶囊。
3. **高管职业经历账本** — 三段逐步晋升的高级财务领导任期，任职于原创虚构公司（Meridian Industrial Automation、Northbridge Health Systems、Kellerman Advisory Partners），展示职位、组织、范围标签（如“$310M ARR · 4 Continents”）以及每个职位 4–5 条精炼的量化损益 / 运营成就。包含供忙碌招聘方使用的“Expand All / Concise Summary”控件。
   布局：12 列瑞士风时间线（3 列左侧范围栏 + 9 列量化影响力要点；在 ATS 预览与 @media print 中干净地线性化为单列）。
   动效：平滑的详情展开 / 折叠。
4. **交互式可折叠交易与转型账本** — 可筛选的 6 项重大战略交易与财务转型组合（筛选胶囊：All、M&A & Integration、Capital & Treasury、IPO & ERP Readiness）。点击任意行可展开交易价值、结构、所任角色以及完成后实现的协同效应。在 @media print 中，干净地渲染为简洁的“Selected Transactions”要点摘要。
   布局：1080px 结构化细线表格，带可展开详情行。
   动效：清晰的手风琴滑动。
5. **董事会与顾问席位、教育、资质及招聘方联系弹窗** — 双列收尾账本：左侧列出 2 项审计委员会 / 顾问委员会任命以及高管胜任力（Capital Allocation、M&A Diligence、Debt Covenants、SOX/IFRS、NetSuite/SAP）；右侧列出 MBA 与 B.S. Economics 教育背景以及 [CREDENTIALS] 有效执业状态。点击“Contact”打开精致的招聘方与董事会咨询弹窗（Name、Firm、Mandate Type、Message — 干净地保存在 localStorage 中并附回执）。极简页脚包含 [FULL_NAME] 与 [EMAIL]（无日历年份或水印）。
   布局：Web 端 12 列分栏；打印时单列 ATS 流。
   动效：干净的弹窗淡入。

## 资源
- 图标：lucide-react（ISC）用于 printer、mail、copy、check、chevron-down、briefcase、file-text 和 building 图标。
- 字体：通过 @fontsource/instrument-serif、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做
- 不要引用真实的公众高管、真实的华尔街银行或真实的上市公司。
- 不要包含头像照片，也不要在 @media print 中使用浪费打印机墨粉的大面积彩色全出血深色块。
- 不要让 @media print 将各区块跨页裁切，或显示按钮/导航栏——请干净地使用 break-inside: avoid。
- 不要在页面或 PDF 的任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接都必须是 '#section' 或 './index.html'。
- 不要加载外部 CDN 字体或后端 API；dist/ 中不要有 source map。
- 不要在页脚显示版权年份（如果不想使用固定日历年，请使用像 '4 yrs' 或 'Current' 这样的任期时长，或使用克制的无日期页眉）。

---
— Prompt by VibeFather · https://vibefather.ai/t/executive-finance-ats-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
