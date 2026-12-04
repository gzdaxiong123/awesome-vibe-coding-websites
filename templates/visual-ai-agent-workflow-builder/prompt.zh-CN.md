> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 可视化 AI Agent 工作流构建器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个名为 [BRAND] 的交互式节点图 AI 智能体工作流构建器，运行于 [WORKSPACE_ENV]，预加载了由虚构模型 [PRIMARY_MODEL] 驱动的 '[DEFAULT_WORKFLOW]' 多智能体图。功能包括：可平移/缩放的圆点网格画布，带有可拖拽的颜色编码节点（Trigger、LLM Prompt、Tool Call、Condition Branch、Human Approval、Output）以及动态更新的弯曲 SVG 贝塞尔连接线；左侧添加节点面板与 3 个可切换的工作流模板；右侧实时节点检查器（Node Inspector），可编辑提示词/参数；一个动画化的逐步执行运行器（Execution Runner），在记录步骤 JSON 载荷 + 延迟/令牌数的同时高亮活动节点/边；以及可用的导入/导出工作流 JSON，持久化于 localStorage。

- 受众：AI 工程师、自动化构建者、开发者工具创始人，以及正在制作智能体编排 UI 原型的产品团队。
- 目标：交付一个可触控、真正交互式的基于浏览器的节点图构建器与模拟工作流运行器，随时可供检查、扩展并接入任意智能体运行时。
- 基调：技术化、精准、响应式的高精度工作室工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 直接在干净的 React + TypeScript 中构建平移/缩放 + 指针拖拽节点画布和三次贝塞尔 SVG 边缘层，零重型外部图依赖。
  - 在 src/content.ts 中存储 3 个丰富的预构建工作流模板（每个模板包含 6 个连接节点、真实的提示配置和确定性的步骤执行 JSON 负载），并将活动编辑持久化到 localStorage。

## 变量
- [BRAND] — 工作室名称（默认："NodeMesh"）。虚构的 AI 工作流工作室名称
- [DEFAULT_WORKFLOW] — 默认加载的工作流（默认："Support Escalation & Refund Agent"）。默认 6 节点图的标题
- [PRIMARY_MODEL] — 虚构的 LLM 名称（默认："Aether-4-Pro"）。显示在 LLM 节点内部的虚构模型
- [WORKSPACE_ENV] — 环境徽章（默认："Staging · us-west-2"）。页眉中低调的环境标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/visual-ai-agent-workflow-builder（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/visual-ai-agent-workflow-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
