> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 匠人漆艺钢笔工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的精致日式漆艺书写工具旗舰页面，[BRAND] 是一家虚构的手工车削硬橡胶与 urushi 漆艺钢笔工坊，位于 [ATELIER_CITY]。页面展开为宁静的日光原色亚麻主视觉区，主体是一支未盖笔帽、无笔夹的 aka-tamenuri urushi 漆艺钢笔，配以闪耀的 18k 金笔尖（./images/hero-urushi-fountain-pen.webp），左侧以平静的浅色负空间衬托 Cormorant Garamond 展示字体、漆层指标，以及通往 Interactive Nib Grind Studio 和 Collector Pen Dossier Drawer 的主要操作入口。页面依次流经 Signature Interactive Nib Grind & Urushi Layer Studio（可选择 Nib Grind Extra-Fine 0.25mm / Medium-Fine 0.40mm / Architect 0.30x0.85mm / Cursive Italic 0.80x0.28mm，Urushi Finish Aka-Tamenuri Cinnabar / Kuro-Roiro Obsidian / Ao-Tamenuri Indigo，以及 Ink Flow Tuning Dry Crisp / Balanced / Wet Expressive，同时实时渲染 SVG 笔尖触纸示意图与下笔对比横笔的书法样张、涂层数、干笔杆重量克数、muro 固化周数，并将定制委托报价保存到滑入式 Collector Pen Dossier Drawer 中，持久化于 localStorage）、Three-Plate Lacquer & Presentation Editions Gallery（Muro Curing Barrels、Dovetailed Paulownia Presentation Box、Quiet Architectural Writing Desk）、Ebonite Turning & Muro Curing Craft Protocol（./images/lacquer-spatulas-bench.webp 和 ./images/gold-nib-tines-macro.webp），以及 Private Nib-Tuning & Commission Inquiry Band。

- 受众：定制钢笔工坊、日本 urushi 漆艺工作室、笔尖大师（nib meister）与传家文具品牌。
- 目标：彰显多层 tamenuri urushi 漆艺的深邃、温暖硬橡胶的平衡感与手工研磨 18k 金笔尖的响应性，同时将书写者与收藏者转化为个性化笔尖调校定制客户。
- 基调：沉思、精准、明亮、恒久——京都 muro 固化工作台与触感建筑书写工艺的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、4 个手工研磨笔尖配置（含精确的垂直/水平 mm 比例）、3 个漆艺配方（含涂层数和半透明度色调）、3 个墨水流量校准、3 个签名版和 4 个工坊工艺阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 漆笔工坊名称（默认：“Kuro & Urushi”）。虚构的日式灵感漆艺钢笔工坊名称
- [ATELIER_CITY] — 工坊所在城市（默认：“Kanazawa & Kyoto”）。虚构的日本漆艺工艺城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Twelve coats of living urushi over hand-turned ebonite.”）。7-10 个词的精致书写工艺标题
- [PEN_BASE] — 钢笔起订价（默认：“¥138,000”）。手工车削漆艺钢笔起售价
- [ATELIER_EMAIL] — 定制咨询邮箱（默认：“muro@kurourushi.example”）。虚构的漆艺工坊邮箱
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/artisan-urushi-fountain-pen-atelier （默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisan-urushi-fountain-pen-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
