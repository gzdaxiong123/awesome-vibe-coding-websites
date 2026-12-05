> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 从可可豆到巧克力精品工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的感官奢华直达消费者（DTC）店面，这是一个虚构的单产地从豆到棒的巧克力工坊，在 [STUDIO_CITY] 烘焙微批次收成。开场进入触感编辑式主视觉区，以几何调温黑巧克力碎片置于洞石上的戏剧性微距摄影为核心，搭配温暖的 Fraunces 展示字体、收成产地信息条，以及通往互动风土风味探索器与品鉴组合盒构建器的直接路径。流程贯穿标志性互动单产地风土与 SVG 风味雷达探索器（点击 5 款原创单一庄园巧克力棒——72% Esmeraldas 花香、78% Sambirano 柑橘、68% Piura 烤燕麦、84% Kilombero 烟熏李子、70% Toledo 香料无花果——观看实时 5 轴 SVG 风味雷达图在花香、柑橘、坚果、浆果与烘焙香料轴上平滑变形，同时显示烘焙时间、精炼小时数，以及直接的“Add Bar”操作）、互动式构建品鉴组合 4 支装盒构建器（选择任意 4 支巧克力棒放入可视化品鉴槽位，挑选 complimentary 礼品卡留言，将整个品鉴组合加入滑出式购物车抽屉，该抽屉持久化于 localStorage，并带实时数量与小计控件）、工艺过程与 Melanger 微距跨页，以及透明农场门收成价格账本，对比支付给合作合作社的直接贸易溢价。

- 受众：手工从豆到棒巧克力制造商、精品可可烘焙商、美食奢华食品 DTC 品牌，以及感官编辑式电商店铺。
- 目标：通过博物馆级微距食品摄影、互动风味科学与轻松顺畅的品鉴盒转化，让访客几乎能尝到单产地风土。
- 语调：感官、精致、泥土气息、深度透明——精品葡萄酒侍酒师遇上触感可可工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、5 款单一产地巧克力棒及其 5 轴风味雷达值、品鉴组合套装定价、4 个石磨工艺阶段，以及农场直供透明度账目行保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 巧克力工坊名称（默认：“Cacao & Loom”）。虚构的从豆到棒巧克力制造商名称
- [STUDIO_CITY] — 烘焙工坊城市（默认：“Portland & Oaxaca”）。虚构的巧克力工作室城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Single-estate cacao, stone-ground for seventy-two hours.”）。6-10 个词的感官展示标题
- [FLIGHT_PRICE] — 4 块品鉴套装价格（默认：“$46”）。品鉴套装盒零售价
- [ATELIER_EMAIL] — 工坊联系邮箱（默认：“tasting@cacaoloom.example”）。虚构的客户邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/bean-to-bar-chocolate-atelier（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bean-to-bar-chocolate-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
