> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 精细纸张与活版印刷装订工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的档案式编辑旗舰网站——这是一家虚构的植物棉破布纸造纸厂、铸铁活版印刷工坊与手工装订专著装订坊，位于 [PRESS_CITY]。网站以静谧的斜射光英雄区开场，展示厚实的手工毛边棉纸、亚麻专著，以及置于浅色橡木上的朱砂印章石（./images/hero-deckle-cotton-folio.webp），并以平静的未漂白亚麻色留白衬托 Fraunces 展示字体、棉破布档案指标，以及通往交互式版本配置器与样品色卡抽屉的主要操作。随后进入标志性的交互式纸张库存与活版印刷版本配置器（切换 3 种纸厂库存——600gsm 纯棉破布纸、240gsm 半透明楮皮桑皮纸、420gsm 亚麻毛边纸——选择 3 种压印工艺——420µm 深盲压凹、双色炭黑与朱砂、加热黄铜烫印——并选择 3 种装订针法——外露亚麻锁线装、四孔订装、档案式翻盖函套——外加 25 / 100 / 250 册的版本印量，同时观看清晰的触感式 SVG 对开页与压凹深度蓝图实时更新纸张纹理、毛边轮廓、以微米计的咬合深度、中性 pH 7.4 档案级耐久性、印刷机调试小时数，以及版本报价，并保存到滑入式色卡与印刷档案抽屉中，持久化于 localStorage）、三版印刷与装订档案（600gsm 盲压凹浮雕微距、铸铁压板活版印刷、外露锁线亚麻书脊）、纸厂到装订坊的工艺过程（搭配黄铜字匣（./images/brass-type-case.webp）与木质纸张晾晒阁楼（./images/paper-drying-loft.webp）），以及样品色卡对开页与专著委托横幅。

- 受众：艺术印刷师、定制文具与专著出版商、建筑专著工作室、书籍装订师，以及委托制作触感印刷宣传品的奢华酒店品牌。
- 目标：唤起活版印刷与手工书籍装订的物理重量、棉纤维纹理与节奏性的静谧，同时将出版商与设计师转化为配置印刷量与样品对开页请求的客户。
- 语调：触感、档案式、静谧、书法般精准——京都和纸纸厂遇上意大利棉破布印刷坊。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 种纸张（含 gsm/pH/厚度规格）、3 种压印工艺（含微米咬合深度）、3 种手工装订针法、3 款精选典藏版本，以及 4 个从造纸厂到装订厂的阶段保留在 src/content.ts 中。
  - 将全部 6 张生成的图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 造纸厂与装订工坊名称（默认：“Karta & Platen”）。虚构的棉纸造纸厂与活版装订工坊名称
- [PRESS_CITY] — 印刷工坊所在城市（默认：“Kyoto & Bologna”）。虚构的造纸厂与印刷工坊所在城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Hand-pulled cotton rag pressed with enduring iron relief.”）。6-10 个词、富有触感的编辑风格标题
- [EDITION_BASE] — 起始版次价格（默认：“€1,450”）。25 册定制专著或请柬版次的起始价格
- [PRESS_EMAIL] — 装订咨询邮箱（默认：“colophon@kartaplaten.example”）。虚构的印刷工坊邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/fine-paper-letterpress-bindery（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/fine-paper-letterpress-bindery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
