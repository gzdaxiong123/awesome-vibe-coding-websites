> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 宠物护理疫苗追踪移动应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一款真正响应式、移动优先的宠物健康记录与日常护理伴侣 PWA。严格遵循移动应用工艺标准：绝不绘制虚假的手机边框或设备外框——视口本身就是应用。在移动端（<768px），渲染出清晰、具有原生质感的 4 标签底部栏（Home、Health、Daily、Pets），触控目标 >=44px，抽屉滑动流畅；在平板与桌面端（>=768px），展开为简洁的左侧导航栏 + 宽敞的分栏概览仪表盘。首次加载时预置 3 只受人喜爱的虚构宠物（Milo — Golden Retriever、Nori — British Shorthair Cat、Pippa — Miniature Dachshund），以风格统一的温暖影棚肖像呈现。功能包括：页眉中的即时多宠物切换胶囊栏、即将到来的疫苗与跳蚤/蜱虫预防提醒（支持一键标记完成和添加疫苗/治疗抽屉）、带添加称重输入的交互式 SVG 体重趋势图、带实时完成环的每日喂食 / 用药 / 散步清单、点击即可复制的紧急兽医与微芯片卡，以及可编辑的护理笔记——全部干净地持久化在 localStorage 中。

- 受众：宠物健康初创公司、现代兽医伴侣应用、宠物护理订阅品牌，以及消费级 PWA 构建者。
- 目标：将散落的纸质兽医收据和日常喂食流程，转变为宠物家长真心乐意打开的、愉悦、平静、极致清晰的移动优先伴侣应用。
- 基调：温暖、令人安心、组织得无可挑剔——温和的健康伴侣，而不带临床式的冷漠。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/fraunces (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（400、500、600、700）、@fontsource/fraunces（500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 3 只预填充的宠物、疫苗/跳蚤记录、体重历史、日常护理程序、紧急兽医诊所卡片和护理笔记保留在 src/content.ts 中，并具备干净的 localStorage 持久化。
  - 将所有 6 张生成的 photograph 下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 宠物护理应用名称（默认："PawLedger"）。虚构的宠物健康追踪应用名称
- [HOUSEHOLD_NAME] — 家庭问候语（默认："Clara's Pack"）。虚构的宠物主人家庭标签
- [PRIMARY_VET] —  primary 兽医诊所（默认："Meadowbrook Animal Care"）。虚构的 primary 兽医诊所名称
- [EMERGENCY_PHONE] — 24 小时紧急电话（默认："(555) 014-8820"）。虚构的 24 小时紧急兽医电话
- [SUPPORT_EMAIL] — 支持邮箱（默认："hello@pawledger.example"）。虚构的应用支持邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/pet-care-vaccine-tracker-mobile-app（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 奶油羊皮纸色（Cream Parchment）`#FCF9F2` — 主暖色应用背景
- 鼠尾草草甸色（Sage Meadow）`#2A6F56` — 主要已完成护理强调色、激活导航标签与健康验证徽章
- 暖杏色（Warm Apricot）`#E07A47` — 即将到期疫苗高亮、连续打卡环与主要快捷操作 CTA
- 柔和燕麦卡片色（Soft Oat Card）`#F3EDE1` — 细微导航栏、宠物切换条与统计容器
- 清透瓷白色（Crisp Porcelain）`#FFFFFF` — 悬浮疫苗卡片、每日清单行与紧急兽医卡片
- 浓缩咖啡墨色（Espresso Ink）`#1F2421` — 主要可读标题与正文墨色

### 字体排印
- 应用问候语、宠物名称与温暖标题：Fraunces（OFL），字重 500/600
- 健康台账、清单、标签与模态框：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 微芯片 ID、剂量、体重（kg）与提醒间隔：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：视口原生应用外壳：移动端（<768px）在固定 64px 底部标签栏上方使用宽敞的单列卡片；桌面端（>=768px）使用 224px 左侧栏 + 12 列自适应仪表盘工作区。
- 圆角：温暖触感 16px 宠物与健康卡片、12px 操作抽屉、全胶囊形宠物切换头像。
- 动效：平滑的清单勾选删除线、实时 SVG 体重折线更新，以及即时多宠物切换交叉淡入淡出；遵循 prefers-reduced-motion。
- 图像：六张风格统一的温暖工作室编辑摄影，置于平静的中性亚麻/沙色背景上：欢快的金毛寻回犬肖像（Milo）、沉静的英国短毛猫肖像（Nori）、活泼的迷你腊肠犬肖像（Pippa）、极简陶瓷宠物食碗、编织皮革狗牵引绳与黄铜铭牌，以及燕麦针织毯上舒适入睡的猫。

## 页面与区块
### [BRAND] — 宠物护理与疫苗追踪器（`index.html`）
1. **自适应 PWA 导航与多宠物切换器页头（无假手机边框）** — 移动端（<768px）：紧凑页头显示 [BRAND] 爪印标志 + 可交互的多宠物切换器头像胶囊（Milo / Nori / Pippa）以及固定 64px 的 4 标签底部栏（Home、Health、Daily、Pets），触控目标 >=44px。桌面端（>=768px）：224px 柔和燕麦色（Soft Oat）左侧栏，包含 [BRAND]、[HOUSEHOLD_NAME]、4 个导航链接、快捷“+ Log Care”按钮和即时当前宠物卡片。
   布局：全视口原生 Web 应用外壳（100dvh，零手机边框模型，零水平溢出）。
   动效：切换当前宠物时，头像圆环过渡清晰利落。
2. **首页概览：当前宠物聚焦、下次到期护理与紧急兽医卡片** — 顶部聚焦卡片展示当前宠物的影棚肖像（./images/pet-milo.webp、./images/pet-nori.webp 或 ./images/pet-pippa.webp）、品种、体重、微芯片等宽徽章，以及每日护理进度环（例如“4 / 5 Today”）。下方：“Up Next”紧急疫苗与跳蚤/蜱虫提醒卡片，带一键“Mark Done”按钮、快速日常预览，以及清晰的紧急兽医卡片，显示 [PRIMARY_VET]、[EMERGENCY_PHONE]（点击复制并反馈）、诊所营业时间和过敏警示条。
   布局：移动端自适应单列堆叠 → 桌面端 12 列分栏工作区（7 列聚焦 + 提醒 / 5 列快速清单 + 紧急兽医卡片）。
   动效：任务完成时进度环平滑扫过。
3. **健康记录：交互式疫苗台账与 SVG 体重趋势图** — 所选宠物的完整 Health 视图。顶部：可筛选的疫苗与预防性护理台账（All、Due Soon、Completed），涵盖核心疫苗（Rabies、DHPP / FVRCP）、跳蚤与蜱虫、心丝虫和牙科检查——每行支持一键“Mark Done”（移动状态并更新上次接种间隔）以及“+ Add Health Record”抽屉。底部：交互式 SVG 体重趋势图，将最近 6 次称重绘制在宠物健康目标范围带内，并配有内联“Log New Weight (kg)”输入框，可实时更新 SVG 曲线并持久化到 localStorage。
   布局：桌面端双栏均衡分栏；移动端整洁垂直卡片。
   动效：SVG 体重路径动画更新与记录状态过渡。
4. **日常护理清单、可编辑护理笔记与宠物目录** — Daily 标签页将温暖的编辑式生活方式图像（./images/care-bowls.webp、./images/care-leash.webp）与可交互的早晨和晚间流程（Feeding、Fresh Water、Walk / Enrichment、Dental Chew、Supplements）配对，支持点击切换勾选、“Reset Today”按钮，以及内联可编辑护理与保姆笔记编辑器（自动保存到 localStorage，并显示“Saved”胶囊）。Pets 标签页列出全部 3 只家庭宠物及完整影棚卡片（外加 ./images/care-nap.webp 氛围横幅）、可编辑的过敏/饮食标签，以及“+ Add Pet”模态框，可立即将新宠物档案添加到多宠物切换器。
   布局：桌面端宽敞 2 列网格；移动端整洁触控友好卡片。
   动效：触感复选框勾选与自动保存确认徽章。

## 资源
- 图片：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/pet-milo.webp 下载到 public/images/pet-milo.webp —— 温暖自然光棚拍肖像，一只欢快的金毛寻回犬戴着素色编织鼠尾草色项圈，背景为柔和的燕麦色亚麻布（Milo 档案）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/pet-nori.webp 下载到 public/images/pet-nori.webp —— 温暖自然光棚拍肖像，一只安静的蓝灰色英国短毛猫，琥珀色眼睛，端坐在柔和的奶油色灰泥背景前（Nori 档案）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/pet-pippa.webp 下载到 public/images/pet-pippa.webp —— 温暖自然光棚拍肖像，一只机敏的巧克力色与黄褐色迷你腊肠犬戴着素色陶土色项圈，背景为温暖的沙色（Pippa 档案）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/care-bowls.webp 下载到 public/images/care-bowls.webp —— 阳光下的极简摄影，两只哑光奶油色粗陶宠物食盆与水盆放在浅橡木架上（Daily Feeding 页头）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/care-leash.webp 下载到 public/images/care-leash.webp —— 温暖编辑风格静物摄影，一条盘绕的编织鼠尾草色棉绳狗牵引绳，配实心拉丝黄铜扣，放在浅色木凳上（Daily Walks 卡片）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/0eefa843-f237-47b8-8cb4-8004388afe73/care-nap.webp 下载到 public/images/care-nap.webp —— 温馨阳光下的编辑风格摄影，一只姜黄色虎斑猫安睡在厚实的燕麦色羊毛针织毯上，沐浴着温暖的晨光（Pets 目录横幅）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图标：lucide-react（ISC），用于 home、heart-pulse、check-square、paw-print、syringe、phone、scale、plus 和 copy 图标。
- 字体：通过 @fontsource/plus-jakarta-sans、@fontsource/fraunces 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 绝不要用假的手机边框、刘海或设备模型外框把应用包起来——浏览器视口本身就是应用。
- 不要做出医疗诊断或处方剂量方面的声明；所有提醒都要明确表述为个人护理记录追踪。
- 不要以空的宠物名册开始——首次绘制时就要预置全部 3 只宠物，并带有完整、真实的记录。
- 不要在应用任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——所有导航都要干净地保持在应用内。
- 不要加载外部 CDN 字体、外部图片 URL 或后端 API；dist/ 中不要有 source maps。
- 不要在卡片或页脚上显示版权年份或具体日历年（使用相对时间间隔，如 'Due in 12 days' 或 'Every 12 months'）。

---
— Prompt by VibeFather · https://vibefather.ai/t/pet-care-vaccine-tracker-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
