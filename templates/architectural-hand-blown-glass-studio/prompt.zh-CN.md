> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 建筑手工吹制玻璃工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的明亮编辑式画廊旗舰体验，这是一家位于 [STUDIO_CITY] 的虚构建筑手工吹制玻璃工作室。页面开启于一个阳光充盈的画廊主视觉区，以带棱纹的威尼斯琥珀色、钴蓝色和烟橄榄色口吹器皿为锚点，在洞石基座（./images/hero-optical-glass-plinth.webp）上投下彩色焦散光斑，左侧平静的洞石留白衬托 Fraunces 展示字体、1,150°C 熔炉读数，以及通往交互式玻璃委托工作室和建筑师样品套件抽屉的主要操作入口。页面流经一个标志性交互式光学玻璃与建筑委托配置器（切换 3 种建筑形态——Fluted Atrium Pendant、Ribbed Monolith Vessel、Modular Daylight Screen——选择 4 种光学玻璃色调——Venetian Honey Amber、Lagoon Cobalt、Smoked Olive、Seeded Crystal——并选择表面处理 Optic Ribbed / Acid-Etched Satin / Cold-Worked Bevel，同时观看清晰的实时折射 SVG 建筑玻璃立面与焦散预览，重绘棱纹光学效果、悬挂下垂高度、退火周期小时数、预估件重 kg，以及保存至滑出式委托档案抽屉并持久化于 localStorage 的委托报价）、一个三板块热工坊与空间专著（Atrium Fluted Pendant Installation、1,150°C Furnace Molten Gather、Kiln-Cast Frosted Daylight Partition）、一个光学玻璃棒色彩库与冷加工工作室板块（./images/optical-cane-library.webp 和 ./images/cold-working-bevel.webp），以及一个私人画廊观览与建筑师咨询横幅。

- 受众：建筑玻璃工作室、定制照明工坊、画廊级工艺品牌，以及委托雕塑玻璃的酒店/室内建筑师。
- 目标：传达宁静的光学明亮感、熔炉熔融的真实感与建筑规格的严谨性，同时将建筑师和收藏家转化为已配置的样品套件与委托档案。
- 基调：明亮、画廊般宁静、元素感、精致——穆拉诺光学工艺遇上北欧建筑日光。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 种建筑玻璃形态、4 种带十六进制/折射率的光学色调、3 种表面处理、4 个从烧制到退火的阶段，以及 3 个已实现的装置保留在 src/content.ts 中。
  - 将所有 6 张生成的摄影图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 玻璃工作室名称（默认："Vetro & Ljus"）。虚构的威尼斯-北欧建筑玻璃工作室名称
- [STUDIO_CITY] — 工作室所在地（默认："Venice & Copenhagen"）。虚构的热工车间与画廊城市
- [HERO_HEADLINE] — 主视觉标题（默认："Daylight held in mouth-blown architectural glass."）。6-9 个词的富有诗意的建筑标题
- [COMMISSION_BASE] — 起始版次价格（默认："€4,800"）。起始画廊版次或吊灯委托价格
- [STUDIO_EMAIL] — 画廊咨询邮箱（默认："atelier@vetroljus.example"）。虚构的画廊邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/architectural-hand-blown-glass-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/architectural-hand-blown-glass-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
