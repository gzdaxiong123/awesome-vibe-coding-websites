> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感便当式个人名片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为虚构的独立产品设计师兼构建者 [PERSON_NAME]（[ROLE_TAGLINE]，常驻 [CITY_TZ]，账号 [HANDLE]）打造一个富有触感的 Bento 网格个人名片与迷你简历中心。模块化交互式 Bento 磁贴包括：肖像与简介主视觉磁贴，配有定制编辑风格 SVG 肖像 + 实时走动的本地时钟 + 可预约状态胶囊、可用的 Download vCard（.vcf）与 Print Bio PDF 触发按钮、2 个可玩的迷你项目展示磁贴，带交互式代码绘制 UI 预览、可拖拽/重排的技能标签磁贴、职业亮点迷你时间线磁贴、风格化矢量城市地图磁贴，带交互式缩放/图钉、Now/Toolbox 磁贴，以及可用的 Book-a-Chat 滑出式抽屉。功能包括可选的细微程序化 Web Audio 交互点击声（点击时选择启用，顶栏始终可见 Mute 切换）以及清晰的黑白 A4 @media print 简介页。

- 受众：独立产品设计师、设计工程师、独立创始人和创意自由职业者，他们想要一个令人难忘的一站式个人中心和可下载名片。
- 目标：将个人身份、交互式作品样本、联系人名片下载（.vcf）和可打印迷你简历打包进一个比例完美的 Bento 网格。
- 语气：温暖、富有触感、俏皮，同时兼具设计工程师般锐利精准的打磨感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（600、700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个极小的零依赖程序化 Web Audio 点击/弹出音效模块（src/sound.ts），在首次用户交互时惰性初始化，并由始终可见的顶栏 Mute 开关控制。
  - 实现真正的客户端 vCard 3.0（.vcf）Blob 下载，包含 [PERSON_NAME]、角色、邮箱和网站，外加一张干净的单色 A4 @media print 迷你简历表。

## 变量
- [PERSON_NAME] — 构建者全名（默认："Nora Lindholm"）。虚构的独立设计师/构建者姓名
- [ROLE_TAGLINE] — 角色与手艺一句话（默认："Product Designer & Indie UI Builder"）。简短的个人定位
- [CITY_TZ] — 城市与时区（默认："Portland, OR · PST"）。与实时时钟并排显示
- [HANDLE] — 简短社交账号名（默认："@nora.craft"）。统一的个人账号名
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/tactile-bento-personal-card（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 暖色工作室画布（Warm Studio Canvas）`#F7F5F0` — 主触感纸质桌面背景
- 瓷面砖（Porcelain Tile）`#FFFFFF` — 带柔和触感边框的悬浮 Bento 卡片表面
- 黑曜石墨（Obsidian Ink）`#14161B` — 主展示字体、深色对比地图/时钟磁贴和印刷墨色
- 钴蓝工艺（Cobalt Craft）`#2563EB` — 主 Book-a-Chat CTA、激活技能高亮和交互式 UI 预览强调色
- 橘橙火花（Tangerine Spark）`#F97316` — 可玩展示高亮、地图信标和强调贴纸徽章
- 活力翡翠（Live Emerald）`#10B981` — 可接项目实时脉冲点和 vCard 下载提示
- 石色边框（Stone Border）`#E6E2D8` — 清晰的 1px 触感卡片边缘分隔线

### 字体排印
- 姓名展示、磁贴标题和大型 KPI 数字：Plus Jakarta Sans（OFL），字重 600/700/800
- 简介摘要、项目描述和时间线条目：Inter（OFL），字重 400/500/600
- 实时数字时钟（09:42:18 PST）、账号名、年份和 vCard 标签：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：在 max-w-[1120px] 内紧密设计的对称 12 列 Bento 网格（底部零参差空洞——每一行都紧凑成清晰矩形！）。顶部对齐的纤细工具栏（max-w-[1120px]），包含 Sound On/Mute 切换、Print Bio PDF 按钮和 Download .vcf CTA。在 390x844 移动端平滑折叠为单列/2 列触感 Bento 堆叠，零溢出。
- 圆角：大方的触感 Bento 曲率：Bento 磁贴 22px，嵌套 UI 预览和按钮 12px，可拖拽技能芯片和实时状态胶囊 999px。
- 动效：Bento 磁贴上的弹性悬停抬升（translateY -3px + 清晰阴影），芯片上俏皮的触感点击缩放，以及可拖拽/点击的技能芯片重新排序。
- 动效：平滑滑入的 Book-a-Chat 抽屉和实时走动的时钟（在 prefers-reduced-motion 下提供干净的静态回退）。
- 图像：零普通首字母圆圈：Hero Bio 磁贴中 [PERSON_NAME] 的温暖定制编辑风 SVG 肖像，两个 Featured Project 磁贴内丰富的代码绘制微型 UI 交互式小组件（例如，实时微型颜色对比度小组件 + 微型音频/滑块面板），以及一个带发光脉冲标记的插画风极简矢量建筑城市地图磁贴。

## 页面与区块
### [PERSON_NAME] — [ROLE_TAGLINE] (`index.html`)
1. **对齐顶栏 — 音频开关、打印简介与保存 vCard** — 纤细的 56px 顶栏严格对齐至 max-w-[1120px]：左侧显示 '[HANDLE]' + 翡翠绿实时状态胶囊（'Available for Q3 Projects'）；右侧有 'Sound: Ready / Muted' 触感开关、'Print Bio PDF' 按钮（调用 window.print() 输出清晰的 A4 页面）和钴蓝色 'Save vCard (.vcf)' 按钮（真实下载 .vcf 联系人文件 + 翡翠绿确认提示条）。
   布局：简洁单行栏；在桌面端和移动端均保持通透与对齐。
   动效：启用音频时播放柔和的 Web Audio 棘轮点击声。
2. **第 1 行 Bento — 主视觉肖像与简介磁贴（7 列）+ 实时时区与地图磁贴（5 列）** — 左侧主视觉磁贴（7 列）：[PERSON_NAME] 的温暖定制 SVG 编辑风格肖像插画，旁边是粗体展示标题 '[PERSON_NAME]'、钴蓝色副标题 '[ROLE_TAGLINE]'、清晰的两行工艺宣言，以及 2 个快捷按钮（'Book a 20-min Chat' 打开交互式日程抽屉 + 'Copy Email'）。右侧磁贴（5 列，深色 Obsidian Ink 对比卡片）：清晰的风格化极简 SVG 城市街道网格地图，标注 '[CITY_TZ]' 并带橘色发光信标、交互式地图缩放切换（'City' / 'Neighborhood'）以及实时跳动的等宽本地时钟 + 天气/工作室心情胶囊。
   布局：均衡等高的 7:5 Bento 顶行，立即锚定首屏。
   动效：跳动的秒冒号和流畅的地图缩放比例。
3. **第 2 行 Bento — 两张可玩的迷你项目展示卡（4 + 4 列）+ 职业亮点磁贴（4 列）** — 磁贴 A（'ChromaGrid — Live Design Token Lab'，4 列）：在 Bento 卡片内直接嵌入一个真正可交互的迷你 UI 组件（点击 3 个触感色点即可实时为微型样本预览着色！）+ 实时指标胶囊（'4.8k GitHub Stars'）。磁贴 B（'PulseTimer — Tactile Menu-Bar Focus App'，4 列）：在磁贴内直接嵌入一个可交互点击的迷你倒计时圆环 + 徽章（'12k Active Users'）。磁贴 C（'Career Highlights'，4 列）：清晰的 4 段角色紧凑时间线（Independent Studio、Latticework Labs Senior Product Designer、Northwind Craft UI Designer、Studio Koma Intern），配等宽年份。
   布局：对称的 4+4+4 等高中间 Bento 行。
   动效：卡片内直接可玩的迷你组件，配触感 Web Audio 弹出音。
4. **第 3 行 Bento — 可拖拽技能芯片游乐场（6 列）+ 社交与预约聊天 CTA 磁贴（6 列）** — 左侧磁贴（6 列）：'Craft & Toolkit — Drag or Click to Prioritize'，包含 10 个触感彩色胶囊芯片（Design Systems、React & TypeScript、Motion Physics、Web Audio UI、Figma Prototyping、Micro-Interactions、CSS Architecture、Accessibility、Brand Direction、Design Tokens），用户可以真正拖放或点击洗牌，配弹簧动效和柔和音频滴答！右侧磁贴（6 列）：清晰的钴蓝/橘色点缀 'Start a Conversation' 卡片，结合 4 个直接链接（GitHub、X/Twitter、Read.cv/Portfolio、Email）与快速选择介绍时段（'Product Sprint'、'Design System Audit'、'Advisory'），可预填并打开可用的 **Book-a-Chat Slide-Over Drawer**。
   布局：对称的 6+6 底部 Bento 行，以平整矩形干净收尾（零参差尾部！）。
   动效：可拖拽芯片重排和滑入式 Book-a-Chat 抽屉。

## 资源
- 图标：Lucide React 图标（lucide-react，ISC 许可证），用于下载 vCard、打印机、音量/静音、地图图钉、日历、复制和箭头。
- 字体：通过 @fontsource/plus-jakarta-sans、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做
- 不要在磁贴、页眉或打印版简介中渲染任何“Template by VibeFather”或第三方水印文字。
- 不要在 1440x900 桌面端的 12 列 Bento 网格底部留下不均匀的空隙或参差不齐的悬空磁贴。
- 不要为 [PERSON_NAME] 使用纯字母首字母圆形头像；请渲染一幅温暖的定制 SVG 编辑风格肖像插画。
- 不要在页面加载时自动播放音频；仅在用户点击时初始化 Web Audio，并提供可见的 Sound 开关。
- 不要加载 CDN 字体或生成 source map；请将 Vite 配置为 base: './' 和 sourcemap: false。

---
Inspired by Tactile Bento Personal Card — https://bencho.dev/
— Prompt by VibeFather · https://vibefather.ai/t/tactile-bento-personal-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
