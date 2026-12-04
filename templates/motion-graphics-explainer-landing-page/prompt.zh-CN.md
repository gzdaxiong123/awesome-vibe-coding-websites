> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 动态图形讲解落地页

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]、[PRODUCT] 打造的单页落地页。主视觉是一个播放器框架，承载一支 60 秒的动态图形解说短片，该短片由内联 SVG 加一个小型 canvas 在浏览器中实时绘制：没有视频文件、没有图片文件、没有音频文件。短片在一条主时间线上分为五个章节（[CHAPTERS]），周围是真正的播放器：播放 / 暂停、带五个章节分段的可拖动时间线、字幕、可静音合成配乐、重播和键盘控制。暂停时的首帧是一张完整的海报（标题、图形、产品名），因此首屏在播放任何内容之前，作为静态截图看起来就是完整的。主视觉下方是四个功能区块，每个区块复用短片中的一个场景作为循环插图，仅在屏幕上可见时运行；随后是 beta 数据、定价、FAQ 手风琴和抢先体验注册，全部采用同一套扁平四色海报语言：番茄红（tomato）、钴蓝（cobalt）、奶油色（cream）和墨黑（ink black）。为下方默认变量值撰写所有文案；如果变量值被更改，请重写每一处文案（包括短片内的文字、字幕和任务卡片）以适配新值，保持相同的长度、数量和时序。将所有文案放在一个内容文件中。

- 受众：[AUDIENCE]。大多数人从手机上的分享链接进入，瞥一眼页面，就根据首屏决定是否按下播放。
- 目标：让访客在一分钟的短片中理解产品，或者对于从不按播放的访客，看一眼海报帧就能理解，然后收集邮箱以获取抢先体验资格。
- 语气：快速、自信、带点幽默。短句、朴实的动词，不用感叹号，不用企业套话。短片读起来像动态设计师的分镜脚本：每个节拍一个想法，只说一次。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：gsap 3.13 或更新版本（core、ScrollTrigger、MorphSVGPlugin）（GSAP 标准许可证（免费，允许商业使用））、lucide-react（ISC）、@fontsource-variable/bricolage-grotesque（OFL-1.1）、@fontsource-variable/instrument-sans（OFL-1.1）、@fontsource/dm-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - vite.config.ts：base './'，build.outDir 'dist'，build.sourcemap false，默认压缩。单一入口，index.html。src/ 中的任何内容都不会被复制到 dist/。
  - tailwind.config：用完全一致的 tomato #FF5A36、cobalt #2341FF、cream #FFF4E0、ink #14110F，加上 transparent 和 currentColor 替换默认调色板（theme.colors，而非 extend）。添加 fontFamily display（'Bricolage Grotesque Variable'）、text（'Instrument Sans Variable'）和 mono（'DM Mono'）。绝不要在颜色上使用不透明度修饰符（不要 bg-ink/50），也不要使用阴影、模糊或渐变工具类。
  - 字体从 Fontsource 包自托管。Text 和 mono：在 main.tsx 中导入 '@fontsource-variable/instrument-sans' 以及 '@fontsource/dm-mono/400.css' 和 '500.css'。Display：在 src/styles/fonts.css 中自行声明 @font-face，来源为 Fontsource 包内的文件 files/bricolage-grotesque-latin-wdth-normal.woff2（font-family 'Bricolage Grotesque Variable'，font-weight 200 800，font-stretch 75% 100%，font-display block），并在 index.html 中用 link rel=preload as=font crossorigin 预加载同一个 woff2，使其只被获取一次，且海报标题首次绘制即使用 display 字体，绝不使用回退字体。
  - index.html 用内联样式将 html 和 body 的背景设为 #FFF4E0，使页面从第一个字节起就是 cream 色，绝不闪白或闪黑。任何地方都不要加载器、启动画面、骨架屏或旋转指示器。
  - 在 main.tsx 中一次性注册插件：gsap.registerPlugin(ScrollTrigger, MorphSVGPlugin)，分别从 'gsap/ScrollTrigger' 和 'gsap/MorphSVGPlugin' 导入。参与变形的形状以 path 元素编写。
  - 文件布局：src/content.ts（页面和影片中的每一个字符串：带开始和结束时间的字幕、章节标签、ramble 词、转录文本、任务、定价、FAQ）；src/film/Stage.tsx（三个舞台层）；src/film/scenes/（Poster、Ramble、Tap、Words、Sort、Sting：每个导出其 SVG 组和一个 build 函数，将各自的补间添加到时间线）；src/film/timeline.ts（buildFilm 返回暂停的主时间线，恰好 60 秒，标签 ch1 到 ch5 分别位于 0、12、22、36 和 50）；src/film/wave.ts（canvas 波形）；src/film/Player.tsx（控件、字幕、键盘）；src/audio/（配乐数据和 Web Audio 引擎）；src/sections/（hero 以下的所有内容）。
  - 时间线时间是唯一事实来源。SVG、canvas 波形、计数器、字幕、活动章节和配乐位置都派生自主时间线的时间。影片内部不使用 setTimeout、CSS keyframes 或自由运行的 requestAnimationFrame 循环。跳转到时间 t 必须绘制出完全相同的帧，无论它是通过播放还是通过拖动到达的；填充时间线使其时长恰好为 60。
  - 功能循环是由相同场景 build 函数通过 loop 选项构建的独立 GSAP 时间线。不要重复场景绘制代码。
  - 声音仅使用浏览器的 Web Audio API。AudioContext 和音频模块在首次按下 Play 时惰性创建，绝不在页面加载时创建。
  - 初始 JavaScript 最多 200 KB gzip 后。海报帧是首次 React 渲染的一部分（静态 SVG 属性等于第 0 帧），而不是 GSAP 在可见之前必须设置的内容。
  - 添加 public/favicon.svg（一个带 ink 色对勾的 tomato 圆形）和纯标题：[BRAND] - [HEADLINE]。在项目根目录编写 ASSETS.md，列出三种字体、图标集和 GSAP 及其来源、作者和许可证。

## 变量
- [BRAND] — 应用名称（默认：“Burble”）。虚构名称，一个单词，10 个字母以内。它是海报画面中的字标和结尾 logo 音效中的文字。
- [PRODUCT] — 一句话说明它是什么（默认：“an app that turns rambling voice memos into finished to-do lists”）。补全句子 '[BRAND] is ...'。影片用五个节拍讲述它：杂乱输入、捕捉、输入变成文本、条目整理进一周、回报。
- [AUDIENCE] — 面向谁（默认：“people who think out loud: freelancers, parents and team leads with a full week”）。用于挑选示例、任务名称和推荐语。
- [HEADLINE] — 海报标题（默认：“Say it messy. Get it sorted.”）。恰好两个短句，每句 14 个字符以内。第一行用墨色，第二行用钴蓝色，出现在海报画面和 logo 音效中。
- [CHAPTERS] — 五个章节标签（默认：“The ramble, The tap, The words, The sort, The list”）。逗号分隔，按影片顺序（问题、捕捉、输入转文本、整理、回报），每个 14 个字符以内。
- [PRO_PRICE] — 中间档套餐的每月价格（默认：“$6”）。带货币符号。
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/motion-graphics-explainer-landing-page（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/motion-graphics-explainer-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
