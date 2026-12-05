> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 房地产投资推介演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一份机构级 12 页 16:9 交互式网页演示文稿（PPT），面向 [PROJECT]——一个虚构的混合用途城市建筑再开发项目，由 [SPONSOR] 在 [DISTRICT] 推出。风格仿照博物馆建筑专著，采用深石灰岩炭黑（#16181A）、暖洞石（#F4F1EA）、磨光青铜（#B07D4F）与机构祖母绿回报强调色（#1E6B52）。打开后立即进入第 01 页——一幅戏剧性的全出血暮色建筑主视觉照片，搭配简洁的发行标题、关键交易亮点（目标净 IRR 18.4%、权益倍数 2.15x、42 个月期限——明确标注为“Illustrative Sample Figures”），以及低调的底部演讲者 HUD。完整键盘控制（ArrowLeft/ArrowRight/Space/Home/End）、触摸滑动、点击导航、`G` 12 页缩略图总览网格、`N` 演讲者备注抽屉（带实时演示计时器）、`F` 全屏切换，以及专用的 `@media print` CSS，每页精确渲染一张干净的 16:9 幻灯片并隐藏 HUD，以便导出清晰的 PDF。亮点是突出的交互式第 08 页（实时 IRR 与现金回报率敏感性计算器），投资者可调节退出资本化率（4.5%–6.5%）、稳定入住率（88%–98%）和年租金增长（2.0%–5.5%）滑块，并即时观察预测净 IRR、权益倍数、5 年现金流 SVG 柱状图以及基准/上行/下行情景的重新计算。

- 受众：房地产私募股权发起人、建筑开发商、家族办公室和募资团队，他们用交互式网页演示文稿取代通用的 PowerPoint 幻灯片。
- 目标：以机构级财务可信度、令人惊叹的编辑级摄影和实时交互式投资者回报敏感性模型，展示一个豪华建筑再开发项目。
- 基调：机构化、建筑感、克制、高确信度的私募配售精准度（所有指标均明确标注为示意性）。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、italic）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 12 张幻灯片的文案、变量默认值、单元组合租金明细数据、资本结构数字、时间线阶段、发起人过往业绩和演讲者备注存储在 src/content.ts 中。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，以 16:9 横向（每页一张幻灯片，break-after: page）清晰渲染所有 12 张幻灯片，并隐藏演示者控件。
  - 将所有 6 张生成的建筑照片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 发起机构名称（默认：“Meridian Crest Partners”）。虚构的房地产投资发起机构
- [PROJECT] — 物业名称（默认：“Aldergate Quarter”）。虚构的混合用途再开发项目名称
- [DISTRICT] — 城市区域（默认：“Harbor North Precinct”）。虚构的城市街区
- [OFFERING_SIZE] — 总资本化金额（默认：“$84.0M”）。示意性项目总资本化金额
- [CONTACT_EMAIL] — 投资者关系邮箱（默认：“ir@meridiancrest.example”）。虚构的投资者关系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/real-estate-investment-offering-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/real-estate-investment-offering-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
