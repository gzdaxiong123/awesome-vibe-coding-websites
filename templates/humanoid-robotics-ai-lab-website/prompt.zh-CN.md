> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 人形机器人 AI 实验室网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的旗舰研究与硬件网站，[BRAND] 是一家虚构的具身 AI 与人形机器人实验室，此次推出 [ROBOT_MODEL]。网站以编辑式工作室风格的 hero 开场，核心是哑光陶瓷双足平台极具戏剧性的中画幅摄影，搭配清晰锐利的航空航天遥测规格，并提供通往 Hardware Explorer 与 Research Hub 的即时链接。页面依次流经：交互式执行器与硬件蓝图浏览器（多层 SVG 全身示意图，含 5 个可点击机械热点——Stereo Vision Array、Harmonic Shoulder Drive、16-DOF Tactile Hand、Onboard Compute Core、Compliant Ankle Actuator——实时更新扭矩、质量与延迟规格）、实时模拟全身运动学与平衡遥测控制台（在 Bipedal Locomotion、Bimanual Assembly 与 Uneven Stair Compliance 之间切换，观看实时 SVG 关节扭矩曲线与质心相位仪表干净利落地变化）、精密制造与现场试点摄影画廊、可筛选的研究出版物中心（按 Whole-Body Control、Dexterous Grasping、Sim-to-Real、Alignment & Safety 筛选，可展开摘要抽屉，一键 Copy BibTeX）、具身安全与对齐章程、领导团队与开放研究职位，以及一个持久化在 localStorage 中的企业试点咨询弹窗。

- 受众：具身 AI 实验室、人形机器人初创公司、深科技硬件创始人、工业自动化团队与 AI 研究小组。
- 目标：传达前沿机械精度、严谨的已发表科学与工业就绪度，不落科幻俗套，不用亮面紫色霓虹。
- 基调：航空航天实验室般的清晰、冷静的瑞士工业式克制、可验证的工程透明度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（400、500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、硬件执行器规格、3 个运动学遥测数据集、6 篇带完整 BibTeX 条目的研究出版物、安全原则、团队简介、开放职位和试点选项保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 机器人实验室名称（默认：“Kinetra Labs”）。虚构的具身AI机器人实验室名称
- [ROBOT_MODEL] — 人形平台型号（默认：“K-04 Stride”）。虚构的人形机器人平台代号
- [HERO_HEADLINE] — 主视觉标题（默认：“General-purpose dexterity engineered for physical reality.”）。6-10 个词的建筑风格标题
- [HQ_CITY] — 实验室城市（默认：“Zurich & Pittsburgh”）。虚构的实验室总部城市
- [CONTACT_EMAIL] — 企业试点邮箱（默认：“pilots@kinetralabs.example”）。虚构的企业咨询邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/humanoid-robotics-ai-lab-website（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/humanoid-robotics-ai-lab-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
