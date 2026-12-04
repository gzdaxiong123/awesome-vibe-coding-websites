> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感式 SaaS 落地页

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个触感十足、由物理驱动的 SaaS 落地页，[BRAND] 是一款面向 [AUDIENCE] 的 [PRODUCT_CATEGORY]。访客可直接与形变动态岛导航栏、可实时操作的英雄区工作流组件、可拖拽的弹簧物理特性堆叠、带触感档位的交互式定价滑块、可选的 Web Audio UI 点击合成音效（配有醒目的静音胶囊按钮）、深色/浅色模式切换、FAQ 手风琴以及本地等候名单注册进行交互。

- 受众：[AUDIENCE]，正在评估一款高工艺水准的软件工具，他们通过响应速度、弹簧物理和触感细节来判断工程质量。
- 目标：让访客直接在落地页上体验触感十足的产品工艺，并将其转化为抢先体验等候名单注册或付费方案咨询。
- 基调：精准、俏皮而不失克制、触感鲜明、自信且简洁——零企业套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：motion（MIT）、lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 配置 Tailwind darkMode: 'class'，并为 porcelain 浅色模式（#F9F8F6）和 obsidian 深色模式（#111214）定义 CSS 变量，默认使用浅色模式并通过 localStorage 持久化。
  - 将所有文案、用户评价、工作流预设、定价层级和 FAQ 条目保存在由模板变量驱动的单个 src/content.ts 模块中。
  - 使用原生 Web Audio API 振荡器和滤波噪声脉冲（click、tick、pop、chime）实现 src/sound.ts，在首次指针交互时惰性解锁，并遵循持久化在 localStorage 中的全局 Sound ON/OFF 开关。

## 变量
- [BRAND] — 品牌名称（默认："Tactiqo"）。简短的自创产品名
- [BRAND_SLUG] — URL 或 CLI slug（默认："tactiqo"）。用于命令片段和模拟 URL 的小写 slug
- [PRODUCT_CATEGORY] — 产品类别（默认："AI interface motion and prototype studio"）。描述该 SaaS 功能的简短短语
- [AUDIENCE] — 目标受众（默认："product designers and frontend teams"）。该工具的主要用户
- [CITY] — 工作室所在城市（默认："Seattle, Washington"）。页脚中虚构的公司位置
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/tactile-saas-landing-page（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tactile-saas-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
