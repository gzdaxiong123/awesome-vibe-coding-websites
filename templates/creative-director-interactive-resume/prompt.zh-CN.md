> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 创意总监互动简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份瑞士编辑风格的双模式在线简历与履历，面向 [PERSON_NAME]，[ROLE_TITLE]，常驻 [LOCATION]（[YEARS_EXP]，目前领导 [CURRENT_STUDIO] 的品牌工作）。网页模式将大胆的编辑式报头与定制的 SVG 编辑肖像及精选广告活动视觉样本配对，还包括一个交互式职业时间线，其角色可打开内容丰富的滑入式 Campaign Impact Drawer（包含代码绘制的视觉识别样本、字体/色彩图版和业务提升指标）、一个 International Awards Index、一个分组的 Craft & Leadership Matrix，以及一个快速联系咨询模态框。包含可用的 'ATS Print Preview' 切换开关和锐利的单色 1–2 页 A4 @media print 样式表。

- 受众：评估创意总监和品牌负责人的高管搜寻合伙人、CMO、代理机构创始人和设计领导团队。
- 目标：将屏幕上 unmistakable 的瑞士专著艺术指导与来自单一统一数据源的干净、招聘人员可信的 A4 ATS 简历 PDF 融合在一起。
- 基调：有教养、果断、瑞士印刷网格纪律、零装饰浮夸。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400、400 italic）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有个人简介、领导力 KPI、4 个职业时间线章节（每个章节均链接到一个可展开的滑出式 Campaign Impact Dossier，其中包含自定义 SVG 视觉样本）、6 个精选奖项、3 个领导力技艺领域和联系链接集中到 src/content.ts 中。
  - 构建一个专用的简洁单色 A4 ATS 简历视图，可通过 'ATS Print Preview' 实时切换，并为 @media print 无缝设置样式。

## 变量
- [PERSON_NAME] — 创意总监全名（默认："Camille Laurent"）。虚构的创意总监姓名
- [ROLE_TITLE] — 高管头衔（默认："Executive Creative Director · Brand Systems"）。职位与创意专长
- [LOCATION] — 常驻城市（默认："New York & Copenhagen · Open to Advisory"）。地点字符串
- [YEARS_EXP] — 经验摘要（默认："12+ Years · 24 Flagship Rebrands"）。简洁的职业跨度指标
- [CURRENT_STUDIO] — 当前虚构公司/工作室（默认："Maison Verre"）。虚构的设计主导品牌或工作室
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/creative-director-interactive-resume（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/creative-director-interactive-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
