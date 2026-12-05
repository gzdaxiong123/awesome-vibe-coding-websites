> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工艺人手织纺织品画廊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的阳光建筑画廊旗舰网站，[BRAND] 是一家虚构的当代手织地毯与墙面挂毯品牌，位于 [GALLERY_CITY]。网站以编辑式全出血主视觉开场，核心是一张宁静的原始石灰灰泥画廊沙龙照片（./images/hero-textile-salon.webp），左侧柔和的阴影灰泥让 Fraunces 展示字体在平静的负空间上保持清晰，并配有质感溯源徽章，以及通往交互式房间尺度地毯规划器和编织版本目录的主要路径。网站贯穿一个标志性交互式 SVG 房间尺度与绒头比例规划器（可在 3 个建筑房间中选择——客厅沙龙（Living Salon）、餐厅大厅（Dining Hall）、画廊走廊（Gallery Corridor）——并切换标准织机规格 200×300cm、250×350cm、300×400cm 或 Custom Runner，同时观看一个干净的建筑 SVG 俯视平面图，在按比例缩放的橡木家具轮廓下方调整编织地毯的尺寸，并实时显示净空边距 cm、每 m² 结数、绒头高度 mm、预计织机编织周数以及精确价格计算）、一个可筛选的编织版本目录（Hand-Knotted Wool、Raw Silk Relief、Flat-Weave Kilim、Wall Tapestries——每张卡片显示纤维比例、植物染料调色板色块，以及“Add 20×20cm Yarn Swatch”，同步到持久化在 localStorage 中的滑出式 Swatch Box & Trade Inquiry Drawer）、一篇质感织机与植物染料编辑文章（Merino Tuft Macro、Natural Dye Yarn Skeins、Upright Wooden Hand-Loom、Dining Kilim Room），以及一个贸易画廊展厅预约横幅。

- 受众：当代地毯画廊、手工艺手织纺织品品牌、指定定制地毯的室内建筑师，以及奢华质感家居物件店面。
- 目标：唤起宁静的阳光、触感生羊毛的温暖与建筑般的精确，同时让室内设计师和收藏家能够轻松准确地确定地毯尺寸并订购实体纱线色卡盒。
- 基调：阳光、宁静、建筑感、触感——Cereal Magazine 室内专著与传家宝编织行会的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 个房间平面图 SVG 几何图形、4 个织机地毯尺寸（含定价和编织周数）、6 个编织纺织品版本以及 4 张植物染料溯源卡片保留在 src/content.ts 中。
  - 将所有 6 张生成的 photograph 下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 纺织画廊名称（默认："Trama & Terra"）。虚构的建筑手织地毯与纺织品画廊名称
- [GALLERY_CITY] — 画廊所在城市（默认："Copenhagen & Oaxaca"）。虚构的画廊与织造工坊所在城市
- [HERO_HEADLINE] — 主视觉标题（默认："Architectural wool and raw silk knotted strictly by hand."）。6-10 个词的静谧画廊展示标题
- [SWATCH_FEE] — 色卡套装押金（默认："$35 Credited Deposit"）。定制实物纱线色卡盒定价说明
- [GALLERY_EMAIL] — 画廊行业邮箱（默认："trade@tramaterra.example"）。虚构展厅行业邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/artisan-handwoven-textile-gallery（默认：是；删除此行即可移除）

页面与区块下的文案按默认值撰写。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisan-handwoven-textile-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
