> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 机械制表工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的博物馆级旗舰网站——这是一家位于 [VALLEY_CITY] 的虚构瑞士独立机械制表工坊，呈现 [REFERENCE_NAME]。网站以令人难忘的戏剧性微距主视觉开场，展示一枚置于深色石板上的无品牌标识、手工精修镂空时计，搭配精致衬线字体、机芯规格栏（`Cal. V-04 Manual · 96h Twin Barrel · 28 Pieces / Year`），并可即时访问 Caliber Explorer 与 Collector Allocation 弹窗。随后依次呈现标志性交互式 SVG 机芯与复杂功能探索器（定制矢量机芯图，含 4 个可点击机械热点——自由游丝摆轮、双发条盒、德国银桥板倒角、硅质擒纵轮——并配有播放/暂停 21,600 vph 擒纵滴答视觉与毫米级修饰规格）、交互式表盘与表带配置器（可在 3 种表盘饰面——黑曜石扇形、霜鲑金、镀银珐琅——与 3 款马鞍缝皮革表带之间切换，实时更新规格卡、预估配额批次，并预填持久化于 localStorage 的 Private Allocation Inquiry 弹窗）、工艺与修饰微距画廊（6 张风格统一的棚拍照片），以及钟表学专著。

- 受众：独立制表师、高级钟表工坊、奢华机械时计发布方，以及精密微工程工作室。
- 目标：传达百年一遇的机械虔诚、手工倒角修饰工艺与稀有藏家声望，而不落俗套的奢华陈词。
- 基调：虔敬、微机械般的精准、静默的日内瓦工坊权威感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 atelier 变量、4 个 caliber 机械热点、3 个 dial 和 3 个 strap 配置器选项、4 种 finishing 技术、3 篇 horological 文章以及 allocation inquiry 选项保留在 src/content.ts 中。
  - 将所有 6 张生成的 photograph 下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 制表工坊名称（默认：“Vaucher & Fils”）。虚构的独立制表坊
- [REFERENCE_NAME] — 旗舰表款型号（默认：“Ref. 04 Chronomètre”）。虚构的表款型号名称
- [HERO_HEADLINE] — 主视觉标题（默认：“Two hundred eighty hand-beveled parts, regulated to silence.”）。6-10 个词的富有诗意的钟表学标题
- [VALLEY_CITY] — 工坊所在山谷／城市（默认：“Val-de-Travers · Switzerland”）。虚构的瑞士制表小镇
- [ATELIER_EMAIL] — 藏家服务邮箱（默认：“atelier@vaucherfils.example”）。虚构的藏家配额邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/mechanical-watchmaker-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/mechanical-watchmaker-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
