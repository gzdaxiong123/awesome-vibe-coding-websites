> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 编辑杂志风格提案演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份视觉表现力强的 12 页创意活动与品牌叙事演示文稿，由 [STUDIO_NAME] 为 [CLIENT_BRAND] 提案（'[CAMPAIGN_TITLE]'、'[SEASON_ISSUE]'、媒体与制作预算 '[TOTAL_BUDGET]'），风格仿照独立印刷杂志。包含 6 张风格统一的摄影棚编辑摄影作品，分布于非对称全出血跨页（同一视图内绝不重复使用同一张照片），超大号衬线展示字体，一个可实时切换的 Concept A vs Concept B 创意方向切换页，色彩与字体情绪板，媒体投放时间线，交互式预算分配明细以及结尾致谢。支持 Arrow/Space/滑动导航、G 概览网格、N 演讲者备注 + 计时器、F 全屏以及 @media print PDF。

- 受众：品牌总监、创意机构、艺术指导以及营销负责人，用于提案整合品牌活动与创意方向。
- 目标：以独立印刷专著的触感质感呈现创意作品，同时在浏览器中提供实时交互式的方向对比。
- 基调：编辑感、文化锐度、艺术指导、自信而克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400、400 italic）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将 Assets 中列出的全部 6 张风格统一的影棚编辑摄影图下载到 public/assets/，并通过相对路径 ./assets/<file> 引用（运行时零外部热链）。
  - 将所有 12 个跨页、Concept A 与 Concept B 创意方向数据集、媒体投放日历、预算层级和演讲者备注存储在 src/content.ts 中；包含一个横向 16:9 的 @media print 样式表。

## 变量
- [STUDIO_NAME] — 创意工作室名称（默认："Atelier Marceau"）。虚构品牌与艺术指导工作室
- [CLIENT_BRAND] — 客户品牌名称（默认："Solis Objects"）。虚构的设计/植物香氛客户
- [CAMPAIGN_TITLE] — 活动主标题（默认："Light Leaves A Signature"）。编辑式活动标题
- [SEASON_ISSUE] — 期号 / 季节刊号（默认："Autumn Monograph · Vol. 09"）。杂志风格的连续期号代码
- [TOTAL_BUDGET] — 活动预算数字（默认："$360,000"）。整合营销活动总预算
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/editorial-magazine-pitch-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/editorial-magazine-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
