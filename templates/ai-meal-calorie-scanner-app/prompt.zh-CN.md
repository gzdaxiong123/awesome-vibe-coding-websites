> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# AI 膳食卡路里扫描应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个真正的全出血响应式移动优先 AI 营养与卡路里记录 PWA，名为 [BRAND]，面向 [USER_NAME]（每日目标 '[DAILY_GOAL_KCAL]'，重点展示 '[FEATURED_SCAN]'）。移动端使用简洁的 4 标签底部栏（Today、Scan、Diary、Trends）；桌面端使用简洁的左侧栏 + 均衡分栏的健康工作区（零虚假手机边框！）。以 6 张风格统一的俯拍健康餐食照片为锚点，照片已本地下载到 public/assets/（每张都在餐食/示例扫描中唯一使用！）。功能包括动画 SVG 每日卡路里与宏量营养环（Protein / Carbs / Fat）、一个交互式模拟“Scan a Meal”工作室，带有动画扫描线 + SVG 食材标注标签 + 实时份量倍数记录，可直接记入 Today's Diary、触感式饮水摄入（+250ml）追踪器、7 天 SVG 摄入趋势图，以及持久化在 localStorage 中的已保存收藏。清晰标注为示意性健康追踪器（无医疗声明）。

- 受众：消费级 AI 创始人、健康应用构建者、独立开发者和 UI 设计师，正在发布营养与习惯追踪 PWA。
- 目标：交付一个清新、诱人、真正可交互的 AI 餐食扫描器与宏量营养记录 PWA 起步项目，开箱即用。
- 语气：清新日光的有机澄澈感，鼓励性的健康工艺，零临床术语。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (600, 700, 800)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 从 Assets 下载全部 6 张俯拍健康餐食 webp 照片到 public/assets/，并严格通过相对路径 ./assets/<file> 加载。
  - 在 src/content.ts 中存储 6 份逼真的可扫描餐食示例（每份配有其唯一的本地照片、食材边界坐标、卡路里/宏量营养素分解）、3 份为 Today 记录的种子餐食、水杯计数和 7 天历史宏量营养素数组；将所有已记录的餐食、份量调整、收藏和水杯点击持久化到 localStorage。

## 变量
- [BRAND] — 健康应用名称（默认：“NutriLens”）。虚构的 AI 营养 PWA 名称
- [USER_NAME] — 会员名字（默认：“Maya Lin”）。虚构的应用用户
- [DAILY_GOAL_KCAL] — 每日卡路里目标（默认：“2,100 kcal”）。格式化后的每日摄入目标
- [FEATURED_SCAN] — 默认激活的扫描餐食（默认：“Seared Salmon & Avocado Grain Bowl”）。Scan Studio 中的聚焦餐食
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/ai-meal-calorie-scanner-app（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色（Colors）
- 日光叶色画布（Daylight Leaf Canvas）`#F8FAF7` — 主清爽有机日光背景
- 纯瓷卡片（Pure Porcelain Card）`#FFFFFF` — 环形仪表盘、扫描取景卡片、日记行和趋势图表
- 深林墨色（Deep Forest Ink）`#14261C` — 主标题、卡路里数字和活动导航
- 牛油果绿（Avocado Green）`#22C55E` — 卡路里完成环、Scan Meal 主 CTA、蛋白质/健康标签和水条
- 柑橘橙（Citrus Orange）`#F97316` — 碳水宏量环、扫描食材标注引脚和连续火焰徽章
- 天空补水色（Sky Hydration）`#0EA5E9` — 饮水追踪杯和脂肪/补水强调色
- 鼠尾草细线（Sage Hairline）`#E3EBE2` — 清爽 1px 结构分隔线

### 排版
- 品牌标识、剩余卡路里显示和区块标题：Plus Jakarta Sans（OFL），字重 600/700/800
- 餐食描述、食材分解和日记标签：Inter（OFL），字重 400/500/600
- 卡路里（620 kcal）、宏量克数（42g P）、份量倍数（1.25×）和日期：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：真正的全出血响应式 PWA（零假手机边框！）。桌面 1440x900：224px 左侧导航栏（品牌、4 个视图、Quick Scan CTA、Illustrative Wellness 注释、[USER_NAME] 卡片）+ 平衡的 2 列 Today & Live Scan Workspace（左侧：卡路里与宏量 SVG 环 + 今日记录餐食，配真实俯拍食物照片 + 饮水追踪器；右侧：交互式“Scan a Meal”预览工作室，已显示“[FEATURED_SCAN]”，带有发光的食材标注标签，让桌面首屏看起来毫无疑问就是 AI Meal Scanner！）。移动端 390x844：清爽紧凑的不透明 56px 顶栏，堆叠的环形 + Scan CTA + 餐食 + 原生 64px 4 标签底部栏（Today、Scan、Diary、Trends）对齐在同一基线上。
- 圆角：清新触感消费级曲线：宏量摘要和扫描取景卡片 20px，餐食照片卡片 14px，宏量胶囊、扫描引脚和水滴 999px。
- 动效：动画 SVG stroke-dashoffset 宏量环，以及在 Scan Studio 中选择新餐食时的清爽水平激光扫描扫过（在 prefers-reduced-motion 下为干净的即时读数）。
- 动效：平滑的补水杯填充动画和实时份量滑块卡路里重算。
- 图像：6 张风格统一的俯拍阳光健康餐食照片（salmon-avocado-bowl、matcha-chia-parfait、chicken-quinoa-salad、avocado-egg-toast、tofu-soba-noodles、berry-protein-smoothie）——每张都干净地用于其专属餐食卡片和交互式 AI 扫描仪样本，并叠加 SVG 食材标注芯片，另为 [USER_NAME] 提供一张温暖的自定义 SVG 肖像头像。

## 页面与区块
### [BRAND] — AI 餐食扫描器与每日宏量营养素追踪器（`index.html`）
1. **自适应外壳 — 桌面左侧栏与移动端 4 标签底部导航** — 桌面端 224px 纯白侧栏，带 [BRAND] 叶片透镜 SVG 标志、牛油果绿“+ Scan a Meal”按钮、4 个视图（“Today”、“Scan Studio”、“Meal Diary”、“7-Day Trends”）、低调的“Illustrative wellness UI · Not medical advice”页脚注释和 [USER_NAME] 自定义 SVG 头像卡片。移动端（<768px）：紧凑不透明 56px 顶栏 + 原生固定 4 标签底部栏（“Today”、“Scan”、“Diary”、“Trends”），整齐对齐于同一基线。
   布局：全出血响应式 PWA 外壳；严格零虚假手机边框。
   动效：平滑视图切换。
2. **今日概览 — 卡路里与宏量营养素 SVG 圆环、饮水计数器与今日餐食** — 主视觉营养摘要卡片，包含醒目的 SVG 每日卡路里圆环（“1,465 / [DAILY_GOAL_KCAL] · 635 left”）以及 3 条清晰的颜色编码宏量营养素进度条/圆环（蛋白质 108g/145g，牛油果绿；碳水 142g/210g，柑橘橙；脂肪 48g/65g，森林石板灰）。紧邻其旁/下方：触感饮水追踪器（“6 / 8 glasses · 1.5L”，带可点击水杯图标和实时更新的“+250ml”按钮）以及今日记录餐食信息流，展示 3 份不同餐食及其清晰的方形俯拍食物缩略图（'./assets/avocado-egg-toast.webp'、'./assets/chicken-quinoa-salad.webp'、'./assets/matcha-chia-parfait.webp'）、宏量营养素胶囊标签、爱心收藏切换和删除选项。
   布局：桌面端左栏与实时 Scan Studio 面板并排平衡；移动端首屏干净垂直堆叠。
   动效：记录新餐食时实时 SVG 圆环弧线动画。
3. **交互式“Scan a Meal”工作室（模拟 AI 菜品识别与份量滑块）** — 预加载“[FEATURED_SCAN]”（'./assets/salmon-avocado-bowl.webp'），使首个桌面视口立即展示标志性 AI 视觉标注界面！用户可点击 6 个示例菜品缩略图（全部 6 张独特照片：Salmon Bowl、Avocado Egg Toast、Chicken Quinoa、Chia Parfait、Tofu Soba、Berry Smoothie），或输入自定义菜品描述并点击“Analyze Meal”触发清晰的 900ms 视觉扫描扫掠。直接在菜品照片上叠加显示清晰的食材图钉徽章（例如“Wild Salmon · 280 kcal”、“Avocado · 120 kcal”、“Quinoa · 160 kcal”、“Edamame · 60 kcal”）、可编辑份量倍数滑块（“0.5×”、“1.0×”、“1.5×”、“2.0×”）实时重新计算总 kcal 和宏量营养素、餐段选择器（“Breakfast / Lunch / Dinner / Snack”）以及主牛油果绿“Log to Today”按钮，真正添加餐食并更新每日卡路里圆环！
   布局：桌面端 Today 视图右侧焦点工作室面板 + 移动端专用全焦点“Scan”视图。
   动效：动画扫描光束扫掠和交错食材胶囊徽章。
4. **餐食日记、收藏夹与 7 天摄入趋势视图** — 日记视图允许用户按餐段（Breakfast/Lunch/Dinner/Snack）筛选已记录餐食、浏览收藏夹并一键“+ Quick Log”、查看完整每日宏量营养素总计。趋势视图渲染干净的交互式 SVG 7 天卡路里摄入柱状图，带虚线“[DAILY_GOAL_KCAL]”目标线、每日悬停提示、每周蛋白质/碳水/脂肪比例环形图和 7 天饮水连续统计。
   布局：干净的全宽标签视图，匹配桌面和移动外壳。
   动效：7 天 SVG 图表柱上的平滑悬停提示。

## 资源
- 图片：下载 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/salmon-avocado-bowl.webp 到 public/assets/salmon-avocado-bowl.webp（alt：烤三文鱼、牛油果、毛豆和藜麦谷物碗的俯视图）。用于 Scan Studio 默认项。
- 图片：下载 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/matcha-chia-parfait.webp 到 public/assets/matcha-chia-parfait.webp（alt：配有无花果、蓝莓和开心果的希腊酸奶奇亚籽碗俯视图）。用于 Breakfast/Snack。
- 图片：下载 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/chicken-quinoa-salad.webp 到 public/assets/chicken-quinoa-salad.webp（alt：配有红薯、菠菜和鹰嘴豆的香草鸡肉碗俯视图）。用于 Lunch。
- 图片：下载 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/avocado-egg-toast.webp 到 public/assets/avocado-egg-toast.webp（alt：顶部配有半熟蛋和豌豆苗的酸面包牛油果吐司俯视图）。用于 Breakfast。
- 图片：下载 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/tofu-soba-noodles.webp 到 public/assets/tofu-soba-noodles.webp（alt：配有煎芝麻豆腐和西兰苔的冷荞麦面俯视图）。用于 Dinner 示例扫描。
- 图片：下载 https://media.vibefather.ai/assets/4b9a7bc5-2bd9-4b02-8daf-1eab88db155e/berry-protein-smoothie.webp 到 public/assets/berry-protein-smoothie.webp（alt：配有香蕉、草莓和南瓜籽的浆果可可冰沙碗俯视图）。用于 Snack 示例扫描。
- 图标：Lucide React 图标（lucide-react，ISC 许可证），用于相机扫描、火焰、水滴、日记本、柱状图、心形和加号。
- 字体：通过 @fontsource/plus-jakarta-sans、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要将应用包裹在伪造的手机边框或模拟的 iOS 状态栏中；要构建一个真正的响应式全出血 PWA。
- 不要在导航、卡片或页脚内渲染任何“Template by VibeFather”或第三方水印文字。
- 不要做出医疗、减肥治愈或诊断方面的声明；要明确将其定位为说明性的个人健康追踪器。
- 不要热链接图片、使用 CDN 字体或生成 source map；将 Vite 配置为 base: './' 和 sourcemap: false。

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-meal-calorie-scanner-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
