> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 社交轮播封面图工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个基于浏览器的社交媒体封面和多页轮播图生成工作室，名为 [BRAND]，专为 [NICHE] 量身打造，预置了一套逼真的 5 页幻灯片组（'[DEFAULT_SERIES]'，作者 [AUTHOR_HANDLE]）。左侧工作室检查器可编辑幻灯片、文案、徽章、作者账号、6 个原创主题、强调色和宽高比（3:4、4:5、16:9）；右侧实时画布精确渲染幻灯片，并通过纯 HTML5 Canvas 2D 直接导出清晰的 2x 高 DPI PNG 图像，零后端、无受污染的外部图片。

- 受众：创作者、技术博主、社交媒体营销人员和独立创始人，用于制作风格一致的封面卡片和轮播帖子。
- 目标：将粗略笔记转化为协调统一、出版级品质的社交封面图片和轮播图，可在不到一分钟内下载为清晰的 2x PNG 文件。
- 基调：专注、创意工具的精准感、视觉表现力强且轻松自如。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/newsreader (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk (600, 700)、@fontsource/inter (400, 500, 600)、@fontsource/newsreader (600) 和 @fontsource/jetbrains-mono (400, 500)，以便 document.fonts.ready 在 Canvas 2D 导出时保证精确的打包字体排版。
  - 使用纯 HTML5 Canvas 2D（无外部图像、零 CORS 污染）构建 src/canvasExport.ts，忠实绘制所有 6 个视觉主题、渐变、网格线、强调徽章、多行换行的标题/正文文本、幻灯片索引点和作者页脚，以 2x 分辨率（例如 3:4 为 2160x2880，4:5 为 2160x2700，16:9 为 2560x1440）并触发真实的 .png Blob 下载。
  - 将 6 个主题定义、默认 5 张幻灯片轮播（'[DEFAULT_SERIES]'）和预设存储在 src/content.ts 中；将编辑内容持久化到 localStorage，并提供一个简洁的 'Reset Deck' 按钮。

## 变量
- [BRAND] — Studio 工具名称（默认：“DeckPress”）。虚构的视觉工作室名称
- [AUTHOR_HANDLE] — 默认作者账号（默认：“@nora.studio”）。印在幻灯片页脚上的创作者账号
- [DEFAULT_SERIES] — 示例轮播系列标签（默认：“UI Craft Notes · Vol. 08”）。印在默认示例幻灯片上的眉标标签
- [NICHE] — 内容重点（默认：“interface design, typography and product craft”）。预置示例轮播的主题
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/social-carousel-cover-image-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/social-carousel-cover-image-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
