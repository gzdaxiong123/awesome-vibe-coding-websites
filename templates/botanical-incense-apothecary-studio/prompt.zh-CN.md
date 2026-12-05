> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 植物香薰与药草工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的感官建筑风格药剂师店面，[BRAND] 是一家虚构的植物线香与铜制蒸馏器纯露品牌，融合京都与格拉斯（Grasse）气质，位于 [STUDIO_CITY]。店面进入后呈现一个令人着迷的低调主视觉：在磨光玄武岩上，一支哑光黑炭线香锥升起一缕薄纱般的垂直白烟（./images/hero-incense-smoke.webp），左侧留出平静的火山炭负空间，用于 Fraunces 展示字体、植物萃取遥测信息，以及通往交互式香调协奏作曲器和植物限量版商店的主要路径。随后流经标志性交互式香调金字塔与焚香仪式作曲器（选择 1 个前调——柚子皮、桧木针叶、绿佛手柑——1 个中调——烟熏雪松、野生柏树、鸢尾根——和 1 个后调——陈年檀香、岩兰草根、乳香树脂——同时观看清晰的 SVG 同心大气扩散环与 3 层金字塔实时变形，并附自定义香调诗意文案、燃烧时间分钟数、最佳房间 m²，以及直接的“将自定义探索小瓶套装加入购物袋”），一个可筛选的植物限量版商店（手卷线香、铜制纯露、炭树脂锥、青铜与陶瓷香炉，使用 ./images/amber-flacons-stone.webp、./images/incense-burner-ritual.webp、./images/raw-botanical-ingredients.webp）与持久化在 localStorage 中的滑出式药剂师购物袋同步，一篇三章铜制蒸馏器与野生采集随笔（铜制蒸馏釜蒸汽蒸馏、原生植物标本馆、静谧雪松圣所），以及一个私人香氛咨询到访横幅。

- 受众：手工线香品牌、植物药剂师、天然家居香氛工作室，以及极简健康奢华店面。
- 目标：唤起冥想般的静谧、天然植物的纯净与博物馆级的视觉克制，同时将访客转化为探索套装与焚香仪式。
- 语调：冥想式、诗意、植物性、元素性——侘寂静谧遇上法国铜制蒸馏。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、9 种植物香调（3 前调、3 中调、3 后调）及其扩散半径与情绪元数据、6 款药剂产品，以及铜制蒸馏器的蒸馏产率比存储在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 药剂工作室名称（默认：“Kōro & Still”）。虚构的植物香薰与铜蒸馏器药剂店名称
- [STUDIO_CITY] — 蒸馏城市（默认：“Kyoto & Provence”）。虚构的工作室与蒸馏城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Wild cedar, charcoal, and copper-distilled mountain air.”）。6-10 个词的元素诗意标题
- [DISCOVERY_PRICE] — 探索套装价格（默认：“$54”）。植物香薰与纯露探索套装价格
- [APOTHECARY_EMAIL] — 工作室联系邮箱（默认：“sanctuary@korostill.example”）。虚构的工作室邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/botanical-incense-apothecary-studio （默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/botanical-incense-apothecary-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
