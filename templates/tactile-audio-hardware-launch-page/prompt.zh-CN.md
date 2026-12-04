> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感音频硬件发布页

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 的虚构便携式现场录音机与口袋合成器 '[PRODUCT_MODEL]'（售价 [PRICE_USD]，'[BATCH_LABEL]'，标语 '[HERO_TAGLINE]'）打造一个工业极简主义、强调触感的产品发布页面。首屏展示一个完整可操作的精密硬件机身，以 SVG/CSS/Canvas 渲染，包含 3 个可拖拽的旋转旋钮（旋转时合成清脆的 Web Audio 档位咔哒声）、物理自锁式拨动开关、带真实程序化 Web Audio 合成器/鼓机播放的触感打击垫/按键触发器（严格在点击时启动，始终可见的音频静音开关），以及一个实时点阵单色 LCD 示波器画布。包含一个可交互的阳极氧化配色选择器（Anodized Colorway Picker），实时更新机身表面处理；带爆炸视图 SVG 蓝图的声学工程规格（Acoustic Engineering Specs）；模块化磁吸配件卡片（Modular Magnetic Accessories）；声音引擎拆解（Sound Engine Breakdown），以及一个吸底预购配置栏（Preorder Configuration Bar）。

- 受众：工业设计工作室、消费电子初创公司、音频硬件制造商，以及正在发布旗舰实体产品的创意技术专家。
- 目标：打造一个令人难忘的触感产品发布展示，让每个旋钮、开关和声音打击垫都能在光标和手指下产生物理响应。
- 基调：瑞士-德国式工业精密、触感工艺、低调的硬件自信。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 构建一个干净、零依赖的 Web Audio 合成器模块（src/audioEngine.ts），在首次用户点击时惰性创建 AudioContext，提供机械旋转定位咔嗒声、开关咔嗒声、复音和弦/合成音色（由 Cutoff、Grit 和 Reverb 旋钮实时调制）、打击乐触发以及一个为点阵 LCD 画布提供输入的 AnalyserNode——始终遵守全局静音开关。
  - 将所有文案、声学规格、4 个模块化配件、3 种阳极氧化配色和交互式合成器预设集中到 src/content.ts 中。

## 变量
- [BRAND] — 硬件制造商品牌（默认：“Monoform”）。虚构的工业音频品牌
- [PRODUCT_MODEL] — 硬件型号代码（默认：“PF-01 Field”）。简短的字母数字硬件型号
- [PRICE_USD] — 首发价格（默认：“$389”）。单位零售价
- [HERO_TAGLINE] — 一句话产品宣言（默认：“Tactile pocket synthesizer & 32-bit field deck.”）。简洁的工业风发布标语
- [BATCH_LABEL] — 发货批次标签（默认：“Batch 01 · Limited Run”）。批次供应状态指示
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/tactile-audio-hardware-launch-page（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tactile-audio-hardware-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
