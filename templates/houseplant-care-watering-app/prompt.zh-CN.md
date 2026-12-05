> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 室内植物养护浇水应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款为 [BRAND] 打造的温暖、阳光充足的响应式室内植物养护日程 PWA——绝不套在虚假的手机边框里（视口本身就是应用：移动端 <768px 时使用 4 标签底部导航栏，分别为 Today / My Plants / Guide / Journal；平板与桌面端 >=768px 时使用自适应左侧植物栏 + 宽敞的分栏详情工作区）。打开后立即进入内容充实的 Today Care Queue（今日养护队列），以风格统一的黄金时刻室内植物摄影为锚点（6 个各具特色的公寓植物样本：Monstera Deliciosa、Olive Standard Tree、Fiddle Leaf Fig、Silver Satin Pothos、Terracotta Rubber Plant 和 String of Pearls），并按房间分组（Sunlit Living Room、East Bedroom、Kitchen Sill、Studio Shelf）。用户可勾选或滑动完成逾期与今日到期任务（Water、Mist、Fertilize、Rotate），以推进实时更新的 Botanical Care Progress Ring（植物养护进度环），按房间或光照水平筛选植物，查看各物种的 Water / Light / Humidity / Soil Moisture 指南，在 Growth Journal（生长日志）中记录新叶或修剪笔记，并通过底部抽屉式弹窗添加自定义植物——每一次状态变更都干净地持久化到 localStorage 中。

- 受众：室内植物收藏者、生活方式应用开发者、独立移动 PWA 构建者，以及室内植物品牌。
- 目标：交付一款触感十足、平静、适合日常使用的移动优先植物应用，将 Kinfolk 级别的室内植物摄影与真正令人满足的浇水追踪相结合。
- 基调：温暖阳光公寓般的平静，陶土与叶片的触感清晰——零杂乱游戏化徽章或冷冰冰的实用表格。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、600）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有变量默认值、6 株与照片一一对应的、内容丰富的室内植物、浇水/喷雾时间表、4 个公寓房间、物种养护档案以及初始生长日志条目存储在 src/content.ts 中。
  - 将所有 6 张生成的阳光室内植物照片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 应用名称（默认：“Leafwell”）。虚构的室内植物养护 PWA 名称
- [HOME_NAME] — 家庭花园标题（默认：“Westside Apartment”）。默认家庭或温室的标签
- [OWNER_NAME] — 植物养护者名字（默认：“Clara”）。虚构的问候名字
- [SEASON_MODE] — 当前季节节奏（默认：“Spring Growth”）。季节性浇水计划模式
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/houseplant-care-watering-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 温室松绿（Greenhouse Pine）`#1A3A2B` — 左侧桌面导航栏、激活状态胶囊标签、主要操作按钮与养护进度环
- 阳光羊皮纸（Sunlit Parchment）`#F7F3EB` — 温暖日光感的主应用画布
- 燕麦亚麻卡片（Oat Linen Card）`#EFE9DC` — 悬浮植物卡片、房间筛选标签与桌面端详情面板
- 陶土红（Terracotta Clay）`#C86442` — 浇水逾期指示、花盆暖色点缀与喷雾提示
- 晨露鼠尾草（Morning Dew Sage）`#4E7A61` — 已完成浇水的对勾、湿度计与健康叶片指示
- 壤土炭黑（Loam Charcoal）`#1A221D` — 阳光羊皮纸背景上的主高对比度字体颜色

### 字体排印
- 问候标题、植物昵称与植物学标题：Fraunces（OFL），字重 400/600
- 应用界面控件、日程与养护笔记：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 浇水间隔、湿度百分比、英尺烛光与日志日期：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：真正的 3 断点响应式 PWA 外壳：移动端（<768px）全宽滚动信息流，配固定 64px 四标签底部导航（触控目标 >=44px）与底部抽屉；桌面端（>=768px）固定 240px 温室松绿左侧栏 + 双栏流式主花园视图与常驻右侧植物详情面板。
- 圆角：柔和的有机植物学框架（14px-20px 卡片、全胶囊形房间标签与浇水操作），配以细微的 1px 暖陶石分隔线。
- 动效：标记植物已浇水时，呈现令人满足的圆形 SVG 进度环填充与水滴涟漪弹跳。
- 动效：在 Today、My Plants、Guide 和 Journal 之间平滑切换标签，以及利落的底部抽屉 Add-Plant 抽屉；遵循 prefers-reduced-motion。
- 图像：六张风格统一的阳光公寓室内植物照片，以一致的晨光编辑风格拍摄：奶油色陶瓷花盆中的 Monstera、陶土盆中的室内 Olive 树、浅橡木窗台上的 Fiddle Leaf Fig、胡桃木搁板上的垂吊 Silver Satin Pothos、石陶器皿中光亮的 Rubber Plant，以及亚麻窗帘旁层叠垂落的 String of Pearls。

## 页面与区块
### [BRAND] — [HOME_NAME] · 室内植物养护日程（`index.html`）
1. **自适应 PWA 导航外壳（移动端底部标签栏 / 桌面端左侧导航栏）** — 4 个核心应用视图：(1) 今日（每日浇水与喷雾清单 + SVG 进度环），(2) 我的植物（按房间分组的可视化收藏画廊 + 搜索与房间胶囊标签），(3) 养护指南（跨物种的交互式光照/湿度/土壤诊断筛选器），(4) 日志（按时间顺序的叶片生长记录，带快速笔记编辑器）。另有一个醒目的“+ 添加植物”按钮，打开响应式模态框/底部抽屉。移动端（<768px）渲染干净的固定底部标签栏，点击目标 >=44px；桌面端（>=768px）渲染温室松绿（Greenhouse Pine，#1A3A2B）左侧边栏，显示 [BRAND]、[HOME_NAME]、[SEASON_MODE] 切换（“Spring Growth”与“Winter Rest”调整养护节奏标签）以及导航链接。严格零虚假手机边框。
   布局：全视口响应式应用外壳（在 390x844 和 1440x900 下零水平溢出）。
   动效：利落的激活胶囊滑动。
2. **今日浇水与喷雾队列（默认激活视图）** — 顶部温室横幅卡片：温暖问候（“Good morning, [OWNER_NAME]”）、实时 SVG 养护进度环（例如“3 of 6 tasks complete today”）、房间筛选胶囊（“All Rooms”、“Living Room”、“Bedroom”、“Kitchen”、“Studio”），以及一键“Water All Due”/“Reset Demo Day”实用工具。下方：分组的逾期（陶土色（Terracotta Clay）强调）和今日养护卡片，展示每株植物的专属照片缩略图、昵称与拉丁学名、房间标签、操作徽章（Water 250ml / Mist Leaves / Rotate 90°），以及触感式“Mark Watered”/滑动完成胶囊按钮，动画过渡到完成状态并更新 localStorage。在桌面端，点击任何植物会在右侧分屏窗格中打开其丰富的养护与湿度检查器。
   布局：移动端：单列宽敞卡片；桌面端：12 列分屏（7 列今日养护队列 + 5 列粘性选中植物养护检查器，含大尺寸 4:3 植物照片、土壤湿度滑块和未来 7 天日程条）。
   动效：平滑的 SVG 环形进度插值和庆祝性水滴对勾。
3. **我的植物收藏与房间画廊** — 可筛选的可视化网格，所有 6+ 株植物与其照片一一对应（./images/plant-monstera.webp、./images/plant-olive.webp、./images/plant-fiddle.webp、./images/plant-pothos.webp、./images/plant-rubber.webp、./images/plant-pearls.webp），带房间标签页、快速搜索输入和健康徽章（“Thriving”、“Thirsty Today”、“New Leaf”）。点击任何植物打开其完整养护详情卡，显示盆径、土壤混合物、浇水节奏、上次浇水时间戳，以及快速“Water Now”或“Log Growth Note”按钮。
   布局：移动端 2 列网格，桌面端主工作区内 3 列画廊。
   动效：悬停时微妙的照片缩放。
4. **物种光照与湿度养护指南** — 交互式植物参考，用户可按光照水平（“Bright Direct”、“Bright Indirect”、“Low-Light Friendly”）和宠物安全（“Pet Safe”、“Keep Elevated”）筛选植物。显示清晰的可视化仪表条，用于光照强度、湿度偏好（%）、土壤干燥阈值和季节性施肥节奏。
   布局：筛选条位于干净的 2 列植物指南卡片上方，卡片带等宽环境规格。
   动效：利落的仪表条显现。
5. **生长日志与添加植物底部抽屉** — 日志视图：养护里程碑时间线（“Unfurled 4th fenestrated leaf on Monstera”、“Repotted Olive Tree into 28cm terracotta”、“Trimmed trailing Pothos vines”），外加内联编辑器，可追加标记到任何植物的新观察（持久化在 localStorage 中）。添加植物模态框/抽屉：让用户直接向今日和我的植物添加自定义植物（名称、物种、房间、浇水间隔天数、光照水平、照片预设选择器）。
   布局：干净的时间顺序日志流，带植物缩略图 + 可访问的模态框/底部抽屉用于添加植物。
   动效：平滑的抽屉显现和即时列表插入。

## 资源
- 图片：下载 https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-monstera.webp 到 public/images/plant-monstera.webp —— 茂盛的龟背竹（Monstera deliciosa），置于哑光燕麦色陶瓷花盆中，沐浴在公寓清晨的金色阳光里（植物 1）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-olive.webp 到 public/images/plant-olive.webp —— 造型感十足的室内盆栽橄榄树，置于手工制作的暖色赤陶盆中，旁边是阳光照射的石灰抹灰墙（植物 2）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-fiddle.webp 到 public/images/plant-fiddle.webp —— 健康的琴叶榕，置于编织炻器花盆中，立在浅色橡木地板上，靠近一扇薄亚麻窗帘的窗户（植物 3）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-pothos.webp 到 public/images/plant-pothos.webp —— 垂坠的银斑绿萝，从暖色胡桃木墙面搁板上一个哑光鼠尾草色炻器花盆中优雅垂落（植物 4）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-rubber.webp 到 public/images/plant-rubber.webp —— 光泽深酒红色的橡皮树（Ficus elastica），置于有纹理的洞石陶瓷花盆中，放在阳光照射的厨房台面上（植物 5）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/203567dd-4a1c-4077-a870-e59da9a4fbec/plant-pearls.webp 到 public/images/plant-pearls.webp —— 垂坠的珍珠吊兰多肉，从小型无釉赤陶盆中溢出，放在明亮的阳光窗台上（植物 6）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图标：lucide-react（ISC），用于 droplet、sun、wind、leaf、book-open、calendar、plus、check 和 home 图标。
- 字体：通过 @fontsource/fraunces、@fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 绝不要在应用周围绘制假的智能手机边框、刘海或设备模型框架——视口本身就是响应式 PWA。
- 首次访问时不要加载空的 Today 队列或空集合；预先填充全部 6 株植物，并配上真实的日程安排。
- 不要在网站的任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印/提及。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接都必须是 '#section' 或 './index.html'。
- 不要加载 CDN 字体、外部图片 URL 或后端 API；dist/ 中不要有 source maps。
- 不要在卡片或页脚上显示版权年份或具体日历年。

---
— Prompt by VibeFather · https://vibefather.ai/t/houseplant-care-watering-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
