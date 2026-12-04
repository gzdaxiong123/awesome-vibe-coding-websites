> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 互动吉祥物世界落地页

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个产品落地页，[BRAND] 就是 [PRODUCT]，把它做成一座微小的活岛屿，完全用 Canvas 2D 以代码绘制并制作动画（不使用任何图片文件）。首屏是整座岛屿，采用故事书配色，标题漂浮在海面上。一个名为 [MASCOT_NAME] 的原创圆形吉祥物会走到访客点击或轻触的任何位置，岛上的五座建筑就是页面的各个区块：一间工坊（Features）、一个市集摊位（Pricing）、一座灯塔（Changelog）、一座图书馆（Docs）和一间邮局（newsletter sign-up）。走进一扇门，就会以真实 DOM 面板的形式打开该区块。第二个页面 classic.html 以普通滚动页面的形式展示相同内容。以下所有文案都是按默认变量值撰写的；如果变量值发生变化，就要重写每一个标题、功能、方案、更新日志条目、指南和标签，使其契合新产品，并将全部内容保留在一个内容文件中。

- 受众：[AUDIENCE]，他们从社交帖子或发布帖来到页面，使用的可能是手机或笔记本电脑。他们会在几秒内判断这个产品是否有品味，因此页面必须在他们触碰任何东西之前就显得完整，并在他们一动手时就给予回报。有些人永远不会走到任何地方：他们需要菜单和经典页面同样好用。
- 目标：让访客记住 [BRAND]，至少探索一座建筑，然后要么按下 [PRIMARY_CTA]（它会导向方案页面），要么在邮局留下邮箱。这个充满玩趣的世界绝不能妨碍阅读功能、价格或文档。
- 语气：温暖、简短、带一点冷幽默。听起来像一支真正在交付产品的小团队：具体的数字、简短的句子、只在标题里出现轻度的岛屿双关，绝不用婴儿腔，也绝不吹嘘。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：原生 CSS
- 库：vite 5（MIT）、typescript 5（Apache-2.0）、lucide（vanilla 包）（ISC）、@fontsource-variable/fraunces（OFL-1.1）、@fontsource-variable/nunito（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 搭建：
  - 使用 Vite vanilla-ts 模板脚手架。package.json 脚本：dev = vite，build = tsc && vite build，preview = vite preview。不使用框架、不使用游戏引擎、不使用物理或补间库：世界由纯 Canvas 2D 调用绘制，面板由纯 DOM 和 CSS 构成。
  - vite.config.ts：base 为 './'，build.outDir 为 'dist'，build.sourcemap 为 false，build.rollupOptions.input 配置两个入口，index.html 和 classic.html，均位于项目根目录。
  - 文件布局：src/content.ts（所有字符串、数字、方案、更新日志条目和指南，均带类型；还包括五个建筑标签）、src/main.ts（启动 index.html）、src/classic.ts（启动 classic.html）、src/sections.ts（五个函数，将 content.ts 转换为 Features、Pricing、Changelog、Docs 和 Newsletter 的 DOM；面板和经典页面共用，因此两者永远不会出现偏差）、src/panels.ts（对话框外壳、焦点陷阱、hash 路由）、src/world/loop.ts、camera.ts、map.ts、pathfind.ts、mascot.ts、buildings.ts、ambient.ts、daynight.ts、input.ts、src/styles.css（设计令牌、布局、面板样式、关键帧、减少动态效果规则）。
  - 字体：在两个入口文件中导入 '@fontsource-variable/fraunces/full.css'（full 文件包含 opsz、SOFT 和 WONK 轴）和 '@fontsource-variable/nunito'。CSS 中的字体族为 'Fraunces Variable' 和 'Nunito Variable'。标题使用 font-variation-settings 'SOFT' 100、'WONK' 1。font-display 保持 swap。
  - 图标：仅从 'lucide' 导入 Assets 下列出的图标，并在每次 DOM 渲染后调用 createIcons({ icons: {...} })；元素使用 data-lucide 属性。
  - 世界单位：岛屿布局在固定的 1600 x 1000 世界中。本提示词中的所有坐标均为世界单位；乘以相机缩放 s 得到 CSS 像素。海面绘制在整个画布上，因此世界矩形没有可见边缘。
  - 游戏循环：一个 requestAnimationFrame 循环。更新通过累加器以 1/60 s 的固定步长运行（每帧最多 5 步，多余时间丢弃）；绘制在最后两步之间插值位置。当标签页隐藏时在 visibilitychange 上暂停循环，返回时重置累加器。
  - 首帧：在启动期间同步绘制一个完整帧（海面、岛屿、路径、全部五个建筑、树木、码头、码头处的渡轮、出生点的吉祥物），在字体加载完成之前、任何动画计时器启动之前。在 HTML head 的 style 标签中将 html 和 body 背景设为 #3DA5D9，使页面在脚本运行前就是海色。任何地方都没有加载屏幕、启动画面、进度条或开始按钮。
  - Canvas 分辨率：后备存储 = CSS 尺寸 x r，其中 r 初始为 min(devicePixelRatio, 2)。保留最近 90 帧时间的滚动平均值；如果持续高于 20 ms，将 r 降低 0.25（不低于 1）并重新创建缓存层；同一次访问中不再提高。在 window resize 和 orientationchange 时以 100 ms 防抖调整大小。
  - 缓存层：所有不移动的内容（海面基色除外；岛屿沙地和草地、路径、广场、建筑主体、树干、码头、岩石）一次性渲染到两个离屏画布中，一个使用白天颜色，一个使用夜间颜色。每帧先绘制白天层，然后以 globalAlpha 等于夜间因子绘制夜间层。移动的内容（水线、泡沫、渡轮、海鸥、晾晒衣物、烟雾、树冠、吉祥物、灰尘、标记、光束、亮起的窗户）实时绘制在上层。在调整大小、分辨率变化以及 document.fonts.ready 解析时重建缓存一次，以便标志标签切换到展示字体。
  - 随机性：对所有散布位置（花朵、闪烁笔画、萤火虫）使用一个带种子的生成器（mulberry32，种子 7），使岛屿在每次加载时看起来相同。眨眼、小动作和阵风的计时器可以使用 Math.random。
  - Favicon 和标志标记：启动时将吉祥物的头部（同一个 drawMascot 函数，裁剪到身体、脸和头顶毛）绘制到 64 x 64 画布中，并通过 data URL 设置为 favicon；页头标志标记是一个以相同方式绘制的 28 px 画布。页面标题在 index.html 上为 '[BRAND] - [HEADLINE]'，在 classic.html 上为 '[BRAND] - Classic page'。

## 变量
- [BRAND] — 产品名称（默认："Skerry"）。显示在页眉字标、页面标题、面板文案和页脚中。一个简短的词效果最佳。
- [PRODUCT] — 产品是什么，用一个从句描述（默认："a notes app that keeps every thought as a plain text file you can link, search and sync"）。补全主视觉推介中 '[BRAND] is ...' 这句话。功能、套餐、更新日志和指南都会重写以与之匹配。
- [AUDIENCE] — 面向谁（默认："writers, students and tinkerers who think in scraps"）。决定文案的语气、客户引语和套餐描述。
- [MASCOT_NAME] — 吉祥物的名字（默认："Nib"）。用于提示标签、推介文案和几处友好语句。无论名字是什么，吉祥物的外观都严格保持既定规格。
- [HEADLINE] — 主视觉标题（默认："A small island for every loose thought."）。最多 8 个词；在桌面端以三行悬浮于海面之上。
- [PRIMARY_CTA] — 主按钮标签（默认："Start writing free"）。主视觉和页眉的按钮。它会引导吉祥物走向集市摊位并打开 Pricing。
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接指向 https://vibefather.ai/t/interactive-mascot-world-landing-page（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

## 设计
### 颜色
- 草绿（Grass）`#7BD389` — 岛屿的草地，精确硬编码。填充主视觉中的大部分陆地。更深的色调 #4FB36B 用于树冠、草丛和高原的阴影边缘。
- 海蓝（Sea）`#3DA5D9` — 整个页面背景和岛屿周围的水域，精确硬编码。更深的色调 #2C8BC4 用于波浪描边和渡轮的尾迹阴影；泡沫和波光描边为 #FFFFFF，70% 透明度。
- 沙色（Sand）`#FFE5A8` — 海滩环带、西侧沙嘴、小径和广场，精确硬编码。卵石点和木板阴影使用 #F2CE86。
- 珊瑚色（Coral）`#FF6F59` — 所有屋顶、灯塔条纹、摊位遮阳篷条纹、沙滩伞、吉祥物的脸颊、目标标记和主按钮背景（上面配 Ink 文字），精确硬编码。
- 墨蓝（Ink navy）`#1B2559` — 所有文字、世界中所有描边（2.5 世界单位，圆角连接，90% 透明度）、图标、面板后方 40% 透明度的遮罩。主视觉文字在白天使用 Ink。
- 奶油色（Cream）`#FFF6E3` — 面板和页头表面、建筑墙壁、吉祥物的脸部斑块、烟团、夜间的主视觉文字。稍深的奶油色 #F6E8C9 用于分隔线和输入框边框。
- 鸢尾紫（Iris violet）`#6C4BD8` — 吉祥物的身体，世界中仅此一处，因此它始终是最容易找到的东西。更浅的紫色 #8E73F0 用于其高光和毛簇尖端。在 DOM 中用于链接和聚焦的方案卡片。
- 万寿菊黄（Marigold）`#FFC233` — 吉祥物的围巾和脚、门、工坊齿轮、窗户灯光、悬停时的门阶辉光、每个可聚焦元素上的 3 px 聚焦环，以及“Most picked”标签。
- 夜间套装（Night set）`#2B2F77` — 在完全夜间时，海变为靛蓝 #2B2F77，草 #3E8C78，沙 #BFAE8C，屋顶 #C4506B，奶油色墙壁 #B9B6D6，窗户发光 #FFD76A。这些仅通过从精确的白天颜色交叉淡化达到；在完全白天时，没有任何东西给四种故事书颜色着色。

### 排版
- 展示字体：主视觉标题、面板标题、方案名称、价格、画布上的建筑招牌标签。始终使用 SOFT 100 和 WONK 1，使曲线保持圆润且略带古怪。标题字重 800，面板标题 700，价格 700 并使用表格数字。：Fraunces Variable（OFL），字重 600/700/800
- 文本和界面：推介语、正文、按钮、菜单、标签、输入框。正文 17 px / 1.55，字重 500，按钮和标签 700，眉题 800 大写 12 px，字距 0.08em。主视觉推介语为 20 px，字重 700。：Nunito Variable（OFL），字重 500/700/800

### 布局与动效
- 间距：8 px 网格。index.html 是单一固定屏幕（100dvh，无页面滚动）：画布填满它，DOM 浮在其上。浮动页头：56 px 高的奶油色胶囊，距顶部和两侧各 16 px，最大宽度 1180 px，居中。面板：桌面端 32 px 内边距，手机端 20 px，块与块之间 24 px，列表行之间 12 px。classic.html：1080 px 内容列，24 px 边距，桌面端区块之间 96 px，手机端 64 px。最小触摸目标 44 x 44 px。
- 圆角：处处圆角。面板 28 px，卡片和方案磁贴 20 px，输入框 14 px，按钮和标签完全圆角（999 px）。按钮有 2 px Ink 描边和硬质的 0 4 px 0 Ink 阴影，按下时收缩为 0 1 px，像被按下的玩具按钮。在画布中，建筑角以 8 个世界单位圆角，每条轮廓都使用圆角连接和端点。
- 动效：全局使用三种缓动，并在代码中命名：OUT = cubic-bezier(0.22, 1, 0.36, 1) 用于到达的元素，BACK = cubic-bezier(0.34, 1.56, 0.64, 1) 用于小弹跳，SINE = ease-in-out sine 用于任何循环的内容。除了巡航速度的渡轮和沿循环飞行的海鸥，没有任何东西线性移动。
- 动效：每个动效都向访客传达信息：脚步显示吉祥物要去哪里，挤压显示重量，标记显示目的地，发光的门阶显示可点击的内容，环境循环显示世界是活的。不要给本提示词未列出的任何东西添加旋转、漂浮或脉动。
- 动效：吉祥物行走：每秒 160 个世界单位。一步持续 0.40 s，有两个落脚点，间隔 0.20 s。起步：90 ms 的预备挤压（宽 1.10，高 0.90），然后速度在 0.18 s 内缓入。每一步：身体沿 |sin| 上升 5 个单位，在顶部拉伸为宽 0.96、高 1.05，然后在落脚时挤压为宽 1.07、高 0.93；缩放始终以脚为轴心并保持体积。身体向行进方向倾斜 4 度，抬起的脚上升 7 个单位并向前伸 9 个单位，手臂与脚相反各摆动 26 度。停止：速度在最后 36 个单位内缓出，然后在 320 ms 内从 1.10/0.90 稳定到 0.97/1.04 再到 1/1。
- 动效：跟随动作：围巾尾部和三撮头毛悬挂在阻尼弹簧上（刚度 90，阻尼 9）。行走时它们拖在后面，以约 4 Hz 摆动，吉祥物停止时它们摆过中心再回来。向左或向右转时，面部斑块在 120 ms 内以 OUT 滑过身体，而不是瞬间翻转。
- 动效：脚步尘土：每次落脚时，脚边出现两小团尘雾。每团是一个圆，半径从 3 增长到 7 个单位，向后漂移 12 个单位、向上 6 个单位，并在 420 ms 内以 OUT 从 80% 淡出到 0。尘雾在草地上为 Sand 色，在沙地上为 #F2CE86。存活数量绝不超过 24。
- 动效：眨眼：眼睛在 70 ms 内闭上，保持闭合 50 ms，在 100 ms 内睁开。每 2.6 到 5.4 s 随机眨眼一次；五次中有一次是双眨眼，间隔 140 ms。眨眼永不停止，包括行走时和打开的面板后面。
- 动效：待机：呼吸每 2.8 s 以 SINE 循环一次（呼吸顶部高 1.03，宽 0.985）。4 s 无输入后，每 4 到 7 s 播放一次小动作，随机选择且不会连续两次相同：环顾（眼睛向左滑 0.04u，保持 500 ms，向右，保持，回正；1.6 s）、小跳（下蹲 90 ms，跳 14 个单位，以稳定动作落地；450 ms）、挥手（靠近观众的手臂抬到 110 度并挥三次；1.2 s）。30 s 空闲后它打盹：眼睛变成两条短的下弯弧线，呼吸减慢到 4 s，一个小 Ink 色的 'z' 向上飘 24 个单位并每 1.8 s 淡出一次。任何输入都会以 200 ms 的 BACK 弹跳唤醒它。
- 动效：加载时，在第一帧之后：0.8 s 时吉祥物播放一次挥手，1.2 s 时提示标签上升 12 px 并在 300 ms 内以 OUT 淡入。主视觉文案和页头从不淡入；它们在第一帧就已存在。
- 动效：目标标记：一个 Coral 色圆环（半径 14 个单位，3 个单位描边），中心有一个小点，出现在吉祥物要去的地方。它以 BACK 在 220 ms 内从 0.4 弹到 1 缩放，然后每 900 ms 以 SINE 在 1 和 1.08 之间呼吸，到达时在 180 ms 内淡出。
- 动效：建筑：悬停建筑或聚焦其菜单项时，它在 160 ms 内以 OUT 上升 4 个单位，在门阶上点亮一个 Marigold 色椭圆环，并让招牌以 BACK 在 300 ms 内弹跳 6 个单位。进入门：吉祥物跳一次（250 ms），然后缩小到 0.6 并上升 14 个单位进入门口，同时在 260 ms 内淡出。离开：它在门阶上以 BACK 在 300 ms 内从 0.6 弹到 1。
- 动效：面板：遮罩在 200 ms 内淡入。桌面端面板上升 16 px 并在 280 ms 内以 OUT 从 0.96 缩放到 1；手机端是底部抽屉，在 320 ms 内以 OUT 从下方滑上。内部行上升 12 px 并在 240 ms 内淡入，错开 40 ms，最多错开 8 行。关闭耗时 180 ms，使用 ease-in。
- 动效：环境生命运行在独立计时器上（详情见环境生命部分）：海岸泡沫每 3.6 s，海面波光以 5 到 8 s 循环，渡轮约每 2 分钟，海鸥以 26、34 和 41 s 循环，晾晒衣物每 1.8 s 摆动，每 9 到 14 s 有阵风，烟囱烟每 0.9 s，树冠每 3 到 4 s 摆动，昼夜循环 160 s。
- 动效：减少动态效果（prefers-reduced-motion: reduce）：环境生命以宜人的固定姿势绘制一次且不播放动画（渡轮停泊在码头，三缕烟，海鸥原地不动，衣物悬挂），昼夜循环保持白天，除非访客按下太阳和月亮按钮（然后以 200 ms 淡入切换），没有尘土、挤压、倾斜或相机缓动，吉祥物沿路径以每 120 ms 40 个单位的短步移动，双脚交替。面板和提示标签只淡入（120 ms）。眨眼保留。
- 图像：任何地方都没有图像文件。世界是一幅扁平的故事书插画，由圆润形状和柔和 Ink 描边组成，用 Canvas 2D 绘制：地面从上方以轻微倾斜视角观看，建筑和树木正面绘制站在其上，物体按其底部 y 排序，以便吉祥物能在物体前面和后面穿过。填充是扁平的，每个物体最多一个较亮的高光形状和一个较暗的阴影形状；除了夜间光晕外没有渐变，没有纹理，没有像素艺术，除了每个站立物体下方 16% alpha 的柔和 Ink 椭圆外没有投影。DOM 借用同样的语言：奶油色表面、粗 Ink 描边、硬质玩具般的按钮阴影、每个面板顶部横跨的扇贝形 Coral 遮阳篷。图标是 Lucide 线条图标，2 px 描边，Ink 色。

## 页面与区块
### 岛屿（`index.html`）
1. **浮动页眉与菜单** — 左侧：标志图形（28 px 画布上的吉祥物头部）以及 Fraunces 700、22 px 的文字标志 '[BRAND]'。中间是始终可见的菜单：五个按钮 'Features'、'Pricing'、'Changelog'、'Docs'、'Newsletter'。右侧：一个文字链接 'Classic page'（指向 ./classic.html）、一个圆形太阳和月亮按钮（aria-label 'Switch between day and night'），以及一个小型 Coral 按钮 '[PRIMARY_CTA]'。在手机上，页眉只保留标志、文字标志、'Classic page' 链接和太阳月亮按钮；五个菜单按钮移到 底部停靠栏（dock），每个按钮上方是 Lucide 图标、下方是 12 px 标签：Hammer Features、Store Pricing、History Changelog、BookOpen Docs、Mail Newsletter。仅桌面端，右下角：一个很小的奶油色小片 '(c) [BRAND] Labs'，后面跟着可选的署名链接。
   布局：一个高 56 px 的奶油色胶囊，距顶部 16 px 浮动，最大宽度 1180 px，带 2 px Ink 描边和硬阴影 0 4 px 0 Ink。菜单按钮是纯文字胶囊，高 40 px，左右内边距 14 px。手机停靠栏是固定在底部的奶油色条，高 72 px 加上安全区内边距，五等分列。页眉和停靠栏是 DOM 顺序中位于 canvas 之前的真实按钮和链接，因此 Tab 会先到达它们。激活菜单或停靠栏项会立即打开该区块的面板，无需等待行走；面板背后，吉祥物会以 260 ms 的 BACK 弹出效果移动到该建筑的门阶处。
   动效：菜单按钮：悬停或聚焦时背景变为 Sand，世界中对应的建筑升起并点亮其门阶，就像访客正悬停在建筑本身上。太阳和月亮按钮以 OUT 缓动在 300 ms 内旋转 180 度切换图标，并在 1.5 s 内将昼夜循环移动到另一阶段的中间。
2. **海面上的主视觉文案** — 眉标小片（奶油色胶囊）：'Notes app for laptop and phone - version 2.6'。标题（h1）：'[HEADLINE]'，默认 'A small island for every loose thought.'。宣传语：'[BRAND] is [PRODUCT]. Walk [MASCOT_NAME] around the island to see what is inside.'。主按钮（Coral，Ink 文字）：'[PRIMARY_CTA]'；它会让吉祥物走向市场摊位，并在到达时打开 Pricing。次按钮（奶油色）：'See the workshop'；它会让吉祥物走向工坊并打开 Features。按钮下方的小注：'Free forever on one device. No account needed.'。画布底部中央附近的提示小片（手机上位于停靠栏上方）：在有鼠标的设备上 'Click anywhere and [MASCOT_NAME] walks there. Arrow keys work too.'；在触屏设备上 'Tap anywhere and [MASCOT_NAME] walks there.'。
   布局：这是直接浮在海面上的真实 DOM 文本，背后没有卡片。宽布局（视口宽度至少 900 px，且宽度至少为高度的 1.2 倍）：该块的左上角固定在世界坐标点 (72, 150)，宽 520 世界单位，因此它始终位于岛屿西北方的开阔水域，绝不覆盖陆地；标题字号为 62 x s px，限制在 34 到 76 px 之间（1440 x 900 时为 56 px，三行），行高 1.02，字重 800。窄布局（其他所有情况，包括 390 x 844）：该块位于页眉下方，左右边距 20 px；眉标、次按钮和小注隐藏，标题为 34 px，宣传语只显示第一句、19 px，主按钮为全宽、高 52 px；岛屿填满该块与停靠栏之间的区域。白天文字为 Ink。由夜间因子设置的 CSS 变量会在夜间因子超过 0.25 时将标题、宣传语和小注切换为 Cream（600 ms 颜色过渡），因此文案在任何时刻与海面的对比度至少为 3.5:1，在全白天和全夜间超过 5:1。按钮和小片始终保留自己的奶油色或珊瑚色背景。
   动效：文案没有入场动画：它必须在第一帧就存在。按钮按下时下沉 3 px，同时其硬阴影收拢（80 ms）。提示小片在 1.2 s 时出现，并在吉祥物首次以任何方式移动时用 400 ms 淡出；本次访问期间不再出现。
3. **岛屿地图与相机** — 一个全视口 canvas，aria-label 为 'Island map of [BRAND]. Use the menu to open a section, or open the classic page for a normal layout.'，并有一行 noscript 链接到 ./classic.html。岛屿，以世界单位计（1600 x 1000）。Sand 形状，一条平滑闭合曲线依次经过这些点：(700,250) (860,170) (1080,150) (1300,190) (1470,300) (1540,470) (1500,660) (1380,800) (1160,860) (900,850) (640,880) (430,870) (330,790) (400,700) (560,670) (650,560) (640,380)。其上的 Grass 形状，一条平滑闭合曲线经过：(720,270) (870,200) (1080,182) (1290,220) (1445,320) (1505,470) (1468,645) (1360,770) (1150,825) (900,815) (700,820) (640,700) (690,540) (675,390)。这在四周留下一圈沙滩，并在西南方留下一片沙嘴。用经过相邻点中点的二次曲线段绘制平滑曲线。广场：位于 (1040,650)、半径 66 的 Sand 圆，在 (1040,632) 处有一个五臂木制路标。小径，宽 34 单位、Sand 色、圆头端点并带少量 #F2CE86 卵石点，从广场通向各门阶：经 (900,672) 到 (770,654) 通往邮局；经 (930,520) 到 (860,404) 通往工坊；经 (1070,540) 到 (1090,464) 通往市场摊位；经 (1180,470) 和 (1300,420) 到 (1400,394) 通往灯塔；经 (1180,672) 到 (1300,654) 通往图书馆；以及从邮局门阶经 (660,770) 和 (530,840) 到 (470,864) 通往码头。码头：木板宽 26，从 (470,860) 到 (470,945)。景物：七棵棒棒糖树（半径 30 的圆形 #4FB36B 树冠，带较浅的 Grass 高光，短棕色树干），基座位于 (720,455) (980,262) (1240,262) (1450,520) (1330,725) (1150,772) (760,768)；一把 Coral 与 Cream 条纹沙滩伞，配 Sea-blue 毛巾，位于 (455,770)；晾衣绳，杆位于 (860,770) 和 (990,762)；浅水区三块灰蓝色岩石，位于 (300,690)、(1565,720) 和 (1200,925)；草地上远离小径的 14 簇带种子的微小 Cream 与 Coral 花朵。吉祥物起始于 (1040,690)，就在路标下方，面向观者。
   布局：宽布局：s = min(视口宽度 / 1600, 视口高度 / 1000)，世界居中，因此整个岛屿、全部五座建筑、码头和吉祥物一次性可见，相机永不移动（1440 x 900 时，s = 0.9）。窄布局：s = (视口高度 - 主视觉文案底边 - 100) / 740，限制在 0.5 到 0.85 之间（390 x 844 时约 0.6），世界 y 140 恰好置于主视觉文案下方，世界 y 880 恰好置于停靠栏上方，因此岛屿的完整高度始终可见；相机只横向平移，跟随吉祥物，x 以 1 - exp(-6 x dt) 缓动，并加以限制使视图保持在世界 x 280 到 1600 之间。在 390 px 屏幕上，第一帧显示吉祥物在广场，周围是工坊、市场摊位和图书馆。canvas 设置 touch-action none，页面不滚动。可行走地面是沙形内部的一切加上码头木板，减去建筑占地、树干（半径 14）、晾衣绳杆和路标。
   动效：指针移动：单击或轻点（指针按下与抬起在 10 px 和 400 ms 内）设置目的地。在世界范围内一次性构建 16 单位网格，标记可行走单元格，用 A*（8 方向，不切角）寻找路线，然后通过移除视线畅通的路径点来拉直路线。点击水面或障碍物会吸附到最近的可行走单元格。键盘移动：按住方向键或 WASD 时，吉祥物以行走速度直接移动，沿岸和墙滑动；这会取消任何指针目的地。如果主视觉按钮请求的行走耗时超过 3.5 s，则加速使其耗时 3.5 s。
4. **吉祥物 [MASCOT_NAME]** — 一个仅由此处数值定义的原创角色；不要基于任何现有吉祥物或游戏角色。设 u = 64 世界单位（身体宽度）。原点为双脚之间的地面；负 y 向上。身体：一个软糖形，底部平坦、顶部圆拱，宽 1.0u、高 0.90u，因此略宽于高；其底部位于 y = -0.08u，底角圆角半径为 0.30u，最宽处在 y = -0.40u，顶部为半椭圆，高 0.58u，达到 y = -0.98u。填充 Iris violet #6C4BD8，左上方有一个更浅的 #8E73F0 高光椭圆（0.22u x 0.11u，倾斜 30 度），以及 2.5 单位 Ink 描边。面部色块：一个 Cream 椭圆，宽 0.66u、高 0.46u，中心位于 (0.07u x f, -0.56u)，其中 f 从 -1（朝左）到 1（朝右）；所有面部部件随之移动。眼睛：两个实心 Ink 圆，半径 0.05u，相距 0.28u，位于 y = -0.60u，每个都有一个半径 0.017u 的白色高光，位于左上方。脸颊：两个 Coral 圆，半径 0.045u，80% alpha，相距 0.50u，位于 y = -0.50u。嘴：一个短而浅的 Ink 微笑，宽 0.09u，2 单位描边，位于 y = -0.47u；在跳跃和进入门时变为半径 0.035u 的小空心圆。无鼻子、无眉毛、无耳朵、无牙齿。围巾：一条 Marigold #FFC233 带，高 0.10u，缠绕在身体上，位于 y = -0.22u，在背离朝向的一侧有一个半径 0.055u 的圆结，以及两条尾巴，长 0.26u 和 0.19u，宽 0.075u，每条末端为燕尾缺口。手臂：两个紫色胶囊，宽 0.09u、长 0.20u，铰接于（正负 0.47u, -0.36u），向外静止 18 度。脚：两个 Marigold 圆角矩形，0.22u x 0.12u，相距 0.38u，在地面上，绘制在身体底部前方。头顶毛簇：三个圆润泪滴形毛簇，根部位于 (0, -0.96u)，长 0.20u、0.27u 和 0.17u，宽 0.09u，从垂直方向倾斜 -32、+6 和 +38 度，身体颜色，尖端更浅。地面阴影：一个 Ink 椭圆，0.80u x 0.20u，16% alpha。整个形象高约 1.25u。夜间，其下方地面上有一圈半径 90 单位的柔和 Marigold 光晕，25% alpha 乘以夜间因子。
   布局：由一个函数 drawMascot(ctx, state) 绘制，用于世界、页眉标志、favicon 和经典页面。绘制顺序：阴影、远侧手臂、毛簇、身体、围巾带（裁剪到身体）、面部色块、脸颊、眼睛、嘴、围巾结和尾巴、脚、近侧手臂。它按底部 y 与建筑和树木一起排序。吉祥物在垂直向上或向下移动时保持最后朝左或朝右的朝向。
   动效：行走循环、挤压与拉伸、围巾和毛簇的跟随动作、尘土、眨眼、呼吸、小动作和打瞌睡，完全按 Design motion list 中的时间执行。上述比例为静止姿势；挤压与拉伸从脚部缩放整个形象。
5. **五座建筑作为导航** — 每座建筑都有 Cream 墙壁、Coral 屋顶、底部有一个 Marigold 门或开口、门右侧有一个小木制路标，上面用 Fraunces 700 承载来自 content.ts 的标签（18 单位，Ink 在 Cream 木板上），以及夜间填充 #FFD76A 光的窗户。尺寸为世界单位中的宽 x 高；门位于底部中央。1) Workshop，标签 'Features'，门位于 (860,390)，190 x 150：一个宽棚屋，带三齿锯齿屋顶，左侧有一个冒烟的砖烟囱，一个宽大的开放门洞显示工作台剪影，门上方有一个 Marigold 齿轮。2) Market stall，标签 'Pricing'，柜台位于 (1090,450)，170 x 120：一个开放式木制摊位，下方是 Coral 和 Cream 条纹遮阳篷，边缘为扇贝形，柜台上三堆板条箱（一、二和三箱，呼应三个方案）以及一串小旗。3) Lighthouse，标签 'Changelog'，门位于 (1400,380)，底部宽 80、高 250：一个渐细的塔，有四条交替的 Coral 和 Cream 带、一个带栏杆的观景台、一个玻璃灯室和一个 Coral 顶盖。4) Library，标签 'Docs'，门位于 (1300,640)，210 x 160：一个石制正面，有四根柱子、三级台阶、一个带圆窗的 Coral 三角山花，以及展示书脊的高窗，书脊为调色板颜色的细竖条纹。5) Post office，标签 'Newsletter'，门位于 (770,640)，160 x 130：一个带 Coral 四坡屋顶和小烟囱的小屋，一个圆顶 Marigold 门带信件槽，旁边杆子上有一个 Sea-blue 邮筒，带一面小 Coral 信号旗，屋顶上有一面三角旗。
   布局：阻挡行走的占地范围（x 范围，y 范围）：workshop 770-950, 350-390；market stall 1010-1170, 414-450；lighthouse 1364-1436, 350-380；library 1200-1400, 596-640；post office 694-846, 600-640。门阶（触发点，每扇门前 14 单位）：workshop (860,404)，market stall (1090,464)，lighthouse (1400,394)，library (1300,654)，post office (770,654)。点击或轻触建筑绘制形状或其路标上的任意位置，会将吉祥物送到该门阶；到达后它进入，面板打开。用方向键走到门阶上并按 Enter 或 Space，或直接推门，效果相同。面板关闭后，该门不会再次触发，直到吉祥物移动超过 60 单位远，这样没人会被拉回去。
   动效：悬停、聚焦、进入和离开按 Design motion list 中的时间执行；指针在建筑和标志上变为手形。workshop 齿轮每 12 秒转一圈；摊位遮阳篷的扇贝形边缘每 2.4 秒波动 2 单位；post office 三角旗飘动；lighthouse 灯在白天每 6 秒闪烁一次。
6. **环境生命与昼夜循环** — 波浪：两条白色泡沫线跟随近岸沙形，在 6 到 18 单位外滑动并逐渐消失，以 3.6 秒 SINE 循环，第二条比第一条滞后半个周期。海面波光：16 条种子化的短波浪笔画，颜色为 #2C8BC4 和白色，分布在开阔水面上，每条上下浮动 4 单位，并在各自 5 到 8 秒循环中淡入淡出；hero copy 的框内没有。Ferry：一艘小船，白色船体、Cream 船舱带 Coral 屋顶和冒烟的 Marigold 烟囱。第一帧停泊在码头末端 (470,968)。6 秒后，它在 1.2 秒内缓缓离开，沿 y = 968 以每秒 60 单位向右航行，直到离开屏幕，等待 30 秒，以同样方式返回，停泊 8 秒，然后向另一方向重复；它每 2.2 秒上下浮动 2 单位，并拖出三条渐隐尾迹弧。Gulls：三只白色海鸥，每只两笔弯曲翅膀笔画，在以岛屿为中心、380 x 120 单位的椭圆上盘旋，周期为 26、34 和 41 秒；它们拍翅四次（每次 0.5 秒），然后滑翔 1.5 秒，每只在其下方 60 单位处投下 10% alpha 的小 Ink 阴影。Laundry：晾衣绳上有四件物品（一只 Coral 袜子、一条 Cream 床单、一件 Marigold 衬衫、一条 Sea-blue 毛巾）夹在顶部；它们下缘每 1.8 秒摆动 8 度，相位错开，每 9 到 14 秒一阵风将摆动缓升至 22 度，持续 1.5 秒再恢复。Smoke：workshop 烟囱每 0.9 秒释放一团 Cream 烟（post office 每 1.6 秒）；每团从半径 5 增长到 14，上升 60 单位，向右飘移 18 单位，并在 3.2 秒内以 OUT 从 70% 淡出到 0。Trees：树冠以 3 到 4 秒 SINE 循环向两侧摆动 2 单位，每棵有自己的相位。Day and night：一个循环持续 160 秒：白天 0 到 80 秒，黄昏 80 到 100 秒，夜晚 100 到 140 秒，黎明 140 到 160 秒；页面始终从第 0 秒开始。夜间因子 n 通过黄昏从 0 到 1，并通过黎明返回，使用 smoothstep 缓动。随着 n 上升，白天层交叉淡入夜晚层（海面到靛蓝 #2B2F77），窗户亮起，lighthouse 发出两束柔和 Marigold 光束，每 6 秒扫一整圈，八只种子化萤火虫在草地上飘动，一层淡淡的 Coral 红晕（n = 0.5 时 10% alpha，两端为 0）在黄昏和黎明温暖场景。白天，两片柔和云影（Ink 6% alpha）每 60 秒穿过岛屿。
   布局：所有环境对象位于 ambient.ts 中，每个都有自己的计时器，因此它们的循环彼此漂移，场景永不精确重复。亮起的窗户、光束和萤火虫用 alpha n 实时绘制；夜间其他所有内容来自缓存的夜晚层。Ferry 排序在水面之上、码头木板之下。
   动效：如所列。在减少动态效果下，此处每个项目都以固定姿势绘制一次：泡沫在中距离，ferry 停泊，gulls 放置在其循环的三个点上，laundry 垂直悬挂，每个烟囱上方三团烟，n = 0。
7. **区块面板** — 每栋建筑打开一个面板。每个面板包含：顶部边缘一条扇贝形 Coral 遮阳篷条；一个标明建筑名称的眉题（'The workshop'、'The market stall'、'The lighthouse'、'The library'、'The post office'）；一个 Fraunces 700、34 px 的标题；一行简介；下文描述的区块内容；一个带 Lucide X 图标的圆形关闭按钮（aria-label 'Close and return to the island'）；底部一个文本链接 'Read this on the classic page'，指向 ./classic.html 中对应的锚点（#features、#pricing、#changelog、#docs、#newsletter）。
   布局：每个面板是一个 div，带 role dialog 和 aria-modal true，由其标题标注，由 sections.ts 从 content.ts 渲染。桌面端：居中卡片，宽度 min(760 px, 92vw)，最大高度 80vh 并自带滚动，Cream 背景，2 px Ink 描边，28 px 圆角，硬阴影 0 8 px 0 Ink。手机端：底部抽屉，占视口高度的 88%，顶部圆角，带一个 40 x 5 px 的抓取条。其后方一层 40% 的 Ink 遮罩覆盖画布；世界在下方继续动画但忽略输入。打开时焦点移到标题上，焦点被限制在面板内，关闭时返回打开它的控件。Escape、关闭按钮和点击遮罩都能关闭它。面板打开时地址栏会获得一个 hash（#/features、#/pricing、#/changelog、#/docs、#/newsletter）；用这些 hash 之一打开 index.html 会立即显示该面板，吉祥物在该门阶上等待，后退按钮关闭面板。
   动效：打开、交错和关闭按 Design motion 列表中的时间执行。面板关闭时，吉祥物在门阶上重新弹出，面向观看者。
8. **Workshop 面板：Features** — 标题 'Built in the workshop'。简介：'Six tools, each one sharpened for speed.' 六张功能卡片，每张包含一个 Lucide 图标、一个标题和一两句话。Zap，'Capture in one keystroke'：'Press Ctrl or Cmd + Shift + N anywhere. A note opens in 0.2 seconds and files itself in today's inbox.' FileText，'Plain text, your folder'：'Every note is a .md file in a folder you choose. Open it in any editor, today or in thirty years.' Link2，'Links that go both ways'：'Type [[ to link two notes. Each one lists what points back at it, so ideas find their neighbors.' Search，'Search that keeps up'：'Find a phrase across 10,000 notes in 41 milliseconds, typos forgiven.' RefreshCw，'Sync we cannot read'：'End-to-end encrypted sync on up to 5 devices. Works fully offline and catches up later.' Sunrise，'The morning tide'：'Each day opens with three old notes washed back up, chosen from what you wrote about this week.' 然后是一个引用块：'I moved 4,200 notes in an afternoon and then stopped thinking about my notes app. That is the review.' 署名 'Imogen Achterberg, science writer'。最后是一个 Coral 按钮 'See the plans'，点击后关闭此面板并让吉祥物走向市场摊位。
   布局：桌面端卡片为两列网格，手机端为一列；每张卡片为 Cream 背景，2 px #F6E8C9 边框，20 px 圆角，20 px 内边距，图标位于 40 px Sand 圆形中。引用使用 Fraunces 600 斜体、22 px，左侧带 4 px Coral 竖线。
   动效：卡片使用面板交错动画。悬停时卡片的图标圆在 150 ms 内变为 Marigold。
9. **Market stall 面板：Pricing** — 标题 'Pick a crate'。简介：'Prices in US dollars. Switch or cancel whenever you like.' 一个双选项开关 'Monthly' 和 'Yearly (2 months free)'，默认选中 Monthly。三个方案。'Pebble'，$0，'For one device, forever.'：无限笔记和链接；你自己文件夹中的纯文本文件；完整搜索和晨潮；一台设备，无同步。按钮 'Download free'。'Cove'，$5 每月或 $48 每年，标签 'Most picked'，'For your phone, your laptop and the one in the drawer.'：Pebble 中的一切；5 台设备上的加密同步；90 天版本历史；可将任意笔记发布为网页。按钮 'Start 14-day trial'。'Harbor'，$9 每位成员每月或 $84 每位成员每年，'For small teams who share a notebook.'：Cove 中的一切；带每笔记权限的共享笔记本；评论和提及；管理控制台，一个工作日内回复。由于这是静态演示，每个方案按钮只在其下方显示一行：'Demo site: nothing was downloaded or charged.' 方案下方是三个问题的手风琴。'What happens to my notes if I stop paying?' - 'They stay on your devices as plain text files. Sync pauses; nothing is deleted or locked.' 'Is there a student discount?' - 'Yes. Cove is half price with a school email address.' 'Can I pay once instead?' - 'A lifetime Cove license is $120 and covers every 2.x release.'
   布局：桌面端三个方案卡片并排，手机端堆叠且 Cove 在最前。卡片：方案名 Fraunces 700、24 px，价格 Fraunces 700、44 px 并使用等宽数字，小号 '/ month' 或 '/ year' 用 Nunito，一行描述，带 Lucide Check 图标的列表，按钮。Cove 有 3 px Iris violet 描边，Marigold 的 'Most picked' 标签重叠在其顶部边缘。问题使用 details 和 summary 元素，带一个会旋转的 ChevronDown。
   动效：切换 Monthly 和 Yearly 时每个价格滚动：旧数字上滑 10 px 并淡出，新数字升起进入，220 ms，OUT 缓动。开关滑块在 180 ms 内滑动，OUT 缓动。Chevron 在 200 ms 内旋转 180 度。
10. **Lighthouse 面板：Changelog** — 标题 'Seen from the lighthouse'。简介：'What shipped lately, newest first.' 五条记录，每条包含一个版本号、一个日期标签、一个标签（New、Improved 或 Fixed）和两到三个要点。'2.6 Tidewater'，Nov 3，New，'The morning tide learns your week'：现在会从你最近 7 天接触过的主题中挑选旧笔记；按一个键将笔记推迟 30 天；修复了潮汐跳过标题中含 emoji 的笔记的问题。'2.5'，Oct 6，Improved，'Search is three times faster'：10,000 条笔记现在搜索耗时 41 ms，从 130 ms 降低；超过五个字母的单词允许拼写错误；结果保持你的滚动位置。'2.4'，Sep 8，New，'Publish a note as a page'：一键将任意笔记变为只读网页；随时取消发布，链接在一分钟内失效。'2.3'，Aug 11，Fixed，'Sync conflicts, sorted'：冲突的编辑并排保留而不是被覆盖；弱连接下同步重试而不耗尽电池。'2.2'，Jul 14，New，'Shared notebooks arrive on Harbor'：最多邀请 25 名成员；将每条笔记设为查看、评论或编辑。列表下方一个文本按钮 'Get these by post'，点击后关闭面板并让吉祥物走向邮局。
   布局：垂直时间线：左侧一条 3 px Coral 与 Cream 条纹线（呼应塔身的条纹），每条记录处有一个圆形 Marigold 灯点。版本号用 Fraunces 700，日期标签用小号大写 Nunito 800，标签为胶囊形（New 用 Grass，Improved 用 Sea，Fixed 用 Sand，均为 Ink 文字）。
   动效：记录使用面板交错动画；最新记录的灯点每 6 s 柔和发光，与灯塔的灯一致。
11. **Library 面板：Docs** — 标题 'The library'。简介：'Short guides. Most take two minutes.' 一个标注为 'Find a guide' 的筛选字段，输入时按标题缩小列表，无匹配时显示 'No guide by that name. Try sync or import.'。五个指南的手风琴，第一个默认展开。'Get started in three steps'（2 min）：1. 安装 [BRAND] 并为你的笔记选择一个文件夹。2. 按 Ctrl 或 Cmd + N 写下第一行；该行成为标题。3. 输入 [[ 将其链接到另一条笔记。'Keyboard shortcuts'（1 min），一个两列表格：快速捕获，Ctrl 或 Cmd + Shift + N；新建笔记，Ctrl 或 Cmd + N；搜索全部，Ctrl 或 Cmd + K；链接笔记，[[；切换清单，Ctrl 或 Cmd + L；打开今日潮汐，Ctrl 或 Cmd + T。'Bring your old notes'（3 min）：'[BRAND] reads any folder of .md or .txt files. Choose File, then Import folder, and point at it. Folder structure, tags and relative links are kept; attachments are copied into an assets folder.' 'Sync and backups'（2 min）：'Notes are encrypted on your device with a key only you hold. If you lose the key we cannot recover them, so print the 12-word recovery sheet. [BRAND] also keeps a zipped local backup every night for 30 days.' 'Publish a note'（1 min）：'Open a note, choose Share, then Publish. You get a read-only link. Edits appear within a minute; Unpublish removes the page.' 页脚行：'Stuck? Write to help@' 后接小写的 [BRAND] 和 '.example'，然后是 '. A person answers within one business day.'
   布局：筛选字段位于顶部，内部带一个 Lucide Search 图标。每个指南行显示一个小书脊色条（循环使用 Coral、Sea、Grass、Marigold、Iris violet）、标题，右侧为阅读时间。键名使用小号 Cream 键帽，带 2 px Ink 描边和 2 px 底部阴影。
   Motion：Guides 通过以 OUT 在 240 ms 内动画高度来打开和关闭；筛选会将不匹配的行在 120 ms 内淡出。
12. **Post office panel：Newsletter** — 标题 'The [BRAND] Post'。介绍：'One short letter on the first Monday of each month: what shipped, one workflow worth stealing, and nothing else. 4,180 readers, zero tracking pixels.' 一个表单，包含一个标签为 'Email address' 的字段（占位符 'you@example.com'）和一个 Coral 按钮 'Send me the Post'。该表单从不向任何地方发送任何内容：它仅在浏览器中检查值。空：'Add an email address first.' 不像地址：'That address looks unfinished. Check for an @ and a dot.' 有效：表单被一张明信片替换，上面写着 'Stamped and sorted.'，并有一行 'This is a demo, so nothing was sent or stored.'，以及一个圆形 Coral 邮戳，上面带有单词 'DEMO'。下方是 'Recent letters'：'No. 31 - The one-inbox rule'、'No. 30 - Naming notes so you can find them again'、'No. 29 - What we learned by deleting our folders'。
   Layout：桌面端字段和按钮在同一行，手机上堆叠；输入框高 52 px，带 2 px Ink 轮廓和 14 px 圆角。错误文本位于字段下方，Ink 色文字在 Sand 条上，带 Coral 左边框，通过 aria-live polite 播报。明信片是一张 Cream 卡片，带有虚线 #F6E8C9 内边框，略微旋转（-2 度）。
   Motion：出错时字段在 300 ms 内抖动 6 px 三次（减少动态效果时跳过）。成功时明信片以 BACK 在 300 ms 内落下，邮戳在 160 ms 内从 1.4 缩放到 1。在世界中，当面板关闭时可见：邮筒旗以 BACK 在 300 ms 内摆动升起，一个小 Cream 信封以 SINE 在 1.6 s 内从邮局弧线飞到码头，然后随渡轮的下一次出发驶离。

### Classic page (`classic.html`)
1. **Header and hero** — 一个正常的滚动页面，通过相同的 sections.ts 函数从相同的 content.ts 构建，因此 island 面板中的每个词也出现在这里。粘性页眉：logo 标记和 '[BRAND]'，锚点链接 'Features'、'Pricing'、'Changelog'、'Docs'、'Newsletter'，以及一个 Coral 按钮 'Back to the island' 链接到 ./index.html。Hero：eyebrow 芯片，'[HEADLINE]' 作为 h1，完整宣传语 '[BRAND] is [PRODUCT].'，一个 Coral 按钮 '[PRIMARY_CTA]' 滚动到 #pricing，一个 cream 按钮 'Explore the island' 链接到 ./index.html，以及注释 'Free forever on one device. No account needed.' 文案旁边是一张岛屿明信片：一个 canvas，使用相同的绘制代码显示整个世界，吉祥物站在广场上。
   Layout：页面背景 Cream；hero 是一个全宽 Sea #3DA5D9 色带，Ink 文字，文案在左侧（5 列），明信片在右侧（7 列）；手机上明信片先出现，全宽，然后是文案。明信片 canvas 保持世界的 16:10 形状，有 2 px Ink 轮廓、28 px 圆角、硬 0 8 px 0 Ink 阴影，并倾斜 1.5 度。一条波浪形 Sand 边缘（重复扇贝形的 CSS mask）将 hero 色带与下方页面分隔开。页眉是一个 Cream 条，带 2 px Ink 底部边框。
   Motion：明信片一次性绘制完整静止帧，然后仅运行环境生活和吉祥物的眨眼和小动作，没有行走也没有输入；当滚动出视图时暂停，在减少动态效果时是单个静止帧。点击它会打开 ./index.html。
2. **Features、Pricing、Changelog、Docs、Newsletter** — 五个部分，id 分别为 features、pricing、changelog、docs 和 newsletter，按此顺序，每个部分都有与其 island 面板相同的 eyebrow、标题、介绍和内容：六张功能卡片和客户引言；Monthly 和 Yearly 切换、三个计划和三个问题；五条 changelog 条目；指南筛选和五篇指南；newsletter 表单，具有相同的仅本地验证和明信片确认，以及最近信件。部分标题是 h2 元素。
   Layout：每个部分是一个 1080 px 列。Features 在桌面端三列，平板两列，手机一列。Pricing 瓷砖三列。Changelog 和 Docs 在 720 px 阅读列中。Newsletter 在 Sand 色带中，表单居中。部分之间有一个小的绘制分隔线：一行 64 px 宽的三扇贝形，Coral 色。
   Motion：部分在进入视口时淡入并上升 16 px 一次（IntersectionObserver，400 ms 以 OUT，超过 60 ms 无交错）；减少动态效果时禁用。所有面板内微交互（价格滚动、手风琴、印章）与 island 上相同。
3. **Footer** — 左侧：logo 标记、'[BRAND]' 和一行 'Made on a very small island.' 中间：链接 'Back to the island'（./index.html）、'Features'、'Pricing'、'Changelog'、'Docs'、'Newsletter'（此页面上的锚点）。右侧：'(c) [BRAND] Labs, 14 Lantern Row, Port Halloran' 和可选的 credit 链接。
   Layout：Ink navy 色带，Cream 文字，桌面端三列，手机上堆叠，48 px 内边距，顶部边缘有一排白色泡沫扇贝形。
   Motion：无。

## 资产
- 图像：没有图像文件、精灵图、SVG 插图或 3D 模型。岛屿、五栋建筑、吉祥物、渡轮、海鸥、晾晒的衣物、烟雾、水面、光束、页眉标志图形、favicon（启动时由 canvas 转为 data URL）以及经典页面明信片，全部在运行时通过 Canvas 2D 调用绘制；面板装饰（遮阳篷扇贝边、邮戳、键帽、分隔线）使用 CSS。不下载任何内容。
- 图标：来自 npm 包 'lucide'（ISC）的 Lucide 图标，逐个导入并通过 createIcons 渲染：Hammer、Store、History、BookOpen、Mail（菜单和停靠栏）、Sun、Moon（昼夜按钮）、X、Check、ChevronDown、ArrowRight、Search（界面）、Zap、FileText、Link2、RefreshCw、Sunrise（功能卡片）。在 ASSETS.md 中列出 'lucide, https://lucide.dev, ISC'。
- 字体：通过 Fontsource npm 包自托管：@fontsource-variable/fraunces（OFL-1.1，为 SOFT 和 WONK 轴导入 full.css 条目）用于展示字体，@fontsource-variable/nunito（OFL-1.1）用于正文。Vite 将 woff2 文件复制到 dist/。在 ASSETS.md 中列出两者，并注明包名、来源 URL、作者和许可证。

## 禁止事项
- 首屏必须像一张已完成的静态截图：绝不能显示黑色或空白画布、加载旋转图标、进度条、启动画面或“点击开始”状态。在中端手机上打开页面后 2 秒内，首个完整帧（包含整座岛、全部五栋建筑和吉祥物）必须出现在屏幕上，且主视觉文案必须已在其内可见。
- 不得更改四种故事书配色，也不得让任何东西在白天全亮时给它们染色：草地必须恰好是 #7BD389，海是 #3DA5D9，沙是 #FFE5A8，屋顶是 #FF6F59。
- 可见文本不得使用系统字体或默认字体：标题使用 Fraunces Variable，SOFT 100、WONK 1，正文使用 Nunito Variable，两者均通过 Fontsource 自托管。绝不从字体 CDN 或任何托管字体服务加载字体，也绝不使用商业字体。
- 不得添加图片文件、精灵图集、下载的游戏美术、SVG 场景文件或 3D 模型；世界中的每个视觉元素都用 Canvas 2D 调用绘制，DOM 中的每个装饰都用 CSS 实现。
- 吉祥物不得与任何现有公司、应用、AI 或游戏吉祥物或角色相似。只能依据本提示词中的尺寸数据构建它：紫罗兰色软糖状身体、奶油色面部斑块、万寿菊色围巾和三簇头顶。不得把它变成动物（鸟、猫头鹰、狐狸、猫、熊、企鹅）、机器人、幽灵、带品牌感面孔的团块、对话气泡或星星，也不得给它耳朵、喙、尾巴、触角或标志。
- 不得借用知名 farming、island-life 或 monster-collecting 游戏的外观：不得使用图块集、像素画、物品快捷栏、爱心、金币、对话框或任务标记，也不得重新排列地图以让人联想到其中任何一款。
- 不得使用真实笔记应用名称、标志、截图、功能名称、套餐名称或口号。[BRAND]、其套餐、价格、更新日志、客户引语和地址均为虚构；在为其他变量值重写时保持其虚构。
- 无后端：无服务器代码、API 路由、数据库、认证、分析或第三方 API。newsletter 表单和套餐按钮绝不发送、存储或下载任何内容；它们只在浏览器中校验并仅显示演示确认。
- 无游戏引擎，无物理、寻路或补间库，无 UI 框架，无 CSS 框架；不得使用受限 UI 库的源代码。技术栈为 Vite、vanilla TypeScript、Canvas 2D 和 vanilla CSS，Lucide 和 Fontsource 是仅有的运行时包。
- 无 CDN script 或 link 标签；字体、图标和脚本全部本地打包。
- 生产构建必须压缩，无 source map，且不得将 src/ 文件复制到 dist/；保持 vite base 为 './' 以使资源路径为相对路径，并保持 dist/ 在 20 MB 以下。
- 内部链接始终指向文件名（./index.html、./classic.html、./classic.html#pricing）或同一页面上的哈希，绝不指向裸目录。
- 必须在 1440 x 900 和 390 x 844 下正常工作，零控制台错误，无水平滚动，且 index.html 无页面滚动。在手机上，点击必须让吉祥物行走，相机必须跟随它，每栋建筑必须可通过点击和通过 dock 到达，且画布分辨率必须降级而不是掉帧。
- 严格按照 Design 中所述尊重 prefers-reduced-motion：固定环境姿态、白天保持、短步移动、仅淡入面板。标签页隐藏时暂停循环。
- 不得让世界成为到达内容的唯一方式：菜单或 dock 必须无需行走即可打开每个区块，面板必须焦点陷阱并在按 Escape 时关闭，且 classic.html 必须包含面板中出现的每一个字。
- 不得对本提示词未列出的任何内容做动画，也不得对界面动效使用线性缓动。无自动播放声音，且完全无音频。
- 不得陈述或暗示是哪个 AI 模型或工具构建了该网站，也不得复制任何现有落地页或社交帖子的措辞。
- 除 classic 页面页脚中的可选 [CREDIT] 链接和岛上小型桌面 chip 外，不得向网站添加任何署名、徽章或“built with”字样。
- 将所有字符串和数字保留在 src/content.ts 中，并从它渲染两个页面。当变量变化时，为新 product 重写所有文案、套餐、更新日志条目和指南，而不是留下笔记应用文本；岛屿、建筑、吉祥物设计和动效保持如指定。

---
Inspired by Click-to-walk mascot world drawn entirely in code, rebuilt as a product landing page by @Chetaslua — https://promtime.net/c/en/post/claude-fable-5-2-draws-its-sprites-in-raw-javascript
— Prompt by VibeFather · https://vibefather.ai/t/interactive-mascot-world-landing-page · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
