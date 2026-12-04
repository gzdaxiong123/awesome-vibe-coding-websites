> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 移动数字钱包银行应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一个真正的全出血响应式移动优先数字钱包和个人新银行 PWA，名为 [BRAND]，面向 [ACCOUNT_HOLDER]（初始示例余额为 '[PRIMARY_BALANCE]'，旗舰虚拟卡为 '[CARD_TIER]'）。移动端使用简洁的 4 标签底部栏（钱包、卡片、转账、洞察）；桌面端使用自适应左侧边栏 + 均衡的财务仪表盘（零虚假手机边框！）。采用时尚的深黑曜石默认主题（#0A0D12）以及可用的浅色模式切换、交互式 3D 倾斜虚拟借记卡和虚拟一次性卡（带有显示模拟数字、冻结卡片切换和实时每月支出限额滑块）、向虚构联系人快速汇款流程（带有自定义 SVG 肖像头像和动画收据确认）、多币种口袋（USD/EUR/GBP/JPY）、交互式分类 SVG 支出图表和可搜索的交易流，持久化在 localStorage 中（明确标记为 'Sample Demo Account'）。

- 受众：金融科技创始人、数字银行产品团队、独立开发者和移动 Web 开发者，正在制作消费金融 PWA 原型。
- 目标：提供一个高信任度、触感十足的数字钱包和卡片控制 PWA 起步模板，具有真正可用的客户端金融交互。
- 语气：冷静精准的金融科技、高管级的清晰度、实体卡片般的触感打磨。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (600, 700, 800)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/content.ts 中存储 4 个货币口袋（USD、EUR、GBP、JPY）的初始钱包余额、2 张虚拟卡（Primary Debit + Disposable Online Card）、5 个虚构转账联系人和 10 笔真实分类的示例交易；通过一个低调的 'Reset Demo' 控件将转账、卡片冻结状态、消费限额和主题模式持久化到 localStorage 中。

## 变量
- [BRAND] — Neobank 应用名称（默认：“Vespera”）。虚构的数字钱包品牌
- [ACCOUNT_HOLDER] — 账户持有人姓名（默认：“Claire Okafor”）。虚构的钱包所有者
- [PRIMARY_BALANCE] — 起始美元示例余额（默认：“$24,680.40”）。标题中格式化显示的余额
- [CARD_TIER] — 主虚拟卡标签（默认：“Vespera Obsidian · Virtual”）。刻在虚拟卡上的名称
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/mobile-digital-wallet-banking-app（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/mobile-digital-wallet-banking-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
