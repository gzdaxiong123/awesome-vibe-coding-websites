> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 风险投资天使基金网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的高权威机构级编辑风格网站，[BRAND] 是一家虚构的早期风险投资与天使基金（[FUND_SIZE]），在 Pre-Seed 和 Seed 阶段投资于开发者工具、气候基础设施和生物计算领域。网站开篇是一个阳光充沛的建筑编辑风格主视觉区，以一张全出血（full-bleed）的公司阅览室摄影棚照片为锚点，配以权威的衬线体投资宣言、关键基金指标，以及通往 Portfolio Directory 和 Pitch Submission 的直接路径。页面依次流经三大支柱投资论点账本（Developer Infrastructure、Industrial Climate、Bio-Computing）、一个可交互筛选的投资组合目录（可按 Sector、Stage——Pre-Seed / Seed / Series A——以及 Status——Active / Acquired——筛选 9 家原创虚构公司；点击任意公司可查看一个简洁的滑出式 Investment Memo 模态框，内含领投合伙人、初始投资论点与里程碑）、一个合伙人及投资团队摄影棚跨页（配以风格统一的肖像摄影）、一个创始人随笔库（含简洁的模态阅读视图与阅读时长徽章）、一个精选开放投资组合职位滚动条，以及一个结构化的 Pitch-Deck 提交表单（创始人姓名、邮箱、公司、行业、目标轮次、deck URL、两句话洞察——持久化存储于 localStorage，并即时生成确认回执）。

- 受众：早期风险投资公司、独立普通合伙人（solo GP）、天使投资联合体、深科技种子基金，以及机构家族办公室。
- 目标：传递长期信念、技术深度与沉静的文学权威感，赢得技术创始人的信任，而不依赖浮夸的炒作。
- 基调：沉稳、智识严谨、创始人优先——文学专著与机构恒久感的结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif (400)、@fontsource/dm-sans (400, 500, 700) 和 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/content.ts 中保留所有基金变量、3 个投资支柱、9 个带备忘录详情的投资组合公司、3 个合伙人简介、4 篇带完整可读正文的创始人文章、5 个开放的投资组合职位以及 pitch intake 选项。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 风险投资基金名称（默认："Alder & Meridian"）。虚构的早期风险投资公司名称
- [FUND_SIZE] — 基金载体摘要（默认："Fund IV · $140M Seed"）。虚构的基金编号和载体规模
- [HERO_HEADLINE] — 投资论点标题（默认："First capital for technical founders building durable infrastructure."）。6-10 个词的衬线体编辑风格标题
- [CITIES] — 办公城市（默认："San Francisco · Boston · London"）。虚构的基金办公地点
- [PITCH_EMAIL] — 创始人推介邮箱（默认："notes@aldermeridian.example"）。虚构的推介收件邮箱
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/venture-capital-angel-fund-website（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/venture-capital-angel-fund-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
