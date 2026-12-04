> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# A 轮投资人路演 Deck

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份旗舰级 12 页 16:9 的 A 轮融资演示文稿，面向 [BRAND]——一家位于 [HQ_CITY] 的 [CATEGORY] 公司，当前 ARR 为 [CURRENT_ARR]，正在募集 [RAISE_AMOUNT]。采用黑曜石（obsidian）、暖象牙白（warm ivory）与拉丝金（brushed gold）的编辑式风格，包含可实时点击的架构分层、SVG 队列留存曲线、一个可交互的 3 年 ARR 与资金跑道预测滑块页、完整的键盘/滑动控制、G 缩略图网格、N 演讲者备注（带实时计时器）、F 全屏，以及干净的每页 1 页横向 PDF 打印。

- 受众：A 轮风险投资合伙人、机构投资者，以及为高增长软件业务融资的初创公司创始人。
- 目标：在浏览器中交付一份令人难忘、数据丰富的交互式融资演示，同时兼作可打印的 PDF 投资者留存材料。
- 基调：高信念感、严谨自律、创始人真诚、以指标为支撑、面向投资者。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 12 张幻灯片的文案、牵引数据、队列表格、默认 ARR/runway 驱动模型、团队成员、演讲者备注和变量存储在单个 src/content.ts 文件中。
  - 包含一个专用的 @media print 样式表，使用 @page { size: 16in 9in landscape; margin: 0; }，隐藏控件/备注，并将所有 12 张幻灯片干净地打印为每页一张 16:9 幻灯片，保留背景颜色（print-color-adjust: exact）。
  - 确保每张幻灯片在 1440x900 的 16:9 桌面框架内干净适配，零内部滚动条或裁剪，并在 390x844 移动端上干净地适配为垂直可读卡片，零水平溢出。

## 变量
- [BRAND] — 初创公司名称（默认："Vektor DB"）。虚构的初创公司名称
- [CATEGORY] — 产品类别（默认："edge-native serverless database runtime"）。一句话概括的初创公司类别
- [RAISE_AMOUNT] — 目标融资规模（默认："$14M Series A"）。融资诉求标题
- [CURRENT_ARR] — 当前业务牵引力 ARR（默认："$2.9M ARR"）。标题中的 ARR 指标
- [HQ_CITY] — 总部所在城市（默认："San Francisco, California"）。封面和结尾幻灯片上显示的城市
- [CREDIT] — 在页脚保留一个小链接 "Template by VibeFather"，指向 https://vibefather.ai/t/series-a-investor-pitch-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/series-a-investor-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
