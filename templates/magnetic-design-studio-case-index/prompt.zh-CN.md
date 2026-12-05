> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Magnetic Design Studio 案例索引

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为位于 [CITY] 的 [BRAND] 打造的超精细创意方向、空间识别与工业设计工作室作品集。以大胆的分屏编辑式主视觉开场，采用超大衬线字体排版，直接搭配大幅画廊照片与快速跳转索引，随即进入标志性的全宽交互式案例索引——悬停项目行时，弹簧阻尼的照片预览框会随光标平滑滑动（在移动端/触屏上则固定一张清晰的预览卡）。点击任意项目即打开完整的编辑式案例研究视图，配有平滑过渡、高分辨率摄影、客户背景、交付成果与可衡量的成效。包含磁性弹簧分类筛选胶囊，可选 Web Audio 触觉定位点击音效（默认静音，顶栏有可见的声音开关）、克制的带有学科支柱的工作室宣言，以及一个持久化于 localStorage 的交互式项目范围与时间线估算器。

- 受众：设计工作室、创意总监、建筑师和多学科机构，用于推介高价值的品牌、空间和数字委托项目。
- 目标：通过编辑式摄影与磁性触觉交互，在前三秒内展示博物馆级的创意工艺，并通过交互式范围估算器转化潜在客户。
- 语调：克制、建筑感、自信，具备博物馆图录般的精确，不使用机构式行话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400 regular 和 italic）、@fontsource/plus-jakarta-sans（400、500、600、700）以及 @fontsource/jetbrains-mono（400、500）。
  - 将所有工作室文案、变量默认值、6 个案例研究、宣言支柱和估算器定价层级集中到 src/content.ts 中。
  - 在 src/audio.ts 中实现微妙的 Web Audio 触觉定位刻度音（AudioContext 仅在用户手势后创建；默认静音；在顶部导航中切换）。
  - 将所有 6 个生成的摄影资源下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 工作室名称（默认："Marrow & Reed"）。虚构的设计工作室名称
- [CITY] — 工作室所在地（默认："Zurich · Kyoto"）。一到两个工作室所在城市
- [TAGLINE] — 首屏编辑风格主标题（默认："Physical craft for digital and spatial brands."）。6-10 个词的展示型主标题
- [AVAILABILITY] — 委托接单窗口（默认："Booking Q3 Commissions"）。当前工作室可接单状态
- [CONTACT_EMAIL] — 咨询邮箱（默认："commissions@marrowreed.example"）。虚构的工作室咨询邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/magnetic-design-studio-case-index（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/magnetic-design-studio-case-index?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
