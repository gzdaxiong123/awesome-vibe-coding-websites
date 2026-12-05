> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 匠人清酒酿造所品鉴馆

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的静谧编辑式旗舰网站，[BRAND] 是一家虚构的山地清酒酿造厂与桧木品鉴馆，位于 [BREWERY_REGION]。网站开场是一个安静低调的全幅主视觉区，以湿润黑色玄武岩上的陶瓷德利酒壶与两只瓷质小杯为核心（./images/hero-sake-basalt.webp），左侧留有平静的炭化雪松负空间，用于 Fraunces 展示字体、高山水源矿物数据，以及通往精米步合探索器与桧木吧台品鉴套餐预订的直接操作入口。随后依次展开：招牌互动式精米步合（Seimaibuai）与温度搭配探索器（可在 5 个精米等级间选择——70% 木桶纯米、60% 山岳特别、50% 融雪吟酿、35% 传承大吟酿、23% 珍藏雫——并切换冷藏 8°C / 酒窖 15°C / 温燗 42°C，同时观看实时 SVG 五轴风味与香气曲线在花香吟酿香气、谷物旨味、清爽矿物酸度、丝滑干爽与悠长余韵之间变化，并配有 SVG 米粒精米截面图与搭配菜肴说明）、季节性装瓶酒窖（4 款小批量发布，标注 SMV 干爽度、酸度、酒精度 %，以及“加入品鉴选择”按钮，将选择送入通过 localStorage 持久化的滑出式品鉴预订抽屉）、三章酒藏工艺随笔（雪松木桶发酵槽、蒸制传家稻米、高山泉水取水），以及私享桧木品鉴室参观横幅。

- 受众：精酿清酒酿造厂、手工艺饮品品鉴室、传承日式料理工坊，以及酒店品牌旗舰店。
- 目标：唤起山间冬日的静谧、酿造纪律与触感陶瓷工艺，同时将挑剔的访客转化为品鉴室预订。
- 语调：安静、冬日清冽、沉思、手工艺感——建筑专著与雪寂酒藏的相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、5 个 seimaibuai 精米步合数据集、3 个饮用温度修饰项、4 个季节限定装瓶和 3 个藏元工艺章节存储在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 清酒酿造厂名称（默认："Kura Yukimi"）。虚构的山地清酒酿造厂与品鉴馆名称
- [BREWERY_REGION] — 山区（默认："Shinshu Alpine Valley"）。虚构的山地酿造产区
- [HERO_HEADLINE] — 主视觉标题（默认："Winter snowmelt fermented slowly inside century-old cedar."）。6-10 个词的富有诗意的工艺展示标题
- [FLIGHT_PRICE] — 品鉴套餐价格（默认："¥4,800"）。桧木吧台每位客人的品鉴套餐
- [KURA_EMAIL] — 品鉴室邮箱（默认："tasting@kurayukimi.example"）。虚构的酿造厂预订邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/artisan-sake-brewery-tasting-house（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisan-sake-brewery-tasting-house?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
