> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 公司简介合作演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一份 12 页的公司资质、品牌简介与商业合作演示文稿，面向虚构的模块化清洁能源工程公司 [COMPANY_NAME]（“[TAGLINE]”，规模“[HEADLINE_METRIC]”，办公地点“[HQ_CITIES]”）。以 6 张风格统一的建筑与工业工作室摄影作品为视觉锚点，图片已下载至本地 public/assets/ 目录。内容包括使命与指标、一个可交互点击的 Global Footprint SVG Map（5 个区域枢纽，实时更新遥测数据）、核心能力、3 个配图项目聚焦、一个可交互的 Partnership Tier Comparator 表格（3 条合作伙伴路径，配有可点击的规模切换器）、高管背书、认证矩阵以及结尾的联系页幻灯片。支持 Arrow/Space/滑动导航、G 概览网格、N 演讲者备注 + 计时器、F 全屏，以及横向 16:9 @media print PDF。

- 受众：B2B 创始人、业务拓展高管、企业合作总监，以及向机构合作伙伴进行推介的清洁技术工程公司。
- 目标：提供一份沉稳、适合董事会的国际公司资质网页演示文稿，将建筑摄影与可交互的区域及合作伙伴层级探索相结合。
- 基调：国际企业级的清晰感、建筑般的从容，以及可验证的工程严谨性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（600、700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 从 Assets 下载全部 6 张风格统一的建筑类 webp 照片到 public/assets/，并严格通过 ./assets/<file> 加载。
  - 将所有 12 张幻灯片、5 个可点击的全局枢纽数据集、3 个交互式合作层级、认证信息和演讲者备注集中到 src/content.ts 中；包含一个专用的横向 16:9 @media print 样式表。

## 变量
- [COMPANY_NAME] — 虚构公司名称（默认：“Varde Gridworks”）。虚构的清洁能源工程公司
- [HEADLINE_METRIC] — 头条部署指标（默认：“2.4 GW Modular Storage Deployed”）。主要资质规模数字
- [TAGLINE] — 企业定位语（默认：“Modular grid-scale clean energy infrastructure engineered for rapid deployment.”）。简洁的一句话使命
- [HQ_CITIES] — 全球枢纽城市（默认：“Oslo · Munich · Seattle”）。简短的国际城市行
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/company-profile-partnership-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 暖调建筑石材色（Warm Architectural Stone）`#F6F4EF` — 主 16:9 幻灯片舞台表面
- 桌面亚麻色环绕（Desk Linen Surround）`#EAE6DD` — 外层演示视口哑光与卡片边框
- 炭灰板岩色（Charcoal Slate）`#16181D` — 主标题、技术规格与深色对比幻灯片
- 深祖母绿色（Deep Emerald）`#0F766E` — 主品牌强调色、活跃地图枢纽、层级高亮与认证徽章
- 风化铜色（Weathered Copper）`#C26D3D` — 次级工程高亮、数据标注与幻灯片进度条
- 柔和石墨色（Muted Graphite）`#4B5563` — 可读的次级企业文案
- 石材细线色（Stone Hairline）`#D8D3C8` — 清晰的 1px 国际网格线

### 字体排印
- 幻灯片标题、章节标题与主视觉 KPI 数字：Plus Jakarta Sans（OFL），字重 600/700/800
- 企业叙述、项目规格与合作伙伴矩阵：Inter（OFL），字重 400/500/600
- MW 指标、ISO 代码、幻灯片页码与演讲者计时器：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：清晰的 16:9 国际网格舞台，干净地填满 1440x900 视口（紧凑均衡的内边距，零多余垂直空白！），紧凑的底部演讲者 HUD（幻灯片计数器、G Overview、N Notes/Timer、F Fullscreen、Print PDF）。干净的垂直堆叠，在 390x844 移动端上配清晰可读的图注。
- 圆角：清晰的建筑级精度：幻灯片舞台与摄影图版为 6px，规格徽章与地图枢纽胶囊为 4px。
- 动效：平滑的水平幻灯片交叉淡入淡出（200ms；在 prefers-reduced-motion 下即时切换）。
- 动效：Slide 04 Global Footprint SVG Map 上的交互式枢纽脉冲与实时遥测更新。
- 图像：6 张风格统一的建筑与清洁能源照片（hq-architecture、modular-battery、solar-facade、offshore-wind、engineering-lab、microgrid-valley），每张独特地部署在专属幻灯片上 + 定制的几何 SVG 世界足迹地图与客户评价中的插画式高管头像。

## 页面与区块
### [COMPANY_NAME] — 企业资质与合作伙伴手册（`index.html`）
1. **幻灯片 01 — 建筑风格企业封面跨页** — 占据主导地位的 16:9 分栏封面，干净地填满整个舞台高度：左侧（50%）呈现祖母绿等宽字体眉题 'COMPANY PROFILE & PARTNERSHIP CREDENTIALS'、加粗 Plus Jakarta Sans 标题 '[COMPANY_NAME]'、简洁的 '[TAGLINE]'、水平铜色分隔线、醒目的资质条（'[HEADLINE_METRIC] · 18 Countries · 99.94% Grid Uptime'）以及底部一行 '[HQ_CITIES]'。右侧（50%）展示满版出血的 './assets/hq-architecture.webp'，边到边铺满，并配有清晰的建筑规格说明文字（'HQ PAVILION · OSLO FJORD'）。
   布局：均衡的 50/50 建筑风格封面，舞台内边距紧凑，无空白死带。
   动效：加载时立即干净呈现。
2. **幻灯片 02–05 — 使命与规模、工程实验室、交互式全球足迹地图与核心能力** — 幻灯片 02（使命与业绩记录）：清晰的 4 项 KPI 高管网格（'2.4 GW Deployed'、'42 Utility Partners'、'11-Week Modular Install'、'0.0 Lost-Time Safety Rate'），置于战略使命支柱之上。幻灯片 03（硬件工程与研发）：非对称跨页，将 './assets/engineering-lab.webp' 与 3 项模块化工程差异化优势配对呈现。幻灯片 04（交互式全球足迹地图）：定制简洁 SVG 世界地图，标绘 5 个可点击的祖母绿/铜色区域枢纽（'Nordics · 840 MW'、'DACH Industrial · 620 MW'、'Pacific Northwest · 480 MW'、'Iberia Solar-Storage · 290 MW'、'East Asia Coastal · 170 MW'）——点击任一枢纽，右侧区域资质卡立即更新，显示实时容量、旗舰客户行业与本地服务 SLA！幻灯片 05（核心能力）：4 个模块化系统架构栏目（Grid Storage Blocks、Photovoltaic Facades、Microgrid Controllers、Lifecycle O&M）。
   布局：多样化的瑞士企业网格跨页。
   动效：幻灯片 04 上的交互式枢纽选择。
3. **幻灯片 06–08 — 三个照片背景项目聚焦** — 幻灯片 06（聚焦 01 — 北欧峡湾电网储能）：全高分栏，配 './assets/modular-battery.webp' + 技术规格表（'180 MWh · Commissioned in 9 Weeks · −42k tCO2/yr'）。幻灯片 07（聚焦 02 — 阿尔卑斯零碳园区）：非对称垂直跨页，以 './assets/solar-facade.webp' + 建筑一体化能源遥测为特色。幻灯片 08（聚焦 03 — 北海海上混合与山谷微电网）：双视觉跨页，将 './assets/offshore-wind.webp' 与 './assets/microgrid-valley.webp' 配对呈现，并展示韧性成果。
   布局：建筑风格案例研究跨页，每张照片均以独特方式使用。
   动效：干净的幻灯片过渡。
4. **幻灯片 09–12 — 交互式合作伙伴层级、客户评价、认证与联系方式** — 幻灯片 09（交互式合作伙伴层级对比）：可点击的层级高亮切换器（'Regional Systems Integrator'、'Co-Development Joint Venture'、'Enterprise Microgrid Host'）+ 项目规模切换（'50 MW'、'150 MW'、'500 MW'），在清晰的 3 栏对比矩阵中动态更新部署时间线、资本支出份额、保修期限与联合工程 SLA。幻灯片 10（合作伙伴背书）：3 条虚构的公用事业与工业高管引述，配有定制插画 SVG 肖像半身像（绝不使用扁平首字母！）。幻灯片 11（认证、合规与 ESG）：清晰结构化的 6 格网格（ISO 9001、ISO 14001、IEC 62933 Safety、UL 9540A、EU Taxonomy Aligned、Zero-Waste Recycling）。幻灯片 12（全球合作伙伴联系方式）：戏剧性的炭灰色（#16181D）收尾跨页，包含 '[COMPANY_NAME]'、'[HQ_CITIES]'、合作伙伴事务台邮箱、可点击的 'Copy Partner Desk Email' 与 'Print / Save PDF' CTA。
   布局：结构化企业收尾跨页 + 紧凑的 46px 底部演示者 HUD（Prev/Next、01/12、G Grid、N Notes & Timer、F Fullscreen、Print PDF）。
   动效：幻灯片 09 上的交互式层级/规模切换更新。

## 资源
- 图片：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/hq-architecture.webp 到 public/assets/hq-architecture.webp（替代文本：极简北欧石灰岩与木材清洁能源总部展馆，俯瞰宁静峡湾）。用于 Slide 01。
- 图片：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/modular-battery.webp 到 public/assets/modular-battery.webp（替代文本：一排整齐的哑光炭黑与拉丝铝制模块化电网级储能单元）。用于 Slide 06。
- 图片：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/solar-facade.webp 到 public/assets/solar-facade.webp（替代文本：当代高山建筑，外覆深祖母绿板岩太阳能玻璃与阳极氧化铜鳍片）。用于 Slide 07。
- 图片：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/offshore-wind.webp 到 public/assets/offshore-wind.webp（替代文本：极简白色海上风力涡轮机在晨光中从雾气弥漫的北方海面升起）。用于 Slide 08。
- 图片：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/engineering-lab.webp 到 public/assets/engineering-lab.webp（替代文本：明亮极简的清洁能源工程实验室，配有橡木工作台与机加工铜部件）。用于 Slide 03。
- 图片：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/microgrid-valley.webp 到 public/assets/microgrid-valley.webp（替代文本：当代北欧生态工业园区的鸟瞰图，包含木结构建筑与微电网）。用于 Slide 08。
- 图标：Lucide React 图标（lucide-react，ISC 许可证），用于演讲者 HUD、地球、盾牌勾选、复制和打印。
- 字体：通过 @fontsource/plus-jakarta-sans、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要在幻灯片页眉、页脚或演讲者 HUD 内渲染任何“Template by VibeFather”或第三方水印文字。
- 不要在 16:9 舞台内的幻灯片内容上下方留下过多的垂直空白内边距；要干净地平衡排版与全出血照片。
- 不要在运行时热链图片；将所有 6 个 webp 文件下载到 public/assets/，并通过 ./assets/<file> 引用。
- 不要使用真实能源公司的商标（Siemens、Tesla、ABB、Vestas、Schneider）；公司和合作伙伴必须严格保持虚构。
- 不要加载 CDN 字体或生成 source map；将 Vite 配置为 base: './' 和 sourcemap: false。

---
— Prompt by VibeFather · https://vibefather.ai/t/company-profile-partnership-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
