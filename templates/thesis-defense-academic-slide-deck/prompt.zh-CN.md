> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 论文答辩学术幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份由 [CANDIDATE] 在 [INSTITUTION]（[DEPARTMENT]）制作的 12 页交互式研究生论文答辩与研究研讨会幻灯片，展示 '[THESIS_TITLE]'，核心实证结果为 '[KEY_FINDING]'。涵盖带热网格可视化图表的学术封面、研究空白与假设、文献对比矩阵、方法流程示意图、交互式实验结果图表（可在 Control 与 Treatment 队列之间切换，并显示 95% 置信区间）、消融分析、局限性与有效性威胁、未来工作、参考文献引用，以及可折叠的备用问答附录幻灯片。支持 Arrow/Space/滑动导航、G 概览网格、N 演讲者备注 + 实时答辩计时器、F 全屏和横向打印 PDF。

- 受众：准备论文答辩、实验室研讨会和会议报告的博士生、硕士生、博士后研究人员和教职员工。
- 目标：交付一份沉稳、权威、零杂乱的学术网页幻灯片，实时渲染清晰的实证图表，并能干净地打印为存档 PDF。
- 基调：学术、权威、证据优先、温暖而具有档案般的清晰感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/newsreader（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/newsreader（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 12 张幻灯片、演讲者备注、实证实验队列数据集（均值、标准差、95% 置信区间、p 值）、消融行、引用和备用问答附录答案集中到 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将所有 12 张幻灯片干净地渲染为横向 16:9 的存档页面，且不含任何交互式界面元素。

## 变量
- [CANDIDATE] — 演讲者姓名（默认："Elena Lindqvist"）。虚构的研究生姓名
- [INSTITUTION] — 虚构的大学（默认："Alderbrook School of Urban Systems"）。虚构的大学或研究机构
- [THESIS_TITLE] — 论文标题（默认："Adaptive Tree-Canopy & Albedo Co-Optimization for Urban Heat Mitigation"）。完整的学术论文标题
- [DEPARTMENT] — 学术院系（默认："Doctoral Program in Computational Urbanism"）。院系或学部名称
- [KEY_FINDING] — 头条量化发现（默认："−3.4°C Peak Surface Cooling · p < 0.001"）。主要实证结论及统计指标
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/thesis-defense-academic-slide-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色
- 暖色档案纸（Warm Archival Paper）`#FAF9F5` — 主幻灯片舞台表面
- 工作室亚麻哑光（Studio Linen Matte）`#F1EFE8` — 外层演示桌面哑光、细微表头和图表卡片
- 牛津海军蓝（Oxford Navy）`#162447` — 主要学术标题、结构线、对照组系列和主要操作
- 学术勃艮第红（Scholarly Burgundy）`#9B2226` — 假设标注、处理组高亮系列、图表编号和关键发现
- 田野青绿（Field Teal）`#1D6F63` — 混合处理组条形系列和统计显著性指示
- 墨石板灰（Ink Slate）`#2A3342` — 高对比度正文和表格文本
- 档案分隔线（Archival Rule）`#DCD8CC` — 清晰的 1px 网格线、图表轴和页码分隔线

### 字体排印
- 幻灯片标题、定理陈述和引用块：Newsreader（OFL），字重 500/600/700
- 正文段落、表格和委员会标签：Inter（OFL），字重 400/500/600
- 引用 [1]、p 值、公式、幻灯片页码和答辩计时器：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：真正的 16:9 居中演示舞台，干净地框在 1440x900 桌面视口内，顶部有纤细的学术页码栏，底部有紧凑的演讲者 HUD（幻灯片计数器、进度线、G 网格、N 备注/计时器、Q&A 附录、F 全屏、打印 PDF）。在 390x844 移动端上，干净堆叠，触控舒适，文字零裁切。
- 圆角：精致的编辑锐利感：16:9 舞台卡片和数据图表面板为 8px，数据集切换标签和引用标签为 4px。
- 动效：幻灯片之间清晰的水平交叉溶解（200ms ease-out；在 prefers-reduced-motion 下即时切换）。
- 动效：在第 6 张幻灯片上切换 Control、Canopy-Only、Albedo-Only 和 Hybrid 队列时，平滑的 SVG 条形与置信区间插值。
- 图像：所有图表均以出版级内联 SVG 渲染：第 1 张幻灯片计算城市热岛网格可视化（颜色编码的地块热力轮廓与传感器叠加层），第 5 张幻灯片 4 阶段计算方法流程图，第 6 张幻灯片交互式实证条形/须线 CI 图表，以及第 7 张幻灯片消融敏感性瀑布图。

## 页面与区块
### [THESIS_TITLE] — [CANDIDATE] (`index.html`)
1. **幻灯片 01 — 学术标题版与计算热网格样本** — 双栏 16:9 学术开场画面。左栏（60%）：酒红色等宽字体眉题 'DOCTORAL THESIS DEFENSE · [DEPARTMENT]'，权威的 Newsreader 衬线标题 '[THESIS_TITLE]'，清晰的牛津海军蓝水平分隔线，演讲者与委员会区块（'Candidate: [CANDIDATE]'、'[INSTITUTION]'、'Committee: Prof. H. Lindholm (Chair), Prof. M. Okafor, Prof. S. Takahashi'），以及一个酒红色边框的头条指标标注胶囊 '[KEY_FINDING]'。右栏（40%）：定制的出版级内联 SVG 图（'Fig. 1.0 — Simulated Parcel Thermal Delta Grid, n = 4,820 blocks'），展示建筑街区热力图，包含等温线环、冠层节点和校准的 −4.0°C 至 +1.0°C 比例图例，使首屏具有强烈的学术视觉分量。
   布局：非对称 7:5 学术封面框架，填充 16:9 舞台，留有充裕的档案纸边距。
   动效：加载时 SVG 等温线微妙显现（立即可见，不透明度为 1）。
2. **幻灯片 02–05 — 研究空白、假设、文献矩阵与方法管线** — 幻灯片 02（动机与研究空白）：城市热差异指标，配以 3 条尖锐的空白陈述和正式的 H1/H2 假设，置于酒红色左边框标注框中。幻灯片 03（文献比较矩阵）：结构化学术表格，比较 5 个先前的城市建模框架，涵盖空间分辨率、反照率耦合、冠层蒸腾、运行成本和开放验证，并以牛津海军蓝浅色高亮 '[CANDIDATE] (This Work)'。幻灯片 04（研究地点与传感器语料库）：3 个气候区概况，配以清晰的矢量高程与传感器密度卡片（4,820 个地块，18 个月热遥测）。幻灯片 05（方法管线）：清晰的 4 阶段 SVG 架构工作流（Satellite Thermal Ingestion -> Coupled Microclimate Solver -> Multi-Objective Pareto Optimizer -> Out-of-Sample Street Validation），附数学目标记号。
   布局：一致的 16:9 幻灯片模板，带运行页眉（'[CANDIDATE] · [INSTITUTION]'）和编号图注。
   动效：通过 ArrowRight/ArrowLeft、Space、滑动或底部 HUD 箭头实现干净的幻灯片切换。
3. **幻灯片 06–08 — 交互式实证结果图表、消融研究与空间公平性** — 幻灯片 06（交互式实验结果）：交互式队列切换按钮（'All Cohorts'、'Control Baseline'、'Canopy Only'、'High-Albedo Only'、'Co-Optimized Hybrid'）以及指标视图切换器（'Peak Surface ΔT °C' 与 'Pedestrian Comfort Index'）。渲染清晰的 SVG 分组图表，带有可见的 95% 置信区间误差须线、精确均值标签、p 值注释（p < 0.001）以及随用户切换队列而更新的实时统计摘要读数。幻灯片 07（消融与敏感性分析）：水平 SVG 贡献分解，分离出冠层几何（48%）、屋顶反照率（31%）、街道峡谷通风（14%）和土壤水分耦合（7%）。幻灯片 08（分布公平性与政策成本）：帕累托前沿 SVG 散点图，绘制各干预层级每 $1M 预算的降温效果。
   布局：全宽出版图表舞台，配以清晰的交互式筛选胶囊和统计脚注。
   动效：队列切换时 SVG 条形/须线高度平滑过渡。
4. **幻灯片 09–12 — 局限性、未来方向、参考文献与交互式问答附录** — 幻灯片 09（有效性威胁与局限性）：坦诚的 3 栏学术矩阵（内部有效性、外部可推广性、传感器校准边界），附缓解协议。幻灯片 10（未来研究议程）：3 个编号的博士后延伸方向，附具体验证里程碑。幻灯片 11（精选参考文献）：8 条格式整洁的编号学术引用（[1]–[8]），使用 JetBrains Mono + Inter，附 DOI 标签和可点击的复制引用按钮。幻灯片 12（答辩总结与备用问答附录）：简洁的 3 点要点综合，加上 4 张可点击展开的 'Committee Backup Q&A Cards'（例如 'A1: Sensitivity to extreme humidity waves'、'A2: Solver convergence proof & runtime scaling'、'A3: Municipal tree-maintenance lifecycle cost'、'A4: Sensor drift audit'），点击后打开丰富的迷你图和简洁的口头回答。
   布局：干净的结构化学术收尾幻灯片 + 交互式备用问答抽屉，可从幻灯片 12 和底部 HUD 访问。
   动效：备用问答卡片的手风琴式展开。
5. **演讲者人体工学 HUD — G 概览网格、N 演讲者备注 + 答辩计时器与打印模式** — 16:9 舞台下方纤细不显眼的底部控制条，显示上一页/下一页箭头、实时幻灯片索引（'01 / 12'）+ 分段进度条、'G · Overview' 模态框（显示全部 12 张幻灯片缩略预览以便即时跳转）、'N · Notes & Timer' 可折叠底部/侧边抽屉（显示当前幻灯片的定制演讲要点，以及可用的 Start/Pause/Reset 20:00 答辩倒计时器）、'F · Fullscreen' 按钮，以及调用 window.print() 的 'Print / PDF' 触发器。
   布局：紧凑的 48px 学术 HUD 栏，配高对比度牛津海军蓝控件；在 390px 移动端零溢出。
   动效：备注抽屉上滑和概览模态框淡入。

## 资源
- 图标：Lucide React 图标（lucide-react，ISC 许可证），用于导航箭头、网格概览、演讲者备注、计时器、全屏和打印。
- 字体：通过 @fontsource/newsreader、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要在幻灯片页眉、页脚或演讲者 HUD 内渲染任何“Template by VibeFather”或第三方水印文字。
- 不要使用真实的大学名称、校徽或真实教师姓名；只使用虚构变量和虚构的委员会成员。
- 不要让幻灯片 01 只是纸面上的纯文本；确保右侧的 SVG 热网格样本图在首屏上方清晰渲染。
- 不要让任何幻灯片内容在 1440x900 的 16:9 舞台内发生垂直裁切或溢出，并确保在 390x844 下垂直堆叠干净、水平零溢出。
- 不要加载 CDN 字体或生成 source map；将 Vite 配置为 base: './' 和 sourcemap: false。

---
— Prompt by VibeFather · https://vibefather.ai/t/thesis-defense-academic-slide-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
