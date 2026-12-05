> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 收藏级灯具画廊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 在 [GALLERY_CITY] 打造的当代建筑设计画廊旗舰页面，呈现 [EXHIBITION_TITLE]。页面以博物馆级灯光开场，主视觉区将全出血展览摄影与精致衬线字体并置——画面主体是一盏发光的雕刻雪花石膏灯——并配有当前展览日期/开放时间条，以及通往 Interactive Ambient Illumination Dimmer 和 Numbered Object Catalogue 的直接入口。特色功能包括：标志性的交互式日光至黄昏环境照明调光器（将色温从 5600K Gallery Daylight 滑动至 2400K Candlelit Twilight，或点击 Daylight / Golden Hour / Evening 预设，实时观看展览房间背景、建筑灯光氛围与灯具暖度无缝变换）、可筛选的限量版作品目录（按 Category——Lighting、Bronze Furniture、Ceramic Vessels——和 Status——Available / Private Collection——筛选 6 件编号收藏作品；点击任意作品可打开滑入式 Provenance & Private Acquisition Drawer，显示版号，例如 'Edition 3 of 12'、尺寸、材料产地，以及保存至 localStorage 的 Private Inquiry 表单）、策展展览随笔弹窗，以及私人观展预约弹窗。

- 受众：收藏级设计画廊、雕塑照明工作室、当代家具工坊，以及建筑室内策展人。
- 目标：捕捉切尔西或玛黑区收藏级设计画廊那种宁静可触的静默感，同时展示雪花石膏与青铜如何在日光与暮色之间变换。
- 基调：策展式、静谧、建筑感、极具触感——博物馆专著般的权威感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有画廊变量、6 件带尺寸/版数/来源的编号收藏作品、照明调光器预设（5600K / 3200K / 2400K）、策展文章和观展预约时段保留在 src/content.ts 中。
  - 将所有 6 张生成的摄影作品下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 设计画廊名称（默认："Galerie Solaire"）。虚构的收藏级设计画廊名称
- [EXHIBITION_TITLE] — 当前展览标题（默认："Nocturne in Stone & Cast Bronze"）。虚构的季节性展览标题
- [HERO_HEADLINE] — 主视觉标题（默认："Sculptural light and monolithic form in numbered editions."）。6-10 个词的策展展示标题
- [GALLERY_CITY] — 画廊所在地（默认："Antwerp · New York · Kyoto"）。虚构的展览城市
- [DIRECTOR_EMAIL] — 藏品收购邮箱（默认："acquisitions@galeriesolaire.example"）。虚构的画廊总监邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/collectible-lighting-gallery（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/collectible-lighting-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
