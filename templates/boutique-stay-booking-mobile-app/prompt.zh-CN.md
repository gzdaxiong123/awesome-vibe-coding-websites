> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 精品民宿预订移动应用（Boutique Stay Booking Mobile App）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个真正响应式、移动优先的精品酒店、设计小屋与温泉别墅预订 Web 应用（PWA），服务于 [BRAND]，精选沿 [REGION] 的建筑风格住宿。严格禁止使用虚假的手机边框或设备外框——视口本身就是应用。在移动端（< 768px），展示清爽的日光感搜索头部、可滚动的建筑分类胶囊标签（All、Cabins、Coastal、Design Lofts、Hot Springs）、精选住宿信息流卡片（含 6 张独特的建筑摄影图），以及固定的 4 标签原生底部栏（Explore、Trips、Wishlist、Profile），触控目标 >= 44px。在平板/桌面端（>= 768px），转变为简洁的左侧导航栏 + 分屏视图，将精选住宿卡片与精心打造的交互式风格化 SVG 海岸地图（Coastal Map）并排呈现，地图上带有实时价格图钉（点击或悬停任意图钉即可高亮并聚焦该住宿！）。点击任意住宿会打开丰富的住宿详情抽屉/视图，包含完整摄影图、建筑亮点、设施网格、自定义 SVG 编辑风格房东肖像（绝不使用首字母圆圈）、交互式双日期入住/退房日历（含实时每晚房价 + 清洁费 + 海岸税计算器）、住客人数选择器，以及一个即时预订按钮，可将已确认行程保存至 localStorage，并显示可扫描的数字入住登机牌，包含门禁码、入住时间窗口和清晰的 SVG 二维码。

- 受众：酒店业初创公司、精品别墅集合品牌、旅行领域创始人，以及正在发布精选预订应用或移动优先 PWA 的独立开发者。
- 目标：在 390px 移动端和 1440px 桌面端均交付令人一眼难忘的建筑酒店体验，具备真正的端到端搜索、地图图钉同步、价格计算、心愿单持久化和数字入住通行证。
- 基调：日光感、宁静、编辑式酒店美学，温暖而具建筑权威感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、600）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有文案、变量默认值、6 个建筑住宿（每个与其各自的照片和 SVG 地图坐标一一对应）、日历定价规则、预置的即将到来的行程登机牌以及房东资料保留在 src/content.ts 中。
  - 将 localStorage 持久化（预订、心愿单 ID、旅行者偏好）隔离在 src/lib/storage.ts 内。
  - 将所有 6 张生成的建筑照片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 预订品牌名称（默认：“Hearthstay”）。虚构的精品酒店应用名称
- [REGION] — 精选旅行区域（默认：“Pacific & Aegean Coasts”）。精心策划的目的地区域
- [TAGLINE] — 应用发现副标题（默认：“Architectural cabins, coastal lofts, and quiet retreats.”）。简短编辑式标语
- [CURRENCY] — 显示货币符号（默认：“$”）。每晚价格的货币符号
- [MEMBER_NAME] — 默认示例旅行者（默认：“Clara Lindqvist”）。虚构的已登录示例客人姓名
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接至 https://vibefather.ai/t/boutique-stay-booking-mobile-app（默认：是；删除此行以移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接保存在一个内容文件中（例如 `src/content.ts`），按区块键控，以便之后无需触碰组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/boutique-stay-booking-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
