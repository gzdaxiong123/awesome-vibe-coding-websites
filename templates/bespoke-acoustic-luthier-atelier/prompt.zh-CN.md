> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制原声乐器制琴工坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的博物馆级编辑式工坊网站，[BRAND] 是一家虚构的大师级声学制琴工作室，位于 [ATELIER_CITY]，手工雕刻音乐会弦乐器。网站以戏剧性的明暗对照（chiaroscuro）全出血首屏开场，主视觉是一张手工雕刻、琥珀色油性清漆小提琴琴头的微距照片（./images/hero-violin-scroll.webp），左侧留出平静的胡桃木阴影呼吸空间，用于 Fraunces 展示字体、音木产地标记，以及通往音木共鸣比较器和定制委托等候名单的主要路径。页面依次呈现：标志性交互式音木声学共鸣比较器（点击 4 种陈年音木——Val di Fiemme 云杉、波斯尼亚火焰枫木、西部红雪松、马达加斯加玫瑰木——观看实时 5 频段 SVG 谐波共鸣曲线在基频温暖度、泛音闪烁、厅堂投射、延音衰减和弓/拨弦起音之间平滑变形，同时显示密度 kg/m³、声速 m/s 和理想乐器搭配）、精选乐器工作台档案（可按小提琴、古典吉他、大提琴、中提琴筛选，附清漆涂层规格、琴身长度，以及交互式“Configure Commission”按钮，点击后打开滑入式委托等候名单抽屉，并持久化在 localStorage 中）、三章工作台工艺跨页（雕刻与厚度修整、天然油性清漆、声学共鸣腔调音）、风干木材库账本（列出分割木料、自然陈化年数和预留状态，不含任何具体日历日期），以及私人聆听室预约详情。

- 受众：独立大师级制琴师、精品原声吉他与小提琴制作者、手工乐器工坊，以及定制传承工艺工作室。
- 目标：传达静谧的精湛技艺、声学科学与博物馆级木工之美，同时将音乐会音乐家转化为私人聆听室预约和定制乐器委托。
- 基调：明暗对照、虔敬、触感、声学精准——克雷莫纳工坊工作台与精致室内音乐厅的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、4 个音木声学数据集（含谐波响应曲线、密度、声速）、4 个定制乐器模型、3 个工作台工艺阶段和 5 行木料库坯料行存储在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 制琴工作室名称（默认：“Bottega Bellini”）。虚构的原声制琴工坊名称
- [ATELIER_CITY] — 工坊所在城市（默认：“Brescia, Northern Italy”）。虚构的欧洲或手工艺城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Carved by hand from thirty-year Alpine spruce.”）。6-10 个词的富有诗意的工艺展示标题
- [COMMISSION_BASE] — 定制起价（默认：“€14,500”）。定制乐器委托制作的起价
- [ATELIER_EMAIL] — 工坊咨询邮箱（默认：“bench@bottegabellini.example”）。虚构的工坊咨询邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/bespoke-acoustic-luthier-atelier（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bespoke-acoustic-luthier-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
