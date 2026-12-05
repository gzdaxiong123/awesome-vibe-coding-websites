> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Island Gin 酿酒厂网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个氛围浓郁的品牌旗舰网站，[BRAND] 是一家虚构的沿海植物金酒酿酒厂，位于 [ISLAND]。网站直接以一张令人惊叹的全幅编辑风格酿酒厂照片开场（绝不被侵入式的年龄验证弹窗遮挡——取而代之的是一条精致顶栏，展示 21+ / Responsible Enjoyment 徽章与切换开关），配以超大号编辑风格衬线字体、核心酒款快速跳转，以及通往标志性 Interactive Copper Still Botanical Blend Lab 的直接链接。在 Blend Lab 内，访客可将 6 种沿海植物（Wild Juniper、Sugar Kelp、Moorland Heather、Seville Citrus Peel、Pink Peppercorn、Coastal Angelica）添加或拖拽进一个精细绘制的动画 SVG 铜制壶式蒸馏器中——实时改变升腾蒸汽的颜色、重新计算 5 轴 SVG Flavor Radar Wheel（Citrus、Salinity、Floral、Spice、Pine）、为其定制批次命名，并导出/打印一张专属药剂瓶标签卡片。网站还包含 3 Core Expressions 画廊（含单瓶摄影）、Seasonal Tide-Harvest Release Calendar、4 Crafted Cocktail Serves（可切换装饰/比例视图），以及一个持久化于 localStorage 的 Tasting Room Tour Booking 预约器。

- 受众：精酿烈酒酿酒厂、手工饮品创始人、奢华酒店品牌，以及寻求高工艺编辑风格叙事的烹饪工作室。
- 目标：将氛围感奢华编辑摄影与令人难忘的互动 Botanical Blend Lab 相融合，让访客持续探索并预约酿酒厂参观。
- 基调：诗意、扎根大地、沿海工艺、触觉般的感官精准——零酒精陈词滥调，零通用电商噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、600、italic）、@fontsource/plus-jakarta-sans（400、500、600、700）以及 @fontsource/jetbrains-mono（400、500）。
  - 将所有文案、变量默认值、3 个核心表达、6 种植物及其 5 轴风味向量、4 个季节潮汐发布、4 款鸡尾酒出品以及游览时段存储在 src/content.ts 中。
  - 将全部 6 张生成的编辑风格照片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 酒厂名称（默认：“Saltwick & Moor”）。虚构的手工酒厂名称
- [ISLAND] — 沿海岛屿位置（默认：“Cairnhead Isle”）。虚构的沿海岛屿或半岛
- [HERO_HEADLINE] — 主视觉编辑式标题（默认：“Distilled between Atlantic salt and wild heather.”）。6-10 个词的诗意标题
- [FOUNDER_STILL] — 铜制蒸馏器名称（默认：“Copper Still No. 02 — 450L Direct-Fire”）。标志性铜制蒸馏器命名
- [CONTACT_EMAIL] — 品鉴室邮箱（默认：“stillhouse@saltwickmoor.example”）。虚构的接待联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/island-gin-distillery-website（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/island-gin-distillery-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
