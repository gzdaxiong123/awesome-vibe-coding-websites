> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 单一庄园橄榄油橄榄园与磨坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的阳光地中海庄园旗舰网站——[BRAND] 是一个虚构的古老山坡橄榄园与冷压花岗岩石磨坊，位于 [ESTATE_REGION]。页面以黄金时刻的梯田山坡主视觉开场，画面由古老虬曲的银绿色橄榄树与干砌石灰岩墙构成（./images/hero-ancient-olive-grove.webp），左侧留出干净明朗的晴空负空间，用于承载 Fraunces 展示字体、680 mg/kg 多酚读数，以及通往交互式品种感官轮与采收配额抽屉的主要操作入口。整体流程依次经过：标志性交互式采收品种与多酚品鉴轮探索器（可切换 3 个单一庄园品种——十月初 Frantoio 680 mg/kg、晚秋 Picual 540 mg/kg、山地 Arbequina 390 mg/kg——切换采收窗口 First Green Press / Mid-Autumn Reserve，并选择容器规格 500ml Handmade Terracotta Cruet / 750ml UV Apothecary Glass / 3-Tin Chef Allocation，同时观看一张清晰的实时 SVG 六轴感官雷达图动态变化，呈现 Peppery Finish、Green Almond、Fresh Artichoke、Cut Grass、Tomato Leaf 与 Bitterness 各项评分，并同步显示实验室游离脂肪酸酸度 0.14%、磨坊压榨温度 20.5°C、搭配建议，以及保存至 localStorage 的滑出式 Harvest Box Drawer 中的瓶装配额）、三联盘采收与冷萃取专论（Emerald-Gold Unfiltered Pour、Hand-Thrown Terracotta UV Vessels、Fresh Hand-Picked Esparto Basket）、石制 Frantoio 磨坊与庭院品鉴桌区块（./images/limestone-stone-mill.webp 与 ./images/grove-tasting-courtyard.webp），其中包含 4-Hour Tree-to-Press Chronicle，以及橄榄园品鉴桌与配额咨询横幅。

- 受众：手工橄榄油庄园、地中海农业世家、特色食品储藏室生产商，以及餐饮酒店供应采购商。
- 目标：唤起金色石灰岩的静谧感、实验室验证的早收新鲜度与陶瓷容器的恒久质感，同时将主厨与家庭烹饪者转化为季节性采收配额客户。
- 基调：阳光温暖、质朴本源、植物学般精准、从容不迫——地中海石灰岩庭院与实验室级新鲜感的相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 个单一庄园橄榄品种及其 6 轴感官雷达值、2 个采收压榨窗口、3 种 UV 容器规格、3 个庄园梯田地块和 4 个从树到压榨阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的摄影图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 橄榄庄园名称（默认：“Pietra & Ulivo”）。虚构的地中海橄榄园和石磨坊名称
- [ESTATE_REGION] — 橄榄园地区（默认：“Val d'Orcia & Jaén”）。虚构或真实的地中海橄榄丘陵地区
- [HERO_HEADLINE] — 主视觉标题（默认：“Early green olives cold-pressed under four hours from tree.”）。7-10 个词的阳光编辑风格标题
- [CRUET_BASE] — 起始油瓶价格（默认：“€48”）。起始 500ml 编号陶土油瓶价格
- [ESTATE_EMAIL] — 庄园咨询邮箱（默认：“frantoio@pietraulivo.example”）。虚构的橄榄磨坊邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接至 https://vibefather.ai/t/single-estate-olive-oil-grove-mill（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/single-estate-olive-oil-grove-mill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
