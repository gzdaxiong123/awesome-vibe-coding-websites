> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 管理咨询战略演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份由 [BRAND] 为 [CLIENT_NAME] 编制的 12 页高管管理咨询战略演示文稿，详述跨 [INDUSTRY_SECTOR] 的 [ENGAGEMENT_TITLE]，以实现 [TARGET_UPLIFT]。包含完整的键盘/滑动导航、G 幻灯片概览网格、N 演讲者备注抽屉（带实时计时器）、F 全屏切换、清晰的 16:9 打印为 PDF 样式表，以及一个交互式 EBITDA 利润率瀑布情景桥。

- 受众：董事会成员、C 级高管、企业战略负责人以及审阅扭亏为盈或增长计划的咨询合伙人。
- 目标：在浏览器中实时呈现严谨、数据支撑的战略建议，具备交互式情景建模和零摩擦 PDF 导出。
- 基调：权威、清晰、以证据为导向、金字塔原理结构、高管就绪。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/newsreader (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）、@fontsource/newsreader（500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在由模板变量驱动的单个 src/content.ts 模块中维护所有 12 张幻灯片的标题、数据表格、瀑布图场景、演讲者备注和元数据。
  - 在 src/index.css 中包含一个全面的 @media print 样式表，使用 @page { size: 16in 9in landscape; margin: 0; }，隐藏所有界面元素/工具栏/备注，并将所有 12 张幻灯片清晰地打印为每张横向页面一张，使用 break-after: page。
  - 确保活动幻灯片在 1440x900 桌面端（16:9 舞台，零内部溢出）干净地适配视口，并在 390x844 移动端优雅地堆叠为清晰可读的卡片，零水平溢出。

## 变量
- [BRAND] — 咨询公司名称（默认：“Alder & Vance”）。虚构的战略咨询公司名称
- [CLIENT_NAME] — 客户公司名称（默认：“Northstar Home Goods”）。虚构的客户组织
- [ENGAGEMENT_TITLE] — 演示文稿标题（默认：“2027 Supply-Chain Margin & Turnaround Plan”）。董事会主演示文稿标题
- [INDUSTRY_SECTOR] — 行业板块（默认：“omnichannel specialty retail”）。行业背景
- [TARGET_UPLIFT] — 头条财务目标（默认：“+460 bps EBITDA margin (+$54.2M)”）。顶线财务影响目标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/management-consulting-strategy-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/management-consulting-strategy-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
