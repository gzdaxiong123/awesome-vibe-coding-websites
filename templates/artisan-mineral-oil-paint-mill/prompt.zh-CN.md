> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Artisan Mineral Oil Paint Mill

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的明亮纯艺术颜料商旗舰页面，[BRAND] 是一家虚构的石磨天然矿物油画颜料磨坊，位于 [MILL_CITY]。页面展开为阳光洒落的卡拉拉大理石主视觉区，以鲜艳的手磨青金石群青、孔雀石绿和朱砂红颜料堆为核心，旁边摆放透明玻璃研磨杵和光泽的研磨群青漩涡（./images/hero-mineral-pigments-muller.webp），左侧以宁静的大理石与亚麻留白衬托 Fraunces 展示字体、颜料负载指标，以及通往交互式颜料釉层与干燥工作室和画家颜料盒抽屉的主要操作。页面依次流经标志性交互式颜料耐光性、不透明度与干燥工作室（选择天然矿物颜料正品青金石群青 PB29 / 天然孔雀石 PG39 / 朱砂朱红 PR106 / 塞浦路斯生赭 PBr7 / 罗马黄赭 PY43，干燥油粘合剂冷压波罗的海亚麻籽油 / 浅色核桃油 / 罂粟籽釉油，以及膜面模式不透明厚涂 / 半透明釉染 / 薄纱罩染，同时在调色亚麻布上实时渲染 SVG 光学釉层叠色样和氧化触干曲线（以天计）、ASTM I 级永久性评级、颜料与油比例 %、颗粒微米研磨度，以及 40ml 手工灌装管价格，并保存到滑入式画家颜料盒抽屉中，持久化于 localStorage）、三幅档案级颜料商画廊（无标签拉丝铝管与原始矿物矿石、上油核桃木釉染调色板与猪鬃画笔、原始绷装比利时肖像亚麻工作室）、斑岩研磨与冷压油调温规程（./images/porphyry-slab-linseed-oils.webp 和 ./images/lapis-impasto-macro.webp），以及定制批次研磨与工作室用品询价带。

- 受众：纯艺术天然颜料磨坊、博物馆保护供应商、当代油画家和档案级艺术材料工作室。
- 目标：彰显纯净单一矿物色度、零填充石磨工艺和数百年档案级永久性，同时将画家和保护人员转化为配置好的工作室颜料盒和定制批次。
- 语调：色彩丰富、触感鲜明、学术严谨、明亮通透——十七世纪荷兰颜料商工作台与现代纯艺术专著相遇。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、5 种天然矿物颜料及其 ASTM/Colour-Index 代码、hex 色块、不透明度值和干燥天数曲线、3 种冷压干燥油、3 种涂膜应用模式、3 种颜料商版本和 4 个石磨研磨阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的摄影图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 颜料磨坊名称（默认：“Porphyry & Lapis”）。虚构的精细艺术矿物油画颜料磨坊名称
- [MILL_CITY] — 磨坊所在城市（默认：“Haarlem & Antwerp”）。虚构的低地国家调色师工坊城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Crushed mineral stone mulled slowly in cold-pressed linseed.”）。7-10 个词的明亮精细艺术颜料标题
- [TUBE_BASE] — 40ml 管装起始价格（默认：“€34”）。手工灌装的 40ml 矿物土色油画颜料管起始价格
- [MILL_EMAIL] — 调色师工作室邮箱（默认：“mill@porphyrylapis.example”）。虚构的精细艺术颜料磨坊邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/artisan-mineral-oil-paint-mill（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisan-mineral-oil-paint-mill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
