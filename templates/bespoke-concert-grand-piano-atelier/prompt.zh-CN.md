> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制音乐会三角钢琴工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的明亮欧式音乐厅工坊旗舰页面，[BRAND] 是一家虚构的手工制作高山云杉音乐会三角钢琴工坊，位于 [ATELIER_CITY]。页面展开为一个阳光洒落的石灰灰泥演奏厅主视觉区，核心是一架无品牌标识的缎面乌木音乐会三角钢琴，琴盖抬起，露出金色铸青铜竖琴架与浅色云杉音板（./images/hero-concert-grand-piano.webp），左侧留出平静的浅色负空间，用于呈现 Cormorant Garamond 展示字体、琴弦张力读数，以及通往交互式和声泛音工作室与乐器档案抽屉的主要操作入口。页面依次流经：标志性交互式和声泛音与触重工作室（可选择钢琴长度 188cm Salon / 225cm Chamber / 278cm Concert Grand，音板木材 Val di Fiemme Alpine Spruce / Bavarian High-Altitude Spruce，以及琴槌整音 Warm Lyric / Balanced Recital / Brilliant Symphonic，同时绘制跨越第 1–8 分音的实时 SVG 和声泛音衰减曲线，并展示琴弦张力吨数、琴键下重量克数 48g–54g、音板拱高 mm，以及定制委托报价，保存至滑入式乐器档案抽屉并持久化于 localStorage）、三钢板声学与工艺画廊（铜缠低音琴弦与青铜竖琴架微距、初剪美利奴羊毛琴槌击弦机、阳光洒落的室内乐演奏阁楼）、高山云杉音板与整音工作台规程（./images/alpine-spruce-soundboard.webp 与 ./images/voicing-tools-bench.webp），以及私人演奏室试奏与甄选咨询带。

- 受众：定制音乐会三角钢琴工坊、演奏厅声学总监、音乐学院钢琴家，以及建筑声学工作室。
- 目标：彰显高海拔高山云杉的共鸣、手工整音的微妙，以及可传世的琴框工艺，同时将钢琴家与音乐厅转化为私人试奏预约和定制乐器委托。
- 基调：共鸣、建筑感、沉思、精确——维也纳演奏阁楼与高山木材声学的相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/content.ts 中保留所有品牌变量、3 个三角钢琴型号（188/225/278 cm）及其谐波衰减曲线、2 个高山云杉音板、3 个音色配置、3 个声学展示板以及 4 个钢琴制作阶段。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 钢琴工坊名称（默认："Klang & Fichte"）。虚构的欧洲音乐会三角钢琴制造商名称
- [ATELIER_CITY] — 工坊所在城市（默认："Graz & Innsbruck"）。虚构的阿尔卑斯欧洲钢琴制造城市
- [HERO_HEADLINE] — 主视觉标题（默认："High-altitude spruce voiced by hand for living resonance."）。7-10 个词的富有诗意的声学工艺标题
- [PIANO_BASE] — 沙龙三角钢琴起售价（默认："€118,000"）。188cm 手工打造沙龙三角钢琴的起售定制价格
- [ATELIER_EMAIL] — 演奏厅邮箱（默认："audition@klangfichte.example"）。虚构的钢琴工坊试奏邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/bespoke-concert-grand-piano-atelier（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bespoke-concert-grand-piano-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
