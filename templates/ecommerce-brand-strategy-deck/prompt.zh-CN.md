> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 电商品牌策略演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一套董事会级别的 11 页 16:9 交互式演示文稿，[BRAND] 是一个虚构的 DTC 专业家用咖啡硬件品牌（[FLAGSHIP_SKU]），正在筹备其全渠道扩张战略。严格遵循 VibeFather 交互式幻灯片工艺标准：每页保持克制的管理层文本密度（可快速浏览的加粗指标、干净的建筑摄影、清晰的 SVG 可视化——绝不出现拥挤的文字墙）、完整键盘导航（← / → / Space / Home / End）、触摸滑动、低调的底部进度条 + 幻灯片计数器（'01 / 11'）、G 键打开实时 11 页缩略图总览网格、N 键切换浮动演讲者备注 + 实时演示计时器抽屉、F 键切换全屏，以及一个专用的打印 / 保存 PDF 按钮，由干净的 16:9 @media print 样式表驱动（每张横向页面一页清晰幻灯片，隐藏所有 UI 界面元素）。亮点包括第 07 页的标志性交互式渠道组合收入模拟器（DTC Storefront %、Specialty Retail Partners %、Whole-Bean Subscription Attach % 和 Boutique Hospitality % 的滑块，动态计算 3-Year Projected Revenue、Blended Gross Margin %、LTV:CAC Ratio，并动画展示多年 SVG 收入堆叠图表）。

- 受众：DTC 品牌创始人、电商增长负责人、零售战略顾问和消费品路演团队。
- 目标：将奢华 Braun-meets-Kinfolk 咖啡硬件摄影与清晰、面向投资者的交互式全渠道战略演示相融合，并能干净地导出为 PDF。
- 基调：管理层级的清晰度、触觉工业设计权威感、严谨的排版——零通用幻灯片剪贴画或臃肿的要点墙。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、600、italic）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 11 个幻灯片定义、演讲者备注、变量默认值、客户细分数据、单位经济数据、渠道组合财务模型参数、零售扩张城市和 Q4 发布里程碑存储在 src/content.ts 中。
  - 将所有 6 张生成的咖啡硬件照片下载到 public/images/ 中，并通过 ./images/<file> 引用。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏所有演示界面元素，并以清晰的 16:9 横向比例渲染全部 11 张幻灯片（break-after: page）。

## 变量
- [BRAND] — 咖啡硬件品牌（默认：“Kettler & Brew”）。虚构的精品的家用咖啡品牌
- [FLAGSHIP_SKU] — 主打产品名称（默认：“Forma Precision Brewer”）。旗舰台式咖啡设备名称
- [DECK_TITLE] — 演示标题（默认：“Omnichannel Growth & Retail Strategy”）。高管战略演示文稿标题
- [TARGET_ARR] — 3 年营收目标（默认：“$42M Target GMV”）。头条财务雄心
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/ecommerce-brand-strategy-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色
- Espresso Walnut（浓缩胡桃木）`#1C1613` — 封面幻灯片、深色硬件章节、交互式模拟器控制台与主文字色
- Warm Crema Oat（暖奶油燕麦）`#F6F1E9` — 主发光编辑式幻灯片画布
- Toasted Linen（烘烤亚麻）`#EAE1D3` — 细微统计卡片、对比栏与表格表面
- Roasted Terracotta（烤陶土）`#C45D35` — 主强调条、收入曲线高亮、活跃渠道标记与进度条
- Brushed Brass（拉丝黄铜）`#C89D5C` — 深色 Espresso Walnut 幻灯片上的次级奢华数据强调色
- Roast Umber（烘焙赭土）`#5C4D44` — 次级说明文字、坐标轴标签与幻灯片脚注（已通过 AA 对比度验证）

### 字体排印
- 幻灯片展示标题与主视觉指标：Fraunces（OFL），字重 400/600
- 简洁幻灯片要点、标签与演讲者备注：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 幻灯片索引（01/11）、LTV/CAC 比率、利润率与计时器：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：视口居中的 16:9 幻灯片舞台（aspect-[16/9]，max-w-[1280px]），四周环绕沉稳的 Espresso Walnut 演示桌面；在 1440x900 桌面端严格适配且无内部溢出，在 390x844 移动端干净地适配为可滑动的全高演示卡片。
- 圆角：利落的编辑式边框（6px-12px），配以 1px 细石色/黄铜色分隔线与充裕的幻灯片边距。
- 动效：通过键盘或点击导航时，平滑的方向性幻灯片交叉淡入/滑动。
- 动效：Slide 07 的 Channel-Mix Simulator 内包含实时 SVG 堆叠收入柱与动画 KPI 数字；遵循 prefers-reduced-motion。
- 图像：六张风格统一的中画幅精品咖啡工业设计摄影：雕塑感哑光黑台面意式咖啡机（封面）、带胡桃木手柄的极简鹅颈电水壶、精密锥形磨盘研磨机细节、未漂白模塑纸浆奢华开箱包装、阳光充足的旗舰零售品鉴吧台室内，以及温暖的晨间手冲仪式桌。

## 页面与区块
### [BRAND] — [DECK_TITLE] (`index.html`)
1. **极简演示控制栏与快捷键浮层** — 低调不打扰的底部控制坞，显示上一页/下一页箭头、可点击的幻灯片指示器（'01 / 11'）、细长的 Roasted Terracotta（烤陶土色）进度条、网格按钮（'G'）、演讲者备注 + 实时计时器开关（'N'）、全屏（'F'），以及调用 window.print() 的 'Print / PDF' 按钮。键盘处理器支持 ArrowLeft、ArrowRight、Space、Home、End、G、N、F 和 Escape（编辑输入框时忽略）。
   布局：固定底部半透明控制条（在 @media print 时隐藏）。
   动效：平滑的进度条宽度过渡。
2. **幻灯片 01–04：封面、市场转变、旗舰产品阵容与客户画像** — 幻灯片 01（封面 — Espresso Walnut（浓缩咖啡胡桃木色）深色幻灯片）：右侧对齐的全出血浓缩咖啡机照片（./images/hero-espresso.webp），Fraunces 标题 '[BRAND] · [DECK_TITLE]'，副标题包含 [FLAGSHIP_SKU] 与 [TARGET_ARR]，等宽字体的机密董事会演示标签。幻灯片 02（台面转变 — Warm Crema Oat（暖奶油燕麦色））：3 个超大 Fraunces 市场数据标注（'68% Brew Specialty at Home'、'$410 Avg Hardware Basket'、'3.4x Consumable Attach'），搭配晨间手冲仪式照片（./images/ritual-pourover.webp）。幻灯片 03（核心硬件生态）：清爽的 3 列展示，包含 ./images/hero-espresso.webp（[FLAGSHIP_SKU] $640）、./images/kettle-studio.webp（Arc Gooseneck Kettle $195）和 ./images/grinder-macro.webp（Burr-01 Precision Grinder $290），外加毛利率徽章（58%–64%）。幻灯片 04（三个高 LTV 买家细分）：干净的 3 列建筑感卡片，对比 Ritual Architects、Design Upgraders 和 Boutique Hospitality Buyers，包含 AOV、复购率和获客渠道。
   布局：每张幻灯片严格按清晰的 16:9 画幅比例排版，留白充裕，每张幻灯片不超过 60 个词的精炼高管文案。
   动效：清爽的幻灯片过渡。
3. **幻灯片 05–08：单位经济模型、包装工艺、交互式渠道组合模拟器与零售扩张地图** — 幻灯片 05（单位经济模型与 LTV:CAC 桥接）：干净的 SVG 瀑布图，拆解 $640 AOV → 61% 毛利率 → $78 综合 CAC → 4.8x 24 个月 LTV:CAC，并包含咖啡豆订阅带来的消耗品提升。幻灯片 06（开箱与包装护城河）：以 ./images/packaging-craft.webp 为锚点的编辑式跨页，展示零塑料模塑纸浆托盘、压凹凸品鉴手册，以及降低 18% 的货运体积。幻灯片 07（标志性交互幻灯片 — 全渠道收入与利润率模拟器）：Espresso Walnut（浓缩咖啡胡桃木色）交互式财务面板，包含 4 个触感范围滑块（DTC Web Mix %、Specialty Retail Doors 数量 20–180、Bean Subscription Attach Rate 15%–65%、Average Hardware AOV $320–$780）+ 3 个一键场景（'DTC-First'、'Balanced Omnichannel'、'Retail Scale'），实时更新清晰的 SVG 三年收入堆叠图、综合毛利率 %、EBITDA 利润率 % 和回本月数。幻灯片 08（北美与欧洲零售旗舰地图）：代码绘制的风格化 SVG 枢纽地图，将 6 个目标旗舰城市与阳光充足的品鉴吧室内照片（./images/retail-bar.webp）配对。
   布局：幻灯片 07 使用干净的 12 列分割（5 列触感滑块 + 预设，7 列实时 SVG 图表与 4 个 KPI 磁贴），在 16:9 内无需滚动即可完整呈现。
   动效：幻灯片 07 上实时 SVG 柱高插值。
4. **幻灯片 09–11：Q4 假日发布日历、资本分配与执行摘要** — 幻灯片 09（季节性 Q4 与假日发布节奏）：水平 4 季度视觉里程碑轨道，从 Q1 Supply Tooling 到 Q4 Holiday Gift Box & Pop-Up Bars。幻灯片 10（增长投资与护栏）：干净的 2 列资本分配拆解（40% Inventory & Tooling、30% Creator & Retail Display、20% R&D Gen-2 Grinder、10% Working Reserve），并配有清晰的回本护栏。幻灯片 11（收尾承诺 — Espresso Walnut（浓缩咖啡胡桃木色）深色幻灯片）：精炼的 3 点董事会要点、[TARGET_ARR] 标题锚点，以及干净的收尾联系行，附带一键 'Print / Export PDF' 与 'Restart Deck' 操作。
   布局：全部 11 张幻灯片采用一致的 16:9 编辑式网格，并配有编号等宽字体幻灯片页眉。
   动效：干净的幻灯片过渡。

## 资源

- 图片：将 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/hero-espresso.webp 下载到 public/images/hero-espresso.webp —— 雕塑感哑光浓咖啡色与拉丝钢台面家用浓缩咖啡机，配暖色胡桃木手柄的冲煮头，置于氛围感建筑摄影棚灯光下（封面与产品阵容）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/kettle-studio.webp 下载到 public/images/kettle-studio.webp —— 极简哑光陶土炭色电热鹅颈手冲壶，配车削胡桃木手柄，置于磨砂洞石台面（产品阵容）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/grinder-macro.webp 下载到 public/images/grinder-macro.webp —— 精密工业设计棚拍照片，展示线条流畅的哑光阳极氧化炭色单剂量电动咖啡磨豆机，配滚花黄铜调节环（产品阵容）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/packaging-craft.webp 下载到 public/images/packaging-craft.webp —— 编辑风格开箱静物照，展示未漂白模塑纸浆可持续硬件包装、陶土色牛皮纸盒与哑光炻器品鉴杯，表面严格留空无品牌（包装幻灯片）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/retail-bar.webp 下载到 public/images/retail-bar.webp —— 阳光充足的建筑感精品咖啡硬件旗舰零售展厅，配凹槽暖色橡木品鉴吧台、炻器陶瓷与宁静灰泥墙面（零售扩张幻灯片）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/37a962f2-9c70-43a6-997d-aa04d34513e5/ritual-pourover.webp 下载到 public/images/ritual-pourover.webp —— 金色晨光照射手工棱纹陶瓷手冲滤杯，在洞石厨房中岛上于玻璃分享壶上方轻轻冒热气（市场转变幻灯片）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图标：lucide-react（ISC），用于 chevron-left、chevron-right、layout-grid、sticky-note、maximize、printer、sliders 和 trending-up 图标。
- 字体：通过 @fontsource/fraunces、@fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要在 16:9 桌面幻灯片中堆满大段文字或出现垂直滚动条。
- 不要省略键盘导航（ArrowLeft/ArrowRight/Space/Home/End）、G 概览网格、N 演讲者备注 + 计时器、F 全屏，或 16:9 @media print PDF 支持。
- 不要引用任何真实的咖啡设备品牌或真实零售连锁店。
- 不要在演示文稿的任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印/提及。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接都必须是 '#slide-1' 或 './index.html'。
- 不要加载 CDN 字体、外部图片 URL 或后端 API；dist/ 中不要有 source map。
- 不要在幻灯片上显示 2025 或 2026 这样的具体日历年——使用 Year 1 / Year 2 / Year 3 和 Q1–Q4。

---
— Prompt by VibeFather · https://vibefather.ai/t/ecommerce-brand-strategy-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
