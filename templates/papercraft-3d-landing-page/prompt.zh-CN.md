> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 纸艺 3D 落地页

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]、[PRODUCT] 打造的单页落地站点。整个页面是一个在 HTML 背后用 WebGL 渲染的折纸世界：一个全视口画布展示剪纸立体模型，页面各区块作为纸片物体在其上方滚动。首屏是 [TOWN]，一座处于黄金时刻的纸艺山坡小镇，第一帧就已色彩斑斓。加载时，一张平整的信纸自行折叠成纸飞机，并搭载 [CARGO] 登机；随后滚动便让飞机沿一条连续路径飞越五个站点（层叠山丘、一条河流、一个集市广场、一片海岸、一座灯塔），每个站点对应一个区块：运作方式、邮票与信纸、定价、会员来信、注册。这段滚动旅程同时也是完整的一天：天空从黄金时刻经过夜晚与日出再回到黄金时刻，因此访客会看到一封信恰好用一天时间送达。构建时须确保任意一帧、在任何位置暂停，都像一张完成的海报。

- 受众：[AUDIENCE]。他们会在几秒内判断这是玩具还是产品，因此场景必须打动他们，而各区块仍须回答那些朴素的问题：这是什么、它如何运作、要花多少钱、我如何开始。
- 目标：引导访客到达灯塔处的注册表单，并让他们按下 [PRIMARY_CTA]。同一个按钮位于首屏和页眉，并滚动至该表单。
- 语气：温暖、从容且具体。短句、平实的词、关于等待的一点冷幽默。绝不为了可爱而可爱，也绝不技术化：不提及 3D、着色器或页面的制作方式。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：原生 CSS，自定义属性
- 库：three 0.187（WebGL 渲染器、自定义 ShaderMaterial、来自 three/addons 的 BufferGeometryUtils）（MIT）、gsap 3.15 及其 ScrollTrigger 插件（Standard no-charge GSAP license（免费，允许商业使用））、lucide（图标）（ISC）、@fontsource-variable/fraunces（OFL-1.1）、@fontsource-variable/figtree（OFL-1.1）、@fontsource-variable/caveat（OFL-1.1）、vite 5.4 和 typescript 5.6（仅开发用）（MIT / Apache-2.0）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - package.json 脚本：dev = vite，build = vite build，preview = vite preview。vite.config.ts 将 base 设为 './'，build.sourcemap 设为 false，build.target 设为 es2020。
  - 文件：index.html（每个区块的标记，外加内联的 hero poster SVG）、src/main.ts、src/content.ts（每一段文案、站点名称、价格、印章和信件，均由变量构建）、src/styles.css、src/scene/（stage.ts、paperMaterial.ts、shaders/paper.vert.glsl 和 paper.frag.glsl 以 ?raw 导入、shapes.ts、plane.ts、path.ts、sky.ts、stops/town.ts、hills.ts、river.ts、square.ts、cove.ts、light.ts）、src/ui/（header.ts、panels.ts、stamps.ts、pricing.ts、signup.ts、sound.ts、posters.ts）。
  - 字体：在 main.ts 中导入 '@fontsource-variable/fraunces/full.css' 和 '@fontsource-variable/fraunces/full-italic.css'（这些包含 opsz、SOFT 和 WONK 轴）、'@fontsource-variable/figtree' 和 '@fontsource-variable/caveat'。CSS 字体族名称为 'Fraunces Variable'、'Figtree Variable' 和 'Caveat Variable'。
  - 将五种核心颜色和六种辅助色调作为 CSS 自定义属性放入 :root，并从 src/scene/palette.ts 导出相同的十六进制值；场景和 HTML 只从这两个地方读取。
  - 渲染器：new WebGLRenderer({ antialias: true, alpha: false, powerPreference: 'high-performance' })，outputColorSpace 为 SRGBColorSpace，toneMapping 为 NoToneMapping，无阴影贴图，无后处理。纸张片段着色器以 colorspace_fragment include 结尾，因此全光照下的纸张渲染结果与其十六进制值的偏差在 4% 以内。
  - 使用 gsap.registerPlugin 注册一次 ScrollTrigger，并调用 ScrollTrigger.config({ ignoreMobileResize: true })。滚动为原生：无平滑滚动库、无固定（pinning）、无阻止默认行为的滚轮或触摸处理器。
  - 所有分散的细节（树木位置、星星位置、印章倾斜、颗粒偏移）均来自一个带种子的伪随机生成器（mulberry32，种子 6401），因此每次构建和每次重新加载看起来都完全相同。
  - 所有景观剪影在 src/scene/shapes.ts 中一次性定义为 2D 点数组。3D 图层将它们转换为 THREE.Shape 和 ShapeGeometry；src/ui/posters.ts 将相同的数组转换为内联 SVG 用于静态回退。同一站点中同一图层的平面纸张通过顶点颜色合并为单个几何体，因此每个图层只需一次绘制调用。
  - 图标：仅从 lucide 包中导入 Assets 下列出的图标，并以 stroke-width 1.75 渲染为内联 SVG；如果已安装版本的 createIcons API 不同，则改为从包中复制这些图标的 SVG 标记。
  - 在项目根目录编写 ASSETS.md，列出三个字体包、lucide、three 和 gsap 及其源 URL、作者和许可证，并声明每张图片、印章、海报和声音均在代码中绘制或合成。

## 变量
- [BRAND] — 品牌名称（默认：“Dayfold”）。虚构的产品名称；显示在页眉字标、主视觉区和页脚中。
- [PRODUCT] — 它是什么（默认：“a slow-mail pen-pal app where every letter takes one day to arrive”）。一个从句，用于补全句子“[BRAND] is ...”。
- [AUDIENCE] — 它面向谁（默认：“people who miss finding a real letter in the mailbox”）。补全主视觉区眉题中的“For ...”。
- [CARGO] — 纸飞机携带什么（默认：“a letter”）。从首屏到最后一站所运送的物品。它被画成飞机背上一个小小的陶土色纸包裹。
- [TOWN] — 纸镇的名称（默认：“Larkhollow”）。主视觉区小镇的虚构地名。绝不用真实地点。
- [PRIMARY_CTA] — 主按钮标签（默认：“Claim your mailbox”）。2 到 4 个词；用于页眉、主视觉区和注册表单。
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/papercraft-3d-landing-page（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/papercraft-3d-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
