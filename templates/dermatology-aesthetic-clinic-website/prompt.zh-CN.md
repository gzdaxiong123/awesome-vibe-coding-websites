> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 皮肤科美容诊所网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个宁静、富有建筑感的编辑风格网站，[BRAND] 是位于 [CITY] 的一家现代医学与美学皮肤科诊所。网站以一幅阳光洒落的洞石圣所主视觉照片开篇（绝不使用面部特写，也绝不使用无菌的蓝色临床图库素材），配以沉稳的 Fraunces 衬线展示字体、即时的预约入口，以及关键的临床信任标识。网站包含一个可筛选的疗程目录，覆盖 5 类患者关切（屏障与敏感（Barrier & Sensitivity）、肤色与澄净（Tone & Clarity）、肤质与焕新（Texture & Renewal）、预防性皮肤检查（Preventive Skin Checks）、舒缓植物面部护理（Calm Botanical Facials）），并清晰标注每次疗程时长、典型恢复期指标和透明的起步价；一个交互式 4 步咨询准备测验（主要关切、敏感度画像、恢复期偏好、偏好节奏），会综合生成一份个性化讨论清单，患者可打印或直接附到预约中；一份透明的价格与会员明细账；带有环境肖像的委员会认证专家编辑档案；一个阳光洒落的诊所圣所画廊；以及一个以 localStorage 持久化的流畅在线咨询预约抽屉。

- 受众：现代皮肤科诊所、皮肤健康诊所、医疗水疗中心和寻求精致建筑感信誉的美学医师。
- 目标：建立平静的临床权威感，以完全透明的方式揭开疗程选项与费用的面纱，并轻松引导访客预约初次皮肤咨询。
- 语调：从容不迫、以证据为根基、建筑般的温暖、有尊严的清晰——严格杜绝奇迹治愈宣称或激进的术前术后炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600、italic）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有文案、变量默认值、跨 5 个关注点筛选的 8 种治疗方案、4 步咨询准备测验逻辑、透明定价层级、专家简介和预约时间窗口集中到 src/content.ts 中。
  - 将所有 6 张生成的编辑照片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 诊所名称（默认：“Verbena Dermatology”）。虚构的现代皮肤科诊所名称
- [CITY] — 诊所所在城市（默认：“Portland, Oregon”）。城市及州或地区
- [HERO_HEADLINE] — 主视觉编辑式标题（默认：“Evidence-led dermatology inside a calm architectural space.”）。6-10 个词、沉稳的诊所标题
- [CONSULTATION_FEE] — 初次咨询费（默认：“$185”）。透明的初次咨询价格
- [CONTACT_EMAIL] — 患者礼宾邮箱（默认：“care@verbenaderm.example”）。虚构的诊所联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/dermatology-aesthetic-clinic-website（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色
- 深植物松绿（Deep Botanical Pine）`#16302A` — 标志性深色静谧区块（咨询问卷阶段、主 CTA 与深色点缀）
- 暖雪花石膏（Warm Alabaster）`#F6F2EA` — 主日光编辑画布
- 洞石沙色（Travertine Sand）`#EAE2D4` — 抬升表面面板、疗程台账与建筑式框架
- 陶土红（Terracotta Clay）`#C96A4B` — 精致触感点缀，用于激活筛选、停工期徽章与咨询步骤
- 鼠尾草雾（Sage Mist）`#4E6B60` — 次级元数据标签与细微分隔线（已通过 AA 校验）
- 浓缩咖啡墨（Espresso Ink）`#1B231F` — 暖雪花石膏上的主高对比度排版

### 字体排印
- 编辑式标题与诊所叙事：Fraunces（OFL），字重 400/500/600
- 简洁临床正文与预约 UI：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 疗程时长、透明定价与诊所营业时间：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：共享 1240px 最大宽度建筑式网格；明亮的暖雪花石膏（#F6F2EA）编辑流，由浓郁的深植物松绿（#16302A）咨询准备问卷静谧区穿插点缀，形成鲜明的视觉节奏。
- 圆角：柔和的建筑式转角（8px-14px），搭配清晰的 1px 石质细线（#D8CEBE）与精致的胶囊形筛选按钮。
- 动效：按皮肤问题筛选疗程时，平滑的标签指示器与错落的卡片交叉淡入。
- 动效：4 步咨询准备问卷中，触感进度条与柔和的步骤过渡。
- 动效：清晰的滑入式预约确认抽屉；所有动效均遵循 prefers-reduced-motion。
- 图像：六张风格统一的建筑日光摄影：日光洞石接待静谧区主视觉、极简疗程套房、无标签磨砂药剂配方静物、静谧橡木咨询休息室，以及两张温暖的环境专家肖像（虚构人物，无紧致特写面部）。

## 页面与区块
### [BRAND] — 现代皮肤科与皮肤健康 · [CITY] (`index.html`)
1. **静养所顶部导航** — 左侧：极简植物拱形 SVG 徽标 + [BRAND] Fraunces 衬线字标。中部：简洁锚点链接（#treatments 治疗项目、#prep-quiz 咨询准备测验、#pricing 价格、#specialists 专家、#sanctuary 静养所）。右侧：透明底 'Consultations from [CONSULTATION_FEE]' 等宽字体标签（桌面端）以及深植物松绿（Deep Botanical Pine）'Book Consultation' CTA，点击打开预约抽屉。
   布局：粘性 72px 页头，对齐 1240px 容器，置于半透明暖雪花石膏（Warm Alabaster，#F6F2EA/92）底色上，配 1px 洞石（Travertine）细线分隔；简洁的移动端抽屉切换按钮。
   动效：利落的陶土红（Terracotta Clay）下划线悬停效果。
2. **建筑感静养所分栏主视觉** — 精致的非对称编辑式主视觉。左栏：等宽字体位置眉标（'BOARD-CERTIFIED DERMATOLOGY · [CITY]'）、沉稳的 Fraunces H1 标题（[HERO_HEADLINE]，clamp 40px-64px）、两句平静的理念文案，强调不赶时间的 45 分钟评估与透明诊疗、主 CTA 深植物松绿（'Book Initial Consultation'）+ 次级细线 CTA（'Take 60s Prep Quiz'），以及 3 条简洁的临床信任账目（'45-Min Unrushed Consults'、'Board-Certified Physicians'、'Published Transparent Fees'）。右栏：满幅带框的建筑感接待区照片（./images/hero-sanctuary.webp），左下角悬浮平静说明胶囊标签（'Pearl District Sanctuary · Mon–Sat'）。
   布局：12 栏编辑式网格（6 栏排版 + 6 栏 4:3/16:10 建筑感静养所照片，在 1440x900 下干净地收于首屏内）。在 390x844 移动端，干净堆叠，静养所照片紧接标题与 CTA 下方即可见。
   动效：微妙的暖色悬停取景框；零 opacity-0 滚动隐藏。
3. **可按关注点筛选的治疗目录** — 交互式目录，收录 8 项有循证依据的皮肤科与皮肤健康治疗，可按 6 个关注点胶囊标签筛选（'All Treatments'、'Barrier & Sensitivity'、'Tone & Clarity'、'Texture & Renewal'、'Preventive Skin Checks'、'Calm Facials'）。每张治疗卡片显示类别眉标、Fraunces 标题、简洁的平实英文说明（零治愈宣称）、等宽字体元数据行（时长，如 '45 min'；典型恢复期，如 'Zero downtime' 或 '24–48h mild redness'；透明费用，如 '$260'），以及一个 'Select for Consultation' 操作按钮，可在预约抽屉内预填该治疗项目。
   布局：1240px 暖雪花石膏（Warm Alabaster）区块，含横向可滚动筛选胶囊条与响应式 2 栏（或 3 栏）等高、洞石（Travertine）描边的治疗卡片。
   动效：利落的筛选胶囊过渡与激活态陶土色边框高亮。
4. **标志性交互式 4 步咨询准备测验** — 深植物松绿（#16302A）建筑感核心区块。引导潜在患者完成 4 个周到、零压力的步骤：(1) 主要皮肤关注点（屏障舒适、均匀肤色、温和质地焕新、年度皮肤检查），(2) 皮肤反应性画像（强韧、季节性敏感、高度反应性），(3) 偏好恢复窗口（仅零恢复期、周末轻度恢复可接受），(4) 护理节奏（单次季节性到访、季度预防计划）。完成后，渲染一份定制的个人讨论清单，含 2 个建议咨询话题、可向皮肤科医生提出的聪明问题、准备提示，以及一键 'Attach Checklist & Book Visit' 按钮，将其偏好直接带入预约抽屉（同时持久化到 localStorage，并提供干净的 Reset Quiz 选项）。
   布局：12 栏深植物松绿面板（5 栏平静编辑式引导 + 磨砂配方静物 ./images/formulations-glass.webp，7 栏暖雪花石膏交互式测验卡片，含步骤进度指示器）。
   动效：平滑进度条填充与利落的问题面板过渡。
5. **透明价格指南与静养所空间** — 暖雪花石膏与洞石沙（Travertine Sand）上的两部分编辑式透明区块。上部：交互式费用表标签页（'Medical & Diagnostic'、'Aesthetic & Light'、'Barrier Facials'），显示简洁的表格行，含治疗名称、单次时长、包含内容与确切公布费用（无隐藏附加项，并明确注明诊断咨询起价 [CONSULTATION_FEE]）。下部：建筑感双图画廊，展示宁静的治疗套房（./images/treatment-suite.webp）与橡木镶板咨询休息室（./images/consultation-lounge.webp），配平静的空间说明。
   布局：1240px 容器：简洁描边价格账目表位于 12 栏建筑感画廊之上（5 栏 4:3 治疗套房 + 7 栏 16:9 咨询休息室）。
   动效：利落的标签下划线滑动。
6. **委员会认证专家与在线预约流程** — 上部：2 个宽裕的横向编辑式专家档案，以温暖的环境肖像为锚：Dr. Linnea Chen, MD, FAAD（./images/doctor-portrait-1.webp — 医学与屏障皮肤科，12 年临床实践）与 Dr. Henrik Lindstrom, MD（./images/doctor-portrait-2.webp — 程序性与预防性皮肤健康，15 年临床实践），各含资质、使用语言、护理理念引语，以及 'Request with Dr. ...' 按钮。下部：内嵌且可通过抽屉访问的在线咨询请求面板，访客可选择专家、关注领域（从目录或测验自动填充）、偏好日期与上午/下午时段、输入虚构联系方式，并即时获得一份平静的预约参考凭证，持久化于 localStorage。
   布局：1240px 区块：2 栏专家编辑式卡片（3:4 肖像旁配简介），后接洞石沙（Travertine Sand）咨询请求工作室卡片。
   动效：即时确认凭证揭示，配微妙的松绿对勾。
7. **平静诊所页脚** — [BRAND] 字标、[CITY] 诊所地址、[CONTACT_EMAIL]、周一至周六咨询时间、清晰的非急诊医疗声明，以及 #section 链接。严格零 VibeFather 水印或日历年份。
   布局：紧凑的 3 栏深植物松绿（#16302A）页脚。
   动效：无。

## 资源
- 图片：将 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/hero-sanctuary.webp 下载到 public/images/hero-sanctuary.webp —— 阳光洒落的建筑感皮肤科接待圣所，配有凹槽洞石接待台、石灰抹灰墙面和橄榄树（Hero）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/treatment-suite.webp 下载到 public/images/treatment-suite.webp —— 宁静、阳光充足的临床治疗室，配有浅色橡木木作、亚麻座椅和柔和的磨砂窗光（Sanctuary gallery）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/formulations-glass.webp 下载到 public/images/formulations-glass.webp —— 编辑风格静物：无标签磨砂琥珀玻璃安瓿与陶瓷器皿置于温暖洞石之上（Consultation Prep Quiz）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/consultation-lounge.webp 下载到 public/images/consultation-lounge.webp —— 静谧的咨询休息室，配有浅色橡木桌、温暖圈绒椅、石灰岩壁龛和亚麻薄纱日光窗帘（Sanctuary gallery）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/doctor-portrait-1.webp 下载到 public/images/doctor-portrait-1.webp —— 环境编辑风格肖像：虚构的女性皮肤科医生身着深鼠尾草色临床亚麻外套，站在阳光充足的洞石走廊中（Specialist 1）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/3c56a1aa-1e88-4474-80c8-a121cb4ef23c/doctor-portrait-2.webp 下载到 public/images/doctor-portrait-2.webp —— 环境编辑风格肖像：虚构的男性皮肤科医生身着象牙色临床夹克，位于浅色橡木咨询室内（Specialist 2）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图标：lucide-react（ISC），用于 calendar、clock、sparkles、check、shield、filter、arrow 和诊所营业时间图标。
- 字体：通过 @fontsource/fraunces、@fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做
- 不要做出医疗治愈声明、保证结果的承诺，或展示侵入性临床皮肤特写前后对比。
- 不要在 hero 区域放置紧凑的面部特写照片。
- 不要在网站任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印/提及。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接必须是 '#section' 或 './index.html'。
- 不要用 clip-path 或 opacity:0 隐藏区块以等待滚动观察器。
- 不要加载 CDN 字体、外部图片 URL 或后端 API；dist/ 中不要有 source maps。
- 不要在卡片或页脚上显示版权年份或具体日历年。

---
— Prompt by VibeFather · https://vibefather.ai/t/dermatology-aesthetic-clinic-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
