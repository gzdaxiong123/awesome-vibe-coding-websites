> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工打结建筑地毯工坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的静谧建筑织物旗舰店，这是一家虚构的手工打结西藏羊毛与生丝地毯织造工坊，位于 [STUDIO_CITIES]。进入后是一个阳光充沛的粗野主义画廊式主视觉区，以一块采用原色本白与石板靛蓝的纪念性雕塑浮雕羊毛地毯（./images/hero-sculptural-wool-rug.webp）为核心，左侧以平静无杂的石膏留白衬托 Fraunces 展示字体、结密度规格，以及通往 Interactive Loom & Acoustic Studio 和 Architect Swatch Box Drawer 的主要操作入口。随后流经 Signature Interactive Loom Knot-Density & Acoustic Pile Studio（可选择 Knot Density 100 / 150 / 200 KPSI、Fiber Blend 100% Highland Wool / 70% Wool + 30% Raw Mulberry Silk / Undyed Raw Boucle、Relief Profile Flat Loop / Sculpted High-Low Cut / Cathedral Rib，以及 Custom Room Size 200x300 / 250x350 / 300x400 cm，同时实时渲染 SVG 绒头高度浮雕剖面与房间吸声 NRC 曲线、手工打结总数量、织机周数，并将批发价保存到滑出式 Architect Swatch Box Drawer 中，持久化于 localStorage）、一个 Three-Plate Architectural Editions Gallery（Wool & Raw Silk Pile Relief、Botanical Dye Skein Library、Sunlit Architectural Salon Installation）、一个 Cedar Loom & Hand-Carving Craft Protocol（./images/upright-timber-loom.webp 和 ./images/carving-shears-swatches.webp），详述 4 阶段织造周期，以及一个 Trade Specification & Custom Loom Inquiry Band。

- 受众：建筑织物公司、定制手工打结地毯工坊、室内建筑工作室，以及收藏级工艺画廊。
- 目标：展示手工打结绒头建筑、植物染料持久性与房间声学性能，同时将建筑师和收藏家转化为定制织机委托与色板盒请求。
- 基调：静谧、触感、建筑感、阳光充沛——西藏织机工艺与欧洲画廊极简主义相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 个结密度层级、3 种具有声学 NRC 频率曲线的纤维混纺、3 个浮雕轮廓、3 个房间尺寸、3 个核心建筑版本和 4 个编织阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的 photograph 下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 织造工坊名称（默认：“Loom & Basalt”）。虚构的建筑手工打结地毯工坊名称
- [STUDIO_CITIES] — 工作室与织机所在城市（默认：“Zurich & Patan”）。虚构的建筑展厅与织造工坊城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Architecture underfoot, knotted by hand in highland wool.”）。7-10 个词的静谧建筑纺织品标题
- [RUG_BASE] — 起始版本价格（默认：“€4,200”）。200x300cm 手工打结版本的起始价格
- [STUDIO_EMAIL] — 行业规格咨询邮箱（默认：“trade@loombasalt.example”）。虚构的建筑行业邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/hand-knotted-architectural-rug-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/hand-knotted-architectural-rug-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
