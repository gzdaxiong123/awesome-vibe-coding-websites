> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工打造的银质空心器皿工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的雕塑感博物馆-画廊旗舰页面，[BRAND] 是一家虚构的手工抬升（hand-raised）纯银与不列颠银（Britannia silver）空心器皿工坊，位于 [ATELIER_CITY]。页面开场进入一个冷调北日光（northern-daylight）主视觉区，以一件手工抬升缎面纯银注水壶和带盖圆柱形茶叶罐为核心，二者置于磨光火山玄武岩之上（./images/hero-silver-hollowware-vessels.webp），左侧以清爽浅色画廊留白衬托 Fraunces 展示字体、合金纯度读数，以及通往 Interactive Silver Vessel Studio 与 Collector Commission Drawer 的主要操作入口。页面依次流经：Signature Interactive Silver Alloy & Vessel Cross-Section Studio（可选择 Silver Purity 958 Britannia Silver / 925 Fine Sterling / Oxidized Patina Sterling，Vessel Profile Fluted Pouring Pitcher / Cylindrical Tea Caddy / Wide Ceremonial Bowl，以及 Planishing Finish Mirror Burnished / Fine Faceted Satin / Raw Cross-Peen Hammered，同时实时渲染一张 SVG 建筑感器皿剖面图，包含精确的壁厚 mm、起始圆片直径 mm、成品银重（克与金衡盎司）、抬升与退火工序，并将定制报价保存到滑出式 Collector Commission Drawer 中，持久化于 localStorage）、Three-Plate Permanent Collection Gallery（Museum Plinth Vessel Trio、Ceremonial Tea Caddy & Curved Scoop、Satin Planished Facets Macro）、Steel-Stake Raising & Annealing Protocol（./images/steel-stake-raising.webp 与 ./images/silversmith-hammers-bench.webp），以及 Private Gallery & Architectural Tableware Commission Band。

- 受众：当代银器工坊、博物馆工艺画廊、建筑餐具设计师，以及贵金属器物收藏者。
- 目标：颂扬单张银板手工抬升的严谨工艺、镜面抛光（planished）的光泽，以及传家贵金属的恒久性，同时将收藏者与策展人转化为定制器皿委托客户。
- 基调：明亮、雕塑感、严谨、恒久——北欧工艺博物馆与北光银匠铁砧的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/content.ts 中保留所有品牌变量、3 种银纯度合金（958 Britannia、925 Sterling、Oxidized Sterling）、3 种带有 SVG 轮廓路径的器皿剪影、壁厚规格 mm、克与金衡盎司换算表、3 种锤揲纹理、3 个系列版本以及 4 个成型阶段。
  - 将所有 6 张生成的图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 银匠工坊名称（默认：“Stake & Silver”）。虚构的当代手工锤揲银器空心器皿工作室名称
- [ATELIER_CITY] — 工坊所在城市（默认：“Sheffield & Copenhagen”）。虚构的欧洲银匠工坊城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Single silver sheets raised slowly by hammer and stake.”）。7-10 个词的雕塑感银匠工艺标题
- [VESSEL_BASE] — 起始器皿委托价（默认：“£2,400”）。手工锤揲纯银器皿的起始委托价格
- [ATELIER_EMAIL] — 画廊委托邮箱（默认：“bench@stakesilver.example”）。虚构的银匠画廊邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/hand-raised-silver-hollowware-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/hand-raised-silver-hollowware-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
