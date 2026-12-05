> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制钢架自行车车架制造商

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的精密自行车工艺旗舰之作——[BRAND] 是一家虚构的定制手工铜钎焊钢架自行车制造商，位于 [ATELIER_CITY]。页面以黎明阿尔卑斯风格的杂志式主视觉开场：一辆英国赛车绿（British-racing-green）定制钢架砾石自行车，配棕褐色胎壁轮胎，停靠在雾气缭绕的山壁旁（./images/hero-steel-gravel-alpine.webp），左侧以平静的雾霭石板色（misty-slate）留白构图，衬托 Fraunces 展示字体、黄铜钎焊缝冶金参数读数，以及通往交互式车架几何蓝图与制造档期档案抽屉的主要操作入口。页面依次呈现：标志性交互式骑手几何蓝图与珐琅工坊配置器（滑动骑手身高 160–196 cm，选择骑行类型 All-Road Randonneur / Alpine Gravel / Ultralight Road，选择管材组 Air-Hardened 853 / Double-Butted Spirit / Seamless Stainless XCr，并选择湿珐琅涂装 Racing Pine / Ochre Clay / Alpine Slate / Raw Clear-Coat，同时观看清晰的参数化 SVG 自行车车架与前叉几何蓝图动态调整车架三角比例、漆色、轮胎间隙轮廓、精确 Stack mm、Reach mm、头管角度 °、前叉偏移量（Fork Trail）mm、目标裸架重量 g，并将配置定金保存到滑出式制造档案抽屉，持久化于 localStorage）、三板工艺与成品整车展示（手工锉削黄铜钎焊缝微距、精密车架校准夹具、手工缝制皮革与银色操控组件）、珐琅漆工坊与 fitting 室板块（./images/enamel-paint-tubes.webp 与 ./images/fit-atelier-showroom.webp），含 4 阶段“从焊枪到珐琅”生产流程，以及 Fit Studio 预约与制造队列横幅。

- 受众：定制自行车车架制造商、定制骑行工坊、手工艺运动器材工坊，以及手工制造工业设计机构。
- 目标：融合精密钢铁冶金、人体工学 fitting 权威与阿尔卑斯骑行浪漫，将骑手转化为已保存的几何蓝图与 fit-studio 预约。
- 语调：机械诗意、严谨、阿尔卑斯清冽、触感鲜明——焊枪钎焊的工坊工艺与隽永的欧洲骑行专著相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/content.ts 中保留所有品牌变量、3 个循环学科及其基础几何公式（stack、reach、HTA、trail、clearance）、3 套钢管组、4 种湿搪瓷漆涂装、3 个委托定制车架，以及 4 个从焊枪到喷漆的阶段。
  - 将所有 6 张生成的摄影图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 车架制造商工作室名称（默认：“Brazed & Pine”）。虚构的定制钢制自行车车架制造商名称
- [ATELIER_CITY] — 工坊所在城市（默认：“Portland & Bergamo”）。虚构的车架制造商工坊城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Fillet-brazed steel bicycles mitered to one rider alone.”）。6-10 个词、富有感染力的自行车手工艺标题
- [FRAMESET_BASE] — 定制车架组起价（默认：“$4,400”）。定制车架组定金或起价
- [STUDIO_EMAIL] — 工坊咨询邮箱（默认：“bench@brazedpine.example”）。虚构的车架制造商邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/bespoke-steel-bicycle-framebuilder（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bespoke-steel-bicycle-framebuilder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
