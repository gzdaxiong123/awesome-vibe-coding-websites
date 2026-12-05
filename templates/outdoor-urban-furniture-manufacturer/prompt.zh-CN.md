> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 户外城市家具制造商

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的建筑风格 B2B 旗舰网站，[BRAND] 是一家虚构的可持续市政街道家具制造商，总部位于 [CITY]。网站以一张全出血、阳光充沛的建筑公共广场照片开场，画面中展示混凝土与木材长椅以及风化铜细节，搭配清晰的 Space Grotesk 展示字体，并可直接进入 Signature Interactive Park Planner。在 Park Planner 中，景观建筑师可选择产品模块（Architectural Timber Bench、Weathered Copper Canopy Pergola、Cast-Recycled Bike Arc、Stone Wayfinding Monolith、Modular Planter Basin），并点击或直接放置到俯视建筑 SVG 广场蓝图上（支持 Undo、Clear、Load Preset Plaza — 'Waterfront Promenade' / 'University Quad' / 'Transit Pocket Park'），同时实时规格侧边栏会计算 Total Modules、Recycled Steel & FSC Timber Mass (kg)、Embodied CO2 Saved vs Virgin Concrete (kg) 和 Estimated Project Budget——外加一键 'Export Spec Schedule (.json / Print Summary)' 和 'Attach Layout to Architect Quote'。包含可筛选的 6 产品 B2B Catalog，附尺寸蓝图与风载/荷载评级、Material Sustainability Provenance、3 个 Civic Installation Case Studies，以及持久化在 localStorage 中的 Architect Quote Request Drawer。

- 受众：景观建筑师、市政城市规划师、可持续场地家具制造商和工业建筑工作室。
- 目标：将博物馆级市政建筑摄影与真正实用的交互式俯视 Park Planner 及碳/报价估算器融合在一起。
- 基调：北欧-日本建筑权威感、触感材料诚实、清晰工程规格——零通用工业目录杂乱感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（400、500、600、700）、@fontsource/dm-sans（400、500、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有文案、变量默认值、6 个具有精确尺寸/单价/回收 CO2 节省量的建筑街道家具模块、3 个预设 Park Planner 广场布局和 3 个市政案例研究集中到 src/content.ts 中。
  - 将所有 6 张生成的建筑照片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 制造商名称（默认：“Kaldor Civic”）。虚构的建筑场地家具制造商
- [CITY] — 铸造厂与工作室所在城市（默认：“Malmo & Zurich”）。制造总部城市
- [HERO_HEADLINE] — 主视觉编辑式标题（默认：“Civic permanence cast in recycled stone, oak, and weathered copper.”）。6-11 个词的建筑风格标题
- [WARRANTY_YEARS] — 结构保修（默认：“25-Year Structural Warranty”）。市政耐久性保证
- [SPEC_EMAIL] — 建筑师规格咨询邮箱（默认：“specs@kaldorcivic.example”）。虚构的 B2B 规格咨询台邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/outdoor-urban-furniture-manufacturer（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/outdoor-urban-furniture-manufacturer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
