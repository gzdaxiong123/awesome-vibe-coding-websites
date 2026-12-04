> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 沙龙健身房会员预约应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个真正的全出血响应式移动优先精品健康工作室和私人训练预约 PWA，名为 [BRAND]（'[STUDIO_LOCATION]'），面向会员 [MEMBER_NAME]，套餐为 '[PASS_PLAN]'。移动端使用简洁的 4 标签底部栏（Book、Schedule、Pass、Account）；桌面端使用自适应左侧边栏 + 均衡的多栏工作室预约工作区（零假手机边框！）。以 6 张协调的建筑工作室室内照片为锚点，照片已本地下载到 public/assets/（每张在工作室空间和特色课程中唯一使用！）。包含 7 天交互式课程与 1 对 1 日程，支持模式/教练筛选、即时座位预约与取消流程（遵守 12 小时取消通知）并实时扣除/退还课程学分、满员课程的候补开关、显示剩余学分的数字会员卡 + 确定性可扫描 SVG 签到二维码，以及持久化在 localStorage 中的过往访问历史。

- 受众：精品健身创始人、普拉提工作室、健康水疗中心、沙龙和本地服务应用构建者，正在发布移动预约 PWA。
- 目标：创建一个平静、有触感的建筑预约 PWA 起步模板，具备真实的日程筛选、学分包预约、候补和二维码签到。
- 基调：建筑圣所般的温暖、毫不费力的好客、清晰的编辑式克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/instrument-serif（400）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 从 Assets 下载全部 6 张风格统一的精品工作室 webp 照片到 public/assets/，并严格通过相对路径 ./assets/<file> 加载。
  - 构建一个确定性的 SVG 签到二维码矩阵辅助模块（src/qrCode.ts），使 Membership Pass 能离线显示一个锐利、可扫描风格的二维码；在 src/content.ts 中存储 7 天多样化的课程与 1 对 1 私教课、4 位虚构教练、8 个剩余学分和 4 次过往到访，并持久化到 localStorage。

## 变量
- [BRAND] — 精品工作室名称（默认：“Terra House”）。虚构的精品健康/Pilates 俱乐部名称
- [STUDIO_LOCATION] — 工作室所在街区与街道（默认：“Soho Loft · Mercer & Grand”）。紧凑的工作室位置行
- [MEMBER_NAME] — 会员全名（默认：“Elena Rostova”）。虚构的俱乐部会员
- [PASS_PLAN] — 会员通行证档位（默认：“10-Class Movement Pack”）。当前工作室套餐标题
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/salon-fitness-membership-booking-app（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 暖雪花石膏 `#FAF7F2` — 主宁静全出血工作室背景
- 瓷面 `#FFFFFF` — 课程表行、工作室空间卡片和预约确认单
- 柔炭黑 `#1A1917` — 主标题、数字通行证深色卡片和活动图标
- 暖赤陶 `#C85A32` — 主“预订座位”CTA、活动日高亮和余位不足徽章
- 静鼠尾草 `#4A6B5D` — 已预订/已确认徽章、剩余次数强调和恢复方式标签
- 亚麻色调 `#F0EAE0` — 筛选胶囊填充、日期选择栏和细微卡片强调
- 暖细线 `#E4DDD2` — 清晰 1px 结构边框

### 字体排印
- 工作室品牌刊头、课程静修标题和会员通行证标题：Instrument Serif (OFL)，字重 400
- 课程表列表、教练简介、预约政策和导航：Inter (OFL)，字重 400/500/600
- 课程时间（08:30 AM）、余位数量（'2 spots left'）、次数（'8 left'）和通行证 ID：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：真正的全出血响应式 PWA（零虚假手机边框！）。桌面 1440x900：232px 宁静左侧边栏（品牌、4 个视图、活动次数徽章、[MEMBER_NAME] 卡片）+ 平衡的 8:4 预订工作区（左侧：工作室空间视觉画廊 + 交互式 7 天课程与 1 对 1 课程表；右侧：粘性数字会员通行证预览 + 下一已预订课程摘要，使桌面端打开时既有丰富的待客摄影 AND 实时通行证功能！）。移动端 390x844：紧凑不透明 56px 顶栏、水平工作室亮点 + 日期条 + 课程列表，以及原生 64px 4 标签底部栏（预订、课程表、通行证、账户）对齐在同一基线上。
- 圆角：温暖待客建筑曲线：工作室摄影卡片和数字通行证为 18px，课程表行和预约抽屉为 12px，方式胶囊和预订 CTA 为 999px。
- 动效：移动端平滑上滑预约确认单（桌面端居中模态框），显示座位数、12 小时免费取消政策和 1 键确认预约。
- 动效：清晰的次数余额更新和候补名单切换确认（在 prefers-reduced-motion 下即时完成）。
- 图像：6 张协调的建筑精品工作室照片（reformer-studio、mat-movement-loft、infrared-recovery、strength-sanctuary、botanical-lounge、stretch-equipment）——每张都独特地部署在精选工作室空间和方式横幅中，相邻照片零重复，外加为所有 4 位教练和 [MEMBER_NAME] 定制的温暖定制 SVG 编辑肖像头像（零扁平首字母！）。

## 页面与区块
### [BRAND] — 精品运动与健康预订（`index.html`）
1. **自适应外壳 — 桌面左侧栏与移动端 4 标签底部导航** — 桌面端 232px 纯色雪花石膏/白色侧栏，带 [BRAND] 陶土色拱形 SVG 标志、'[STUDIO_LOCATION]'、4 个视图（'Book Studio'、'My Schedule'、'Member Pass'、'Account'）、实时鼠尾草色胶囊标签（'8 Credits Remaining'）以及带自定义 SVG 编辑风格肖像的 [MEMBER_NAME] 卡片。移动端（<768px）：紧凑不透明 56px 页头，含 [BRAND] + 学分胶囊标签，外加原生固定 4 标签底部栏（'Book'、'Schedule'、'Pass'、'Account'），整齐对齐于同一基线。
   布局：全出血响应式 PWA 外壳；零虚假手机边框。
   动效：平滑标签切换。
2. **预订视图 — 建筑感工作室空间与交互式 7 天课程表** — 顶部均衡的 3 卡片 'Explore Our Spaces' 建筑感横条，展示清晰的工作室摄影（'./assets/reformer-studio.webp' Reformer Hall、'./assets/infrared-recovery.webp' Cedar Recovery Suite、'./assets/mat-movement-loft.webp' Sunlit Mat Loft — 点击任一空间可筛选下方课程表！）。正下方：7 天横向日期选择条（'Mon–Sun'）、课程类型筛选胶囊标签（'All'、'Reformer'、'Mat Mobility'、'Strength'、'Recovery'、'1-on-1 Private'）以及教练筛选下拉菜单。每行课程表显示等宽开始时间 + 时长（'08:30 · 50 min'）、课程标题、带自定义 SVG 肖像头像的教练姓名、工作室房间、剩余名额徽章（'3 spots left' 或 'Full · Waitlist'），以及触感陶土色 'Book · 1 Credit' 按钮（或 'Join Waitlist' / 'Booked ✓'）。点击 'Book' 打开简洁的确认面板，详述 12 小时取消政策，并在确认时实时扣除 1 个学分。
   布局：桌面端 8 列主预订工作区，旁侧为 4 列粘性 'Active Pass & Next Reservation' 右侧面板；移动端为清晰纵向信息流。
   动效：上滑预订确认面板，徽章即时翻转为鼠尾草色 'Booked ✓'。
3. **我的课程表视图与工作室亮点** — 显示所有即将到来的已预订课程和活跃候补名额，支持一键 'Cancel Booking'（自动退还 +1 学分并弹出 toast 反馈！）、添加到日历摘要胶囊标签，以及紧凑的 'Studio Amenities' 3 照片横条，展示剩余 3 张独特室内照片（'./assets/strength-sanctuary.webp'、'./assets/botanical-lounge.webp'、'./assets/stretch-equipment.webp'），让全部 6 张工作室照片在应用中各自闪耀。
   布局：均衡的即将到来预订列表 + 视觉设施带。
   动效：平滑的预订移除与学分退还反馈。
4. **数字会员通行证视图（可扫描 SVG 签到二维码与学分包）** — 醒目的炭黑色建筑感会员通行证卡片（'[BRAND] · [PASS_PLAN]'、'[MEMBER_NAME]'、会员 ID '#TH-8492'、实时剩余学分环/计数器，例如 '8 of 10 Credits'、有效期徽章），搭配清晰的大型确定性 21x21 SVG 签到二维码供前台扫描，另有快捷 'Top Up +5 Credits (Mock)' 按钮，可实时测试学分包补充。
   布局：居中的高工艺通行证卡片 + 下方学分账本。
   动效：微妙光泽与实时学分计数器更新。
5. **会员账户与历史到访记录视图** — 显示 [MEMBER_NAME] 的编辑风格 SVG 肖像资料、首选工作室（'[STUDIO_LOCATION]'）、已保存的防滑袜/毛巾偏好开关、4 条预置历史到访记录（含最爱教练标签和 'Book Again' 快捷方式），以及 'Reset Demo' 按钮。
   布局：清晰结构化的个人资料与到访历史列表。
   动效：偏好开关即时保存至 localStorage。

## 资源
- 图片：将 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/reformer-studio.webp 下载到 public/assets/reformer-studio.webp（alt：阳光充足的精品普拉提核心床工作室，浅色橡木器械置于洞石地面上）。用于 Reformer Hall 卡片。
- 图片：将 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/mat-movement-loft.webp 下载到 public/assets/mat-movement-loft.webp（alt：宁静的瑜伽与灵活性阁楼，配有鼠尾草绿与陶土色软木垫及拱形窗）。用于 Mat Loft 卡片。
- 图片：将 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/infrared-recovery.webp 下载到 public/assets/infrared-recovery.webp（alt：极简雪松木红外桑拿与冷水浴恢复套房）。用于 Recovery Suite 卡片。
- 图片：将 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/strength-sanctuary.webp 下载到 public/assets/strength-sanctuary.webp（alt：精品力量训练室，配有哑光炭黑色壶铃与胡桃木哑铃）。用于 Amenities/Strength 卡片。
- 图片：将 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/botanical-lounge.webp 下载到 public/assets/botanical-lounge.webp（alt：宁静的健康会所接待区，配有凹槽洞石台面与陶土器皿）。用于 Amenities/Lounge。
- 图片：将 https://media.vibefather.ai/assets/ec710f8d-bd72-4180-ac0d-b88cb96c7219/stretch-equipment.webp 下载到 public/assets/stretch-equipment.webp（alt：精品工作室辅具，配有鼠尾草绿亚麻垫、软木砖与黄铜钵）。用于 Amenities/Props。
- 图标：Lucide React 图标（lucide-react，ISC 许可证），用于日历、时钟、二维码、信用通行证、用户、对勾标记与闪光。
- 字体：通过 @fontsource/instrument-serif、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做
- 不要把应用包在假的手机边框或模拟的 iOS 状态栏里；要构建一个真正的响应式全出血 PWA。
- 不要在导航、侧边栏或页脚内渲染任何“Template by VibeFather”或第三方水印文字。
- 不要用纯字母首字母圆圈来表示讲师或会员头像；改用温暖的自定义 SVG 编辑风格半身肖像。
- 不要在同一屏幕的多张可见卡片上重复使用同一张室内照片；把下载的 6 张照片干净地分配到不同的空间。
- 不要外链图片、使用 CDN 字体或生成 source map；将 Vite 配置为 base: './' 和 sourcemap: false。

---
— Prompt by VibeFather · https://vibefather.ai/t/salon-fitness-membership-booking-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
