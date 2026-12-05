> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工锻造厨刀工坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的感官型直面消费者锻造旗舰网站，[BRAND] 是一家虚构的日式-北欧刀匠工作室，位于 [FORGE_CITY]，锻造小批量大马士革折叠钢厨师刀。网站以戏剧性的全出血低调主视觉开场，主视觉锚定于一张湿板岩大马士革厨师刀微距摄影（./images/hero-damascus-knife.webp），左侧留有平静的黑曜石空间，用于 Fraunces 展示字体、钢合金与洛氏硬度读数，以及通往 Blade Geometry Inspector 和 Forged Collection 的主要路径。网站流经一个标志性交互式刀身几何与刃口横截面检查器（在 5 种刀型轮廓之间切换——210mm Gyuto、175mm K-Tip Bunka、165mm Vegetable Nakiri、240mm Slicing Sujihiki、130mm Precision Petty——观看清晰的 SVG 刀身横截面刃口示意图与从刀背到刃口的锥度动态变形，同时显示洛氏 HRC 仪表、刃角角度、平衡点 mm、刀身重量 g 与烹饪任务适配度）、一个精选五刀锻造系列（每张卡片让访客挑选其八角形刀柄木材——Charred Hinoki、Smoked Walnut、Ancient Bog Oak——并直接加入一个滑入式 Atelier Bag Drawer，该抽屉持久化于 localStorage，带实时数量与小计）、一个三阶段锻造与冶金跨页（Coal-Fired Forge Welding、67-Layer Etched Steel Grain、Ceramic Whetstone Honing Ritual），以及一个批次锻造台账 + 终身重新开刃邮寄协议。

- 受众：独立烹饪刀匠、手工大马士革刀工坊、特色日式厨具精品店，以及奢华烹饪工艺店面。
- 目标：通过博物馆级深板岩摄影与交互式冶金刃口探索器，让严肃的厨师与收藏家感受到平衡、钢铁工艺与锻造纪律。
- 基调：严谨、锻造感、锋利洁净、触感十足——京都磨刀石的静谧遇上北欧钢铁工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、5 组刀身几何数据集（斜面角度、HRC、刀背锥度 mm、平衡点 mm、重量 g）、5 个锻造系列 SKU（含 3 种手柄木材选项）、3 个锻造工艺阶段以及磨刀石目数保养步骤保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 刀匠工坊名称（默认：“Kurokawa & Nord”）。虚构的手工锻造厨刀工作室名称
- [FORGE_CITY] — 锻造城市（默认：“Takefu & Malmö”）。虚构的锻造地点
- [HERO_HEADLINE] — 主视觉标题（默认：“Sixty-seven folded layers quenched for a lifetime edge.”）。6-10 个词的简洁刀匠标题
- [FLAGSHIP_PRICE] — 210mm 牛刀零售价（默认：“$420”）。旗舰主厨刀零售价
- [FORGE_EMAIL] — 工坊联系邮箱（默认：“forge@kurokawanord.example”）。虚构的工坊客户邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/hand-forged-culinary-knife-atelier（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/hand-forged-culinary-knife-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
