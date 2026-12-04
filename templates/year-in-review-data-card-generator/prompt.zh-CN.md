> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 年度回顾数据卡片生成器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [STUDIO_BRAND] 的交互式年度里程碑与年度回顾视觉卡片生成器，预载 [PERSON_NAME]（[PERSON_HANDLE]）的“[RECAP_TITLE]”，主打焦点数据为“[HEADLINE_METRIC]”。包含一个实时左侧编辑面板（3 个一键预设：Developer Year、Founder Year、Creator Year；4 种独特艺术主题，默认暖色 Risograph Poster；实时数据、技能、工具与高光战绩输入），一个居中的双模式预览舞台，可在 3:4 可分享总结海报与可交互点击的 5 卡故事卡组播放器之间切换，以及可用的零污染 2x 高 DPI PNG 海报下载，原生渲染于 HTML5 Canvas——持久化于 localStorage。

- 受众：制作可分享 Wrapped 风格里程碑海报和故事回顾的开发者、独立创始人、创作者、设计师和产品团队。
- 目标：为任何人提供一个即时、有趣、零登录的浏览器工作室，用于设计和导出清晰的编辑级年度回顾卡片。
- 语气：俏皮而具艺术指导感，清晰的图形印刷能量，触感控件。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/syne（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/syne（700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个干净、专用的原生 HTML5 Canvas 渲染器（src/exportPoster.ts），将选定的主题背景、几何点状/riso 纹理、排版、12 个月条形迷你图、径向焦点仪表、技能标签和高光胜利直接绘制到 1080x1440（2x 3:4）的 PNG Blob 下载中——零外部资源，因此 canvas.toBlob 永远不会被污染。
  - 将 3 个趣味预设（Developer Year、Founder Year、Creator Year）、4 个视觉主题和 5 个故事幻灯片定义集中到 src/content.ts 中；将活动编辑持久化到 localStorage 中。

## 变量
- [STUDIO_BRAND] — 生成器工具名称（默认：“FolioWrap”）。虚构的视觉回顾生成器名称
- [PERSON_NAME] — 默认创作者名称（默认：“Liam Nakamura”）。虚构的开发者/创作者名称
- [PERSON_HANDLE] — 社交账号（默认：“@liam.codes”）。显示在海报页脚上的短账号
- [RECAP_TITLE] — 海报版本标题（默认：“Developer Year · Edition”）。主海报标题标签
- [HEADLINE_METRIC] — 主视觉专注时长指标（默认：“2,140 hrs”）。头条专注指标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/year-in-review-data-card-generator（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/year-in-review-data-card-generator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
