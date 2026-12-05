> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 建筑石材采石场工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的气势恢宏的建筑展示页面，[BRAND] 是位于 [QUARRY_REGION] 的虚构天然石材采石场与建筑板材工坊。页面开场即呈现一幅令人惊叹的全幅建筑主视觉，以阶梯式大理石山体采石场悬崖照片（./images/hero-quarry-monolith.webp）为核心，左侧以平静的玄武岩阴影构图，衬托 Cormorant/Fraunces 展示字体、采石场海拔坐标，以及通往 Surface Finish Comparator 和 Trade Sample Crate 的主要路径。页面依次展开：标志性交互式表面处理与掠射光比较器（可从 4 种触感饰面中选择——Velvet Honed、Bush-Hammered Relief、Thermal Flamed、Leather-Brushed——并拖动实时掠射太阳角度滑块，从 15° 低斜角到 75° 顶光，动态改变阴影浮雕对比度、镜面反射说明、DIN 防滑等级、孔隙率 %，以及推荐的室内/室外用途，并配以微距纹理摄影）、可筛选的整块荒料与板材库（Marble、Travertine、Volcanic Basalt、Green Serpentine——每块板材显示荒料 ID、最大板材尺寸 cm、标准厚度 mm、采石场纹理剖面，以及“Add 15×15cm Cut to Sample Crate”，与持久化在 localStorage 中的滑出式 Trade Sample Crate Drawer 同步）、三联幅建筑实现画廊（Bookmatched Slab Hall、Cantilevered Travertine Stair、Monolithic Carved Basalt Basin），以及负责任的开采与水循环切割台账，并搭配展厅预约功能。

- 受众：建筑石材采石场、定制大理石与洞石供应商、室内建筑师、雕塑家具设计师，以及奢华建筑材料展厅。
- 目标：传递恢宏的宁静感与博物馆级的材料权威，同时让建筑师能够轻松评估石材饰面并组装精心策划的实物样品箱。
- 基调：巨石般厚重、宁静、地质感、技术精确——瑞士建筑专著遇上维罗纳石料场。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、4 个石材表面技术档案、跨 4 个石材家族的 6 块采石场荒料板材、3 个建筑项目案例板以及开采遥测数据存储在 src/content.ts 中。
  - 将所有 6 张生成的摄影图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 石材采石场工作室名称（默认：“Cava Nordica”）。虚构的建筑石材采石场与板材工作室名称
- [QUARRY_REGION] — 采石场地区（默认：“Apuan Foothills & Verona”）。虚构的采石场地区或石材产区
- [HERO_HEADLINE] — 主视觉标题（默认：“Monolithic architectural stone cut straight from the mountain.”）。6-10 个词的建筑展示标题
- [CRATE_LEAD_TIME] — 样品箱发货时间（默认：“48-Hr Trade Dispatch”）。建筑师样品箱运输交付周期
- [STUDIO_EMAIL] — 贸易展厅邮箱（默认：“slabs@cavanordica.example”）。虚构的贸易建筑师咨询邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/architectural-stone-quarry-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/architectural-stone-quarry-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
