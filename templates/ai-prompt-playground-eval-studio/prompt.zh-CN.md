> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# AI Prompt Playground 评估工作室

完全按照下面描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [BRAND] 的多模型提示词工程与并排评估工作台，预置了 '[WORKSPACE_PROJECT]' 套件，用于比较三个虚构的 AI 模型（[MODEL_A]、[MODEL_B] 和 [MODEL_C]）。包含一个结构化的 System/User 提示词编辑器，支持自动解析 {{variable}} 标签；提示词版本快照与内联差异视图；带 token/延迟/成本遥测和评分标准开关的并排流式模拟；多案例 Dataset Eval 表格；以及可用的 JSON/Markdown 报告下载——全部持久化在 localStorage 中，并隔离在单个 src/mockAdapter.ts 文件里。

- 受众：AI 工程师、提示词开发者和产品团队，用于对系统提示词、边缘案例数据集和模型权衡进行基准测试。
- 目标：提供一个生产就绪的前端 AI 提示词游乐场和评估工作室起始模板，开发者可以立即离线运行，或接入真实 API。
- 语气：技术性、精确、低噪音的 IDE 工艺，数据密集但轻松可扫读。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有模拟流式 token 生成、延迟/成本计算和确定性模型响应配置文件隔离在 src/mockAdapter.ts 中，以便真实 LLM 端点可以干净地替换单个文件。
  - 将种子项目提示词、3 个提示词版本（v1、v2、v3）、6 个真实数据集测试用例、4 个评分标准以及预先计算的基线评估结果存储在 src/content.ts 中；将所有用户编辑、新版本、评分标准开关和运行记录持久化到 localStorage 中，并提供一个 'Reset Suite' 按钮。

## 变量
- [BRAND] — 工作台名称（默认："PromptBench"）。虚构的 AI 开发者工具名称
- [WORKSPACE_PROJECT] — 默认评估套件名称（默认："Support Ticket Triage & Refund Guard"）。预加载评估项目的名称
- [MODEL_A] — 虚构的旗舰模型（默认："Aether-4-Max"）。第一个虚构模型代号
- [MODEL_B] — 虚构的均衡模型（默认："Boreal-3.5-Pro"）。第二个虚构模型代号
- [MODEL_C] — 虚构的快速模型（默认："Pulse-Mini-Fast"）。第三个虚构模型代号
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/ai-prompt-playground-eval-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/ai-prompt-playground-eval-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
