> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工木制小艇工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的清爽北欧船厂旗舰网站。[BRAND] 是一家虚构的搭接板（clinker）工艺 Sitka 云杉与桃花心木划艇工坊，位于 [BOATYARD_FJORD]。网站开场即进入一个阳光洒落的白色松木船库主视觉区，视觉锚点是一艘架在木制支架上的纤细清漆木质搭接板小艇，背景敞开于雾气弥漫的峡湾水面（./images/hero-clinker-wooden-skiff.webp），左侧以平静的浅色木材留白，衬托 Fraunces 展示字体、船体体量规格，以及通往 Interactive Hull Lines Studio 和 Build Slot Dossier Drawer 的主要操作入口。页面依次流经：Signature Interactive Hull Lines & Hydrodynamic Drag Studio（可选择 Skiff Class 4.8m Solo Fjord Wherry / 5.4m Coastal Touring Skiff / 6.1m Tandem Expedition Shell，Planking Timber Quarter-Sawn Sitka Spruce / Western Red Cedar / Larch & Mahogany Sheer，以及 Joinery Hand-Peened Copper Clinker Rivets / Glued Lapstrake，同时实时绘制 SVG Naval Architecture Hull Sheerline & Midship Section 与 Hydrodynamic Resistance Curve，覆盖 3–6 knots、干船体重量 kg、湿表面积 sqm，并将定制委托报价保存到滑入式 Build Slot Dossier Drawer 中，持久化于 localStorage）、Three-Plate Coastal Rowing Fleet & Oar Craft Gallery（Dawn Fjord Moored Skiff、Hand-Spokeshaved Laminated Spruce Oars、Varnished Mahogany Thwart & Bronze Oarlocks）、Steam-Bending & Copper Clinker Riveting Protocol（./images/copper-clinker-rivets-macro.webp 和 ./images/boatbuilder-planes-bench.webp），以及 Boatyard Build-Slot & Sea-Trial Inquiry Band。

- 受众：传统木船建造者、海岸划艇工艺工作室、北欧海事设计机构，以及木质船体划艇爱好者。
- 目标：彰显轻如羽毛的搭接板云杉木作、手工锤打铜铆钉的恒久质感，以及静默峡湾划行的高效体验，同时将划艇爱好者转化为定制船体建造档期与海岸试航的客户。
- 语调：利落、带着咸湿海风、建筑感、经久耐看——雾气弥漫的斯堪的纳维亚船库与传统船舶设计相遇。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 个带 SVG 舷弧线路径和 3–6kt 阻力曲线的海岸划艇小艇类别、3 种船板木材、2 种紧固方法、3 个船队展示图版和 4 个造船阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 船厂名称（默认：“Strake & Rove”）。虚构的斯堪的纳维亚搭接木板划艇船厂名称
- [BOATYARD_FJORD] — 沿海船厂位置（默认：“Orust & Bergen”）。虚构的北欧沿海造船地点
- [HERO_HEADLINE] — 主视觉标题（默认：“Featherweight Sitka spruce clinched in solid copper for silent water.”）。7-10 个词的北欧木船建造标题
- [SKIFF_BASE] — 单人小艇起售价（默认：“€16,800”）。4.8m 单人搭接木板划艇起售价
- [BOATYARD_EMAIL] — 建造档期咨询邮箱（默认：“loft@strakerove.example”）。虚构的木船厂邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/hand-built-wooden-skiff-atelier（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/hand-built-wooden-skiff-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
