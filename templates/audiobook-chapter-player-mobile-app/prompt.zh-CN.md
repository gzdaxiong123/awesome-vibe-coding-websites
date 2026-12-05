> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 有声书章节播放器移动应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND] 的真正响应式、移动优先的有声书库与章节收听 PWA。严格遵循移动应用工艺标准：绝不绘制假的手机边框或设备外框——视口本身就是应用。在移动端（<768px），渲染一个温暖、有原生感的 4 标签底部栏（Listening、Library、Browse、Notes），并在标签正上方干净地停靠一个常驻 Mini-Player 栏；在平板与桌面端（>=768px），展开为简洁的左侧导航栏 + 宽敞的 Now-Playing 播放器舞台，旁边是 Chapter List 与 Timestamped Notes 分栏面板。首次加载时预置 6 本原创文学有声书，配以 6 张风格统一的极简精品出版社工作室封面照片（封面上零嵌入文字，以便标题与作者在 UI 中清晰呈现）。具备真正可播放的 **Web Audio API 合成环境章节预览引擎**（零外部 MP3/WAV 文件——在用户点击 Play 时干净启动，带有各具特色的舒缓音调章节、动画微妙的波形条、实时进度拖动条、-15s / +15s 跳过控件、播放速度胶囊 `0.8x` / `1.0x` / `1.25x` / `1.5x` / `2.0x` / `2.5x`、睡眠定时器 `Off` / `15m` / `30m` / `End of Chapter`，以及一键“+ Clip Bookmark”按钮，可将确切的章节与时间戳保存到 Notes）。包含每周收听时长 SVG 柱状图，以及持久化在 localStorage 中的 Want-to-Listen / Listening / Finished 书架管理。

- 受众：音频叙事初创公司、独立有声书出版商、播客/旁白应用，以及夜间阅读 PWA 设计师。
- 目标：打造一个私密、有触感、无干扰的深夜文学聆听室，能在浏览器中真正播放舒缓的合成章节音频。
- 基调：温暖烛光图书馆、精致的文学宁静、有触感的高保真音频工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 6 部虚构有声书、章节列表、旁白署名、预置的带时间戳片段书签、每周收听分钟数，以及 Web Audio 合成的环境章节预览引擎保留在 src/content.ts 和 src/audioEngine.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 有声书应用名称（默认：“Folio & Hum”）。虚构的有声书播放器 PWA 名称
- [LISTENER_NAME] — 会员显示名称（默认：“Nora Vance”）。虚构的听众资料名称
- [TAGLINE] — 编辑式应用副标题（默认：“Unabridged chapters for quiet evenings.”）。简短温暖的文学收听标语
- [DAILY_GOAL_MIN] — 每日收听目标（默认：“45 min / day”）。每日阅读/收听目标标签
- [SUPPORT_EMAIL] — 听众支持邮箱（默认：“care@foliohum.example”）。虚构的支持邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/audiobook-chapter-player-mobile-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色
- 深浓咖啡胡桃木色（Deep Espresso Walnut）`#151210` — 主暖色夜间深色聆听画布
- 暖犊皮石板色（Warm Vellum Slate）`#211C18` — 抬升的章节抽屉、书架卡片与常驻迷你播放器
- 抛光琥珀书签色（Burnished Amber Bookmark）`#DF9A4C` — 主播放按钮、激活的进度条填充、速度胶囊与书签图钉
- 柔象牙墨色（Soft Ivory Ink）`#F4EFE6` — 高对比度书名、章节标签与可读的散文笔记
- 哑光羊皮纸灰（Muted Parchment Gray）`#A99F93` — 旁白署名、时间戳与次级元数据
- 鼠尾草完成色（Sage Completion）`#6CA689` — 已完成书架徽章、睡眠定时器激活指示与收听连续记录

### 字体排印
- 书名、章节标题与温暖文学展示点缀：Fraunces（OFL），字重 400/500/600
- 播放器控件、书库标签、笔记与浏览卡片：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 章节时间戳（14:22 / 38:10）、速度（1.25x）与睡眠定时器倒计时：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：视口原生应用外壳：移动端（<768px）将活动播放器 / 书库整洁地堆叠在常驻迷你播放器 + 64px 底部标签栏之上；桌面端（>=768px）使用 228px 左侧栏 + 流式分栏的正在播放与章节/笔记工作区。
- 圆角：精致的 14px 书籍封面艺术边框、12px 播放器卡片、全胶囊形速度/定时器标签。
- 动效：Web Audio 实际播放时同步的轻柔均衡器/波形条动画、平滑的进度条滑动，以及利落的底部面板过渡；遵循 prefers-reduced-motion。
- 图像：六张风格统一的极简精品出版社编辑风格书籍封面艺术摄影，来自一次统一的暖色影棚拍摄——哑光布面封面上触感亚麻、陶瓷、植物、建筑、海事与天文极简物件，零文字，以便书名与作者叠加其上或整洁地置于下方。

## 页面与区块
### [BRAND] — 有声书章节播放器（`index.html`）
1. **自适应 PWA 导航与常驻迷你播放器（无手机边框模型）** — 移动端（<768px）：固定 64px 底部标签栏（Listening、Library、Browse、Notes），触控目标 >=44px，并停靠一条迷你播放器条（当前封面缩略图、书名/章节标题、实时播放/暂停按钮、琥珀色细线进度条），在查看 Library、Browse 或 Notes 时始终可见。桌面端（>=768px）：228px 暖色牛皮纸（Warm Vellum）左侧栏，包含 [BRAND]、[LISTENER_NAME]、4 个导航目的地、每周收听目标摘要（[DAILY_GOAL_MIN]）以及快捷音频状态胶囊。
   布局：全视口原生 Web 应用外壳（100dvh，零手机模型边框，零水平溢出）。
   动效：迷你播放器平滑显示/隐藏，播放指示器细微动效。
2. **收听舞台：可播放的 Web Audio 章节播放器与章节列表** — 聚焦的正在播放（Now-Playing）房间，展示当前有声书的极简封面艺术（./images/cover-harbor.webp 等）、Fraunces 书名、旁白署名、章节选择器（`Ch. 03 · Low Tide on the Causeway`）、可交互拖拽的时间轴滑块（带等宽已播放/剩余时间戳）、触感式 -15s / 播放-暂停 / +15s 传输按钮（接入 Web Audio 合成的环境章节预览引擎，在用户点击时干净启动，随播放速度调整的舒缓原声持续音节奏）、播放速度选择器（`0.8x`–`2.5x`）、睡眠定时器弹出层（`Off`、`15m`、`30m`、`End of Chapter`）、静音开关，以及一键“+ Bookmark Clip”按钮，将当前书籍、章节和时间戳保存到 Notes，并可附加简短备注。
   布局：桌面端为分栏双列工作室（左侧正在播放播放器 + 右侧可滚动章节列表与书签）；移动端为清晰的聚焦纵向播放器 + 章节面板。
   动效：播放时显示细微动画音频波形条。
3. **书架与每周收听统计** — 书架筛选胶囊（All、Listening、Want to Listen、Finished）组织 6 本预载有声书，配以清晰封面卡片、进度条、快捷“Move Shelf”选择器和即时“Play”操作。顶部/侧边紧凑收听统计卡片显示 [DAILY_GOAL_MIN] 连续天数、本周总小时数，以及简洁的 7 天 SVG 收听时长柱状图——全部持久化在 localStorage 中。
   布局：响应式 2-3 列书架网格，旁边配简洁 SVG 每周柱状图。
   动效：书架筛选与进度条更新清晰利落。
4. **浏览精选版本与带时间戳的片段书签 / 笔记** — Browse 标签页让用户按情绪/类型（Essays、Architecture、Natural History、Quiet Fiction、Biography）筛选 6 个精选文学版本，配有可展开简介抽屉和“+ Add to Library” / “Preview Chapter”按钮。Notes 标签页显示所有已保存的带时间戳片段书签（预置 4 条丰富文学亮点加上用户添加的片段），点击任意时间戳徽章即可立即将播放器跳转到该书、章节和精确秒数，并支持行内编辑/删除以及 [SUPPORT_EMAIL] 听众信息。
   布局：宽敞的编辑式列表与卡片布局，在移动端和桌面端之间平滑适配。
   动效：即时跳转到时间戳的反馈提示条。

## 资源
- image：将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-harbor.webp 下载到 public/images/cover-harbor.webp —— 极简精品出版社风格的正方形封面照片，画面为平静的灰蓝色潮线与一块浅色小河中卵石，置于有纹理的暖色亚麻布上（Book 1 封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-botanical.webp 下载到 public/images/cover-botanical.webp —— 极简精品出版社风格的正方形封面照片，画面为一枝压制的干燥桉树枝，置于哑光暖色赤陶色手工棉纸上（Book 2 封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-architecture.webp 下载到 public/images/cover-architecture.webp —— 极简精品出版社风格的正方形封面照片，画面为阳光照射下的洞石拱门阴影几何，呈暖象牙色与浓咖啡色调（Book 3 封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-astronomy.webp 下载到 public/images/cover-astronomy.webp —— 极简精品出版社风格的正方形封面照片，画面为一枚精致的拉丝黄铜星盘环，置于深午夜炭灰色羊毛布上（Book 4 封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-ceramics.webp 下载到 public/images/cover-ceramics.webp —— 极简精品出版社风格的正方形封面照片，画面为一件孤立的雕塑感哑光青瓷炻器器皿，处于戏剧性的明暗对照烛光阴影中（Book 5 封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- image：将 https://media.vibefather.ai/assets/d3ab5c69-7921-462c-8c64-f44ceb9f1c26/cover-forest.webp 下载到 public/images/cover-forest.webp —— 极简精品出版社风格的正方形封面照片，画面为薄雾金色时刻的雪松松林剪影，映衬在平静的琥珀色山谷之上（Book 6 封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- icon：lucide-react（ISC），用于 headphones、play、pause、rotate-ccw、rotate-cw、bookmark、moon、library、compass 和 volume 图标。
- font：通过 @fontsource/fraunces、@fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做
- 绝不要用假的手机边框、刘海或设备模型外框把应用包起来——浏览器视口本身就是应用。
- 不要加载外部 MP3/WAV 音频文件——在用户手势之后，纯粹通过 Web Audio API 合成温暖的氛围章节预览。
- 不要引用真实的有声书平台、受版权保护的书籍或真实在世的作者。
- 不要在应用任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——保持所有导航干净地留在应用内。
- 不要加载外部 CDN 字体、外部图片 URL 或后端 API；dist/ 中不要有 source map。
- 不要在书籍或笔记上显示版权年份或具体日历年。

---
— Prompt by VibeFather · https://vibefather.ai/t/audiobook-chapter-player-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
