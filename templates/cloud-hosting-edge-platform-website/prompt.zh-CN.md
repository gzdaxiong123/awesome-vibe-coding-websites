> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 云托管边缘平台网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的开发者云托管与全球边缘计算平台旗舰站点，[BRAND] 是一个虚构的基础设施品牌，为 [EDGE_POPS] 个边缘区域提供支持。页面以一个利落的精密暗色主视觉开场，将交互式 Deploy CLI Simulator（切换运行时 — TypeScript / Rust / Python — 并点击 'Replay Deploy'，观看确定性的从构建到全球边缘传播步骤）与交互式 SVG Global Edge-Region Latency Map（18 个可点击的 PoP 节点，显示从你所选源区域出发的实时模拟 p50/p99 延迟）配对呈现。随后依次流过四个交互式核心平台支柱（Edge Compute、Global Postgres、Object Storage、Event Queues — 每个都带有可复制的 CLI/SDK 配置片段）、一个交互式月度定价计算器（vCPU 核心数、RAM GB、对象存储 TB 和月度带宽 TB 的滑块，实时更新逐项定价 + Free / Pro / Scale 预设切换）、一条 90 天交互式正常运行时间条带，带悬停事件提示 + 对比冷启动基准 SVG 条形图、一个标签式快速入门文档面板（CLI、Next/Vite Adapter、Postgres Branching），支持一键复制，以及一个持久化在 localStorage 中的开发者工作区启动模态框。

- 受众：云基础设施初创公司、无服务器边缘运行时、托管数据库供应商和开发者 DevOps 平台。
- 目标：通过可触控的交互式基础设施演示、透明的实时定价计算和零营销废话，立即赢得工程可信度。
- 基调：锐利的系统工程清晰度、利落的等宽字体节奏、终端式的坦诚。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将所有品牌变量、18 个边缘 PoP 坐标与延迟矩阵、4 个基础设施支柱代码片段、定价单价、90 天正常运行时间条、基准数据和文档快速入门片段保留在 src/content.ts 中。

## 变量
- [BRAND] — 云平台名称（默认："Vektor Edge"）。虚构的开发者云基础设施品牌
- [CLI_CMD] — CLI 二进制命令（默认："vk deploy --global"）。虚构的部署 CLI 命令字符串
- [EDGE_POPS] — 边缘 PoP 数量（默认："42 Edge Regions"）。全球 PoP 区域数量标题徽章
- [HERO_HEADLINE] — 主视觉标题（默认："Deploy full-stack compute within 18ms of every user."）。6-10 个词的开发者基础设施标题
- [STATUS_EMAIL] — 工程联系邮箱（默认："infra@vektoredge.example"）。虚构的工程邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/cloud-hosting-edge-platform-website（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/cloud-hosting-edge-platform-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
