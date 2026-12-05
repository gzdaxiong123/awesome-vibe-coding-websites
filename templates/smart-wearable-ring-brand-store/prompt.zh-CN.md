> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 智能可穿戴戒指品牌商店

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个精密设计的直接面向消费者的旗舰店，[BRAND] 是一款虚构的 5 级钛金属生物识别健康戒指（[MODEL_NAME]）。页面以戏剧性的全出血暗色工作室微距主视觉开场，以定制戒指摄影、实时饰面预览胶囊和即时预购入口为核心。随后依次呈现交互式硬件配置器（可在 3 种实体钛金属饰面之间切换——拉丝钛（Brushed Titanium）、隐形黑曜石（Stealth Obsidian）、香槟金（Champagne Gold）——每种饰面都会切换其专属工作室照片，可选择 6–13 号戒指尺寸或“Send Free Sizing Kit First”，选择可选的 Titanium Care 计划，并直接加入滑出式预购袋，预购袋持久化于 localStorage）、标志性光学传感器与遥测探索器（交互式横截面 SVG 戒指示意图，高亮红外 PPG、NTC 皮肤温度和 3 轴加速度计节点，并配有可切换的睡眠 / 准备度 / 恢复生物识别时间线模拟器）、陶瓷充电底座与 7 天电池续航章节、透明的硬件对比矩阵，以及经认证的拥有者感言。

- 受众：消费硬件初创公司、可穿戴健康品牌、工业设计工作室，以及奢华 DTC 电子产品发布。
- 目标：将博物馆级微距产品摄影与可触知的硬件配置和清晰的健康遥测叙事相融合，以推动高意向预购。
- 基调：建筑般的精确、静谧的奢华、可触知的工程自信——零医疗治愈宣称，零嘈杂的折扣横幅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk (400, 500, 600, 700)、@fontsource/dm-sans (400, 500, 700) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将所有文案、变量默认值、3 种戒指饰面及其定价/图片映射、尺寸套件指南、传感器节点规格、3 种生物特征日间档案（Sleep、Readiness、Recovery）、电池对比行和评价保留在 src/content.ts 中。
  - 将所有 6 张生成的摄影图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 硬件品牌名称（默认：“Karoa”）。虚构的可穿戴硬件品牌
- [MODEL_NAME] — 戒指代际名称（默认：“Karoa Ring 4”）。旗舰智能戒指型号名称
- [HERO_HEADLINE] — 主视觉标题（默认：“Precision recovery, machined in 2.6 grams of titanium.”）。6-10 个词的旗舰硬件标题
- [STARTING_PRICE] — 起售零售价（默认：“$349”）。基础饰面价格字符串
- [SUPPORT_EMAIL] — 礼宾服务邮箱（默认：“concierge@karoa.example”）。虚构的硬件支持邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/smart-wearable-ring-brand-store（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/smart-wearable-ring-brand-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
