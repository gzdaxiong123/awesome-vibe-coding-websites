> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 本地二手交易市场应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个真正响应式、移动优先的邻里二手物品交易市场 PWA，服务于 [BRAND]，覆盖 [NEIGHBORHOOD]。严格遵循移动应用工艺标准：绝不绘制虚假的手机边框或设备外框——浏览器视口本身就是应用。在移动端（<768px），渲染一个清晰、具有原生质感的 4 目的地底部标签栏（Browse、Sell、Inbox、Profile），触摸目标 >=44px，并带有流畅的底部抽屉；在平板和桌面端（>=768px），适配为简洁的左侧导航栏 + 宽敞的分栏目录与商品详情视图。首次绘制时预填充 8 条丰富的邻里商品列表，配以 6 张风格统一的日光编辑摄影照片（中世纪橡木扶手椅、复古测距仪相机、通勤钢架自行车、粗陶陶瓷套装、胡桃木黑胶唱机、手工编织羊毛地毯）。功能包括实时搜索、分类胶囊（All、Furniture、Cameras、Bikes、Ceramics、Audio、Home）、最大距离滑块（1–15 km）、成色筛选（Mint、Gently Used、Vintage）、一键爱心收藏、商品详情视图（含一个 Make-an-Offer 抽屉，可在 Inbox 中打开实时模拟的买家-卖家聊天线程，带有快捷回复报价和自动化的逼真卖家还价/接受响应），以及分步的 Post-an-Item 发布流程，可将新商品直接发布到 Browse——所有内容均持久化在 localStorage 中。

- 受众：消费级市场初创公司、本地循环经济应用、邻里分类信息团队，以及移动 PWA 设计师。
- 目标：感觉像一个真实、平静、Kinfolk 级别的邻里转售应用，在移动端拇指操作和桌面分屏上都轻松自如。
- 基调：温暖、邻里友好、值得信赖、整洁无杂乱——零可疑分类广告噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/fraunces（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（400、500、600、700）、@fontsource/fraunces（500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有种子房源、虚构邻居、邻里距离区域、预填充的 Inbox 对话线程以及模拟卖家回复逻辑整齐地组织在 src/content.ts 和 src/mockMarketAdapter.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 市场应用名称（默认：“Stoop & Pine”）。虚构的本地二手市场名称
- [NEIGHBORHOOD] — 本地地区名称（默认：“Eastside & Harbor District”）。虚构的社区自提区域
- [TAGLINE] — 页眉副标题（默认：“Well-kept goods within a 15-minute walk.”）。简短的本地市场标语
- [MEMBER_NAME] — 演示会员姓名（默认：“Hannah Lin”）。虚构的已登录邻居姓名
- [SUPPORT_EMAIL] — 社区邮箱（默认：“neighbors@stooppine.example”）。虚构的社区支持邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/local-secondhand-marketplace-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 阳光粉笔白（Sunlit Chalk White）`#FBF9F5` — 主应用画布
- 暖燕麦表面（Warm Oat Surface）`#F1ECE3` — 左侧栏、筛选标签、卖家卡片与聊天气泡
- 森林苔藓（Forest Moss）`#1F5C45` — 主操作按钮、活动标签指示器与已验证邻居徽章
- 陶土报价（Terracotta Offer）`#C95B3C` — 降价 / 出价高亮、未读圆点与已收藏爱心
- 炭墨（Charcoal Ink）`#1A1D1B` — 主高对比度标题与商品价格
- 暖石边框（Warm Stone Border）`#E3DDD2` — 简洁的 1px 卡片细线与标签栏边框

### 字体排印
- 品牌字标与温暖编辑风格的版块问候语：Fraunces（OFL），字重 500/600
- 商品卡片、筛选标签、聊天与出售向导 UI：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 价格、自提公里半径与时间戳：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：视口原生应用外壳：移动端（<768px）使用单列/双列信息流，底部标签栏安全内边距为 72px；桌面端（>=768px）渲染 220px 左侧栏 + 流式商品网格 + 粘性 400px 右侧商品详情 / 报价检查器面板。
- 圆角：触感 14px 照片卡片、12px 抽屉、全胶囊形成色与分类筛选。
- 动效：移动端平滑底部抽屉上滑，桌面端清晰分栏交叉淡入。
- 动效：触感爱心收藏弹跳与即时聊天气泡出现；遵循 prefers-reduced-motion。
- 图像：六张风格统一的日光编辑摄影照片，拍摄于温暖中性石灰岩/橡木表面上的二手设计物件：雕塑感橡木扶手椅、复古银色测距仪相机、森林绿钢制通勤自行车、哑光炻器陶瓷器皿、极简胡桃木黑胶唱机，以及手工编织的陶土色与奶油色羊毛地毯。

## 页面与区块
### [BRAND] — 邻里二手市集（`index.html`）
1. **自适应 PWA 导航外壳（无假手机边框）** — 移动端（<768px）：简洁的 56px 顶部位置栏（[BRAND] + [NEIGHBORHOOD] 半径标签 + 搜索切换）和固定的 64px 底部标签栏，包含 4 个目的地（浏览、出售、收件箱（带实时未读徽章）、个人资料），触控目标 >=44px。桌面端（>=768px）：简洁的 220px 暖燕麦色左侧栏，包含 [BRAND] 标志、4 个导航目的地、会员摘要（[MEMBER_NAME]）和即时“+ 发布物品”CTA。
   布局：全视口原生 Web 应用外壳（100dvh，零手机模型边框，在 390px 和 1440px 下零水平溢出）。
   动效：清晰的激活森林苔藓色胶囊指示器。
2. **浏览信息流与筛选栏 + 实时物品详情 / 出价抽屉** — 预置 8 条精心制作的本地商品，由 6 张风格统一的照片支撑（每条显示清晰的 4:3 照片、标题、等宽字体价格、成色徽章——薄荷绿 / 轻度使用 / 复古——步行距离，例如“0.6 km · Oak St”，以及收藏心形切换）。顶部筛选控件：搜索输入框、可滚动的分类胶囊、成色筛选和最大距离滑块（1–15 km），并即时显示结果数量。点击任意物品会打开物品详情面板（桌面端为右侧分栏；移动端为上滑面板），显示完整备注、取货时间窗口、已验证邻居卡片、保存按钮，以及“出价”按钮，该按钮会打开快速价格滑块 + 备注编辑器，并立即在收件箱中生成/打开实时聊天线程。
   布局：移动端/平板端为响应式 2 列网格，桌面端为目录 + 详情分栏。
   动效：平滑的抽屉过渡和实时筛选数量更新。
3. **分步出售商品创建器** — 简洁的 3 步发布流程：第 1 步（选择一张清晰的影棚占位照片或物品分类），第 2 步（标题、要价、成色胶囊、取货街区、诚实的成色备注），第 3 步（预览商品卡片并发布）。发布后会立即将新商品添加到浏览信息流顶部，并持久化到 localStorage，同时显示“已在 [NEIGHBORHOOD] 发布”的 toast 提示。
   布局：居中的 640px 聚焦面板，带步骤进度指示器。
   动效：简洁的步骤过渡。
4. **实时模拟买卖双方收件箱与邻居个人资料** — 收件箱视图预置 2 段真实的本地取货对话，以及通过“出价”创建的任何新线程。发送消息或点击快速出价快捷选项（“今天能取吗？”、“出价 -10%”、“还在吗？”）会追加消息，并在 650ms 后触发真实的模拟邻居回复（持久化到 localStorage）。个人资料视图显示 [MEMBER_NAME] 的已验证邻居徽章、收藏夹网格（点击打开详情或取消收藏）、我的在售商品（带“标记为已售”切换），以及本地取货安全提示 + [SUPPORT_EMAIL]。
   布局：桌面端为线程列表 + 活动对话分栏；移动端为简洁的列表到线程切换。
   动效：即时消息气泡追加，带细微的输入中指示器。

## 资源
- 图片：将 https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-armchair.webp 下载到 public/images/item-armchair.webp —— 日光编辑风格照片，一把备受喜爱的世纪中期雕塑感实心橡木休闲扶手椅，配编织亚麻坐垫（浏览商品列表）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-camera.webp 下载到 public/images/item-camera.webp —— 日光编辑风格照片，一台经典无品牌拉丝银色 35mm 旁轴胶片相机，配棕褐色皮革背带，置于洞石上（浏览商品列表）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-bicycle.webp 下载到 public/images/item-bicycle.webp —— 日光编辑风格照片，一辆保养良好的哑光森林绿钢架城市通勤自行车，配蜂蜜色皮革车座，斜靠在温暖的阳光照射的灰泥墙上（浏览商品列表）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-ceramics.webp 下载到 public/images/item-ceramics.webp —— 日光编辑风格照片，一套四只可嵌套的手工斑点粗陶陶瓷碗和一把水壶，置于橡木餐边柜上（浏览商品列表）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-turntable.webp 下载到 public/images/item-turntable.webp —— 日光编辑风格照片，一台极简胡桃木底座皮带驱动黑胶唱机，配哑光黑色铝制转盘，置于阳光照射的亚麻柜上（浏览商品列表）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/c60d1c27-7d7d-4211-b2cd-b1017b429618/item-rug.webp 下载到 public/images/item-rug.webp —— 日光编辑风格照片，一块整齐折叠并部分展开的手织羊毛平织地毯，呈暖陶土色、奶油色和鼠尾草绿色条纹，铺在浅色橡木地板上（浏览商品列表）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图标：lucide-react（ISC），用于搜索、指南针、加号圆圈、消息圆圈、用户、爱心、地图图钉、滑块和勾选图标。
- 字体：通过 @fontsource/plus-jakarta-sans、@fontsource/fraunces 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 禁止事项
- 绝不要用假的手机边框、刘海或设备模型外框把应用包起来——浏览器视口本身就是应用。
- 不要提及任何真实的转售平台、分类信息品牌或受商标保护的相机/家具品牌。
- 不要以空列表或空白引导页作为开头——首屏必须展示丰富的社区房源。
- 不要在应用任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用 href='./' 这类裸目录链接——所有导航都要干净地留在应用内，或使用 '#section'。
- 不要加载外部 CDN 字体、外部图片 URL 或后端 API；dist/ 中不要有 source map。
- 不要在卡片或时间戳上显示版权年份或具体日历年。

---
— Prompt by VibeFather · https://vibefather.ai/t/local-secondhand-marketplace-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
