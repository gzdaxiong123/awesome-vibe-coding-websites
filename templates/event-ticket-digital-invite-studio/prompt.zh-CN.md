> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 活动门票数字邀请函工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个用于会议通行证、VIP 活动门票和数字邀请函的实时 3D 倾斜设计师，名为 [STUDIO_NAME]，预加载了 '[EVENT_TITLE]'，面向参会者 '[ATTENDEE_NAME]'（'[PASS_TIER]'、'[VENUE_LINE]'）。用户可实时编辑活动标题、参会者姓名、角色/层级、座位/入口、日期/时间、场地、自定义强调色色板以及 5 种独特的艺术风格（默认采用明亮收藏级 'Minimal Gallery Pass'，带有暖奶油色/墨色/钴蓝色/朱红色的工艺质感，另有 'Holographic Tech Pass'、'Editorial Wedding Invite'、'Vinyl Concert Stub' 和 'Neon Hackathon Badge'）。实时预览具备平滑的 3D 指针倾斜 + 金属光泽，以及一个确定性的程序化生成 SVG QR 矩阵，每次按键都会更新。通过 HTML5 Canvas 原生导出清晰的 2x 高 DPI PNG 卡片（零 CORS 污染），并支持干净的 @media print 纸张输出。

- 受众：活动组织者、独立会议主办方、婚礼策划师、设计工作室和社区建设者，他们正在创建可分享的数字通行证和邀请函。
- 目标：提供一个令人愉悦、零登录的浏览器通行证工作室，其 3D 门票预览具有实体感，并能一键导出印刷级清晰的 PNG/PDF 资产。
- 基调：触感印刷物件工艺、清晰的 studio 精度、庆典般的优雅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（600、700）、@fontsource/instrument-serif（400）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 编写一个干净且确定性的 SVG/Canvas QR 矩阵生成器（src/qrMatrix.ts），从票券序列号/参会者字符串推导出具有正确 3 个角定位方块的逼真 21x21 QR 图案——零外部 API 调用，因此 Canvas PNG 导出永远不会被污染。
  - 构建一个原生高 DPI Canvas PNG 导出器（src/exportTicket.ts），将当前激活的票券样式、穿孔缺口、自定义几何图案、排版和 QR 码绘制为清晰的 2x PNG 下载，外加一个 @media print 裁切表样式表。

## 变量
- [STUDIO_NAME] — 工作室应用名称（默认："PassForge"）。虚构的票务与邀请工作室名称
- [EVENT_TITLE] — 默认活动标题（默认："Systems & Craft Summit"）。印在门票上的主标题
- [ATTENDEE_NAME] — 默认参会者姓名（默认："Elena Vance"）。虚构的嘉宾或演讲者姓名
- [PASS_TIER] — 默认通行证徽章（默认："SPEAKER · ALL ACCESS"）。VIP 或门票等级标签
- [VENUE_LINE] — 场馆与展厅信息行（默认："Pier 27 Pavilion · San Francisco"）。活动场馆位置
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/event-ticket-digital-invite-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色
- Studio Workbench Charcoal（工作室工作台炭黑）`#121418` — 中性深色工作室舞台，让全部 5 种票券纸张与烫箔质感清晰突出
- Inspector Carbon（检查器碳黑）`#1A1D24` — 左侧实时编辑器栏与顶部工作室栏
- Gallery Cotton Stock (Default Ticket)（画廊棉纸（默认票券））`#FAF7F0` — 默认 Minimal Gallery Pass 表面 — 有触感的米白纸张，避免通用的黑底紫字默认风格
- Signal Vermilion（信号朱红）`#E63946` — 默认强调色色板、主 Export 2x PNG 按钮与票券序列号烫箔
- Electric Cobalt（电光钴蓝）`#2563EB` — 可选强调色色板与建筑感票券分隔线
- Emerald Verified（翡翠验证绿）`#10B981` — 实时“2x PNG Ready”状态胶囊、QR 验证印章与导出确认提示
- Hairline Border（细线边框）`#272C36` — 清晰的 1px 中性工作室分隔线

### 字体排印
- 科技/会议票券标题与工作室品牌：Space Grotesk (OFL)，字重 600/700
- Editorial Wedding Invite 与 Minimal Gallery 展示衬线字体：Instrument Serif (OFL)，字重 400
- 编辑器标签、场地详情与参会者元数据：Inter (OFL)，字重 400/500/600
- 票券序列号（#SC-0842）、闸口/排号代码、条码数字与导出规格：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：1440x900 桌面端上的清爽工作室工作台：52px 顶部命令栏（品牌、方向切换“Horizontal Stub | Vertical Lanyard”、薄荷绿“● 2x PNG Ready”胶囊、“Print Sheet”按钮、主朱红“Download PNG (2x)”按钮）、360px 干净可滚动的左侧编辑器栏，以及居中的醒目 3D 票券舞台，票券比例宽裕，并带有清晰微妙的透视暗示（“Move pointer to inspect foil tilt · Flip Back”）。在 390x844 移动端：紧凑单行顶部栏 + 首屏正上方全宽宽裕票券舞台 + 干净单行底部标签（“Style”、“Details”、“Accent”、“Export”）。
- 圆角：有触感的实体物件曲线：票券主体 18px，主票与 QR 存根之间带有清晰的圆形半圆穿孔撕线缺口；工作室控件与样式卡片 8px。
- 动效：平滑的 3D CSS 透视倾斜与对角虹彩高光光泽，随指针坐标在票券上移动（另有一个“Flip Back / Inspect Terms”按钮；在 prefers-reduced-motion 下为干净平面显示）。
- 动效：在全部 5 种不同票券设计之间即时样式变形。
- 图像：丰富的程序化印刷物件工艺：半圆穿孔撕线存根缺口、清晰的微 guilloché 建筑防伪 SVG 线稿、有触感的烫箔徽章印章、21x21 确定性 SVG QR 码矩阵、垂直线性条码条与微妙的纸张颗粒纹理——零空白票券区域！

## 页面与区块
### [STUDIO_NAME] — 活动门票与数字邀请函设计器（`index.html`）
1. **顶部工作室工具栏** — 52px 清爽中性色栏，包含 [STUDIO_NAME] 票券缺口 SVG 徽标、方向切换（“Horizontal Ticket” 与 “Vertical Badge”）、‘Randomize Serial’ 按钮、祖母绿 ‘● 2x PNG Ready’ 状态徽章、‘Print Sheet’ 按钮，以及醒目的朱红色 ‘Download PNG (2x)’ 按钮，点击后立即触发 Canvas PNG 下载 + 祖母绿成功提示条。
   布局：全宽顶栏；紧凑单行移动端页头，保持 Download 按钮立即可见。
   动效：导出时提示条弹出。
2. **左侧实时通行证编辑器侧栏** — 可滚动的 360px 检查器，清晰分为 3 个紧凑分组：(1) ‘Art Style (5 Presets)’ 迷你视觉卡片，默认选中 ‘Minimal Gallery Pass’（暖奶油色棉质纸 + 利落建筑线条 + 朱红烫印），同时提供 ‘Holographic Tech Pass’（虹彩深色金属棱镜）、‘Editorial Wedding Invite’（象牙白凸版衬线 & 植物细线）、‘Vinyl Concert Stub’（复古赭黄/黑色模拟票根）和 ‘Neon Hackathon Badge’（黑曜石 + 酸性青柠终端网格）；(2) ‘Accent Foil Color’ 6 个鲜艳色板圆点；(3) ‘Event & Attendee Details’ 紧凑自适应输入框，用于活动标题（[EVENT_TITLE]）、参会者（[ATTENDEE_NAME]）、通行证等级（[PASS_TIER]）、座位/入口（‘Row A · Gate 04’）、日程（‘Oct 18 · 18:30’）和场地（[VENUE_LINE]）。
   布局：整洁的 2 列紧凑输入网格；在 390px 下切换为预览舞台下方的单行标签式移动面板（‘Style’、‘Details’、‘Accent’、‘Export’）。
   动效：零延迟实时门票预览同步。
3. **居中交互式 3D 门票预览舞台** — 开阔的建筑感点阵舞台，中央是大型、超精细、物理比例准确的 3D 倾斜活动门票（桌面端默认 Horizontal Stub 约 680×320px，移动端干净地边到边缩放）。左侧主体显示风格专属的程序化 guilloché 纹样、加粗的 ‘[EVENT_TITLE]’、醒目的 ‘[PASS_TIER]’ 烫印印章、‘[ATTENDEE_NAME]’、座位/入口/时间网格和 ‘[VENUE_LINE]’。通过真实的半圆形顶部/底部打孔缺口和虚线撕线分隔，右侧票根显示清晰的实时生成 21x21 SVG QR Code、旋转的门票序列号（‘#PF-2048’）、已验证的祖母绿对勾和迷你线性条码。舞台正下方是紧凑控件：‘Flip Front / Back’（背面显示场地入口地图迷你 SVG 和宾客签到说明！）和 ‘3D Tilt: On/Off’。
   布局：居中的主导舞台，在 1440x900 桌面端和 390x844 移动端均占据首屏。
   动效：平滑 3D 指针倾斜、镜面烫印反射扫光和 180° 卡片翻转。

## 资源
- 图标：Lucide React 图标（lucide-react，ISC 许可证），用于下载 PNG、打印机、票券、旋转/翻转、随机打乱、对勾和闪光。
- 字体：通过 @fontsource/space-grotesk、@fontsource/instrument-serif、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要默认使用深紫色配黑色发光的卡片；直接进入明亮、收藏级“Minimal Gallery Pass”暖色棉纸风格，让全部 5 种风格都鲜明突出。
- 不要在票券、票根或工作室界面框架上渲染任何“Template by VibeFather”或第三方水印文字。
- 不要让移动端检查器标签文字换行成两行（使用简洁的单个词：'Style'、'Details'、'Accent'、'Export'）。
- 不要调用任何外部二维码 API，也不要加载会污染 HTML5 Canvas 导出的外部图片。
- 不要加载 CDN 字体，也不要生成 source map；将 Vite 配置为 base: './' 和 sourcemap: false。

---
— Prompt by VibeFather · https://vibefather.ai/t/event-ticket-digital-invite-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
