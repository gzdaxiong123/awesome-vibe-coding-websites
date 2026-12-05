> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 传承盆景与苔藓温室（Heritage Bonsai & Moss Conservatory）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的静谧建筑盆景温室旗舰项目，[BRAND] 是一家虚构的桧木苗圃与活苔藓画廊，位于 [CONSERVATORY_REGION]。页面展开为薄雾笼罩的温室主视觉区，核心是一株古老的造型日本黑松，植于无釉深色常滑烧陶盆中，置于浇筑混凝土之上（./images/hero-black-pine-bonsai.webp），左侧以平静的浅色石灰灰泥留白衬托 Cormorant Garamond 展示字体、标本培育读数，以及通往交互式季节养护规划器和标本档案抽屉的主要操作入口。页面流经一个标志性的交互式季节微气候与盆景养护规划器（可选择树种：日本黑松 / 桧木 / 日本山枫 / 真柏，摆放气候：温带户外庭院 / 明亮高山露台 / 避风冬季冷框，以及火山基质：纯烧制赤玉土 / 赤玉土 + 浮石排水混合 / 酸性鹿沼土混合，同时渲染实时 SVG 四季活力、浇水与修剪节奏图表，覆盖春/夏/秋/冬、每日日照时数目标、换盆间隔，以及标本购置或季节寄养费用，保存至滑出式标本档案抽屉并持久化于 localStorage）、一个三幅式传承标本画廊（雪松长凳常绿列、半透明秋山枫、老松根盘与天鹅绒苔藓微距）、一个栽培工具与苔藓庭院规程（./images/bonsai-shears-akadama-bench.webp 和 ./images/moss-courtyard-alcove.webp），以及一个私人温室观赏与冬季寄养咨询带。

- 受众：建筑盆景苗圃、植物温室、日本庭园工作室，以及活体雕塑收藏家。
- 目标：传达数十年园艺耐心、常滑陶瓷和谐与严谨的季节性养护，同时将收藏家转化为私人温室预约、购置与冬季寄养计划。
- 基调：静谧、建筑感、园艺精确、薄雾笼罩——京都桧木亭阁与缓慢植物学造诣的交融。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、4 个传统品种及其 4 季浇水/光照/修剪数组、3 个微气候摆放位置、3 种火山土壤基质、3 个精选标本（含冠幅 cm 与常滑烧盆规格）以及 4 个季节性栽培阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的摄影图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 盆景温室名称（默认：“Koke & Hinoki”）。虚构的建筑盆景与苔藓温室名称
- [CONSERVATORY_REGION] — 温室所在地区（默认：“Kyoto & Bainbridge”）。虚构的温带植物温室地点
- [HERO_HEADLINE] — 主视觉标题（默认：“Living mountain pines shaped slowly by season and stone.”）。7-10 个词的宁静建筑盆景标题
- [SPECIMEN_BASE] — 起始标本价格（默认：“$1,850”）。精选成熟盆景标本的起始购置价格
- [CONSERVATORY_EMAIL] — 温室预约邮箱（默认：“bench@kokehinoki.example”）。虚构的盆景温室邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/heritage-bonsai-moss-conservatory（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/heritage-bonsai-moss-conservatory?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
