> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Cafe Boba 移动点单应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个真正的全出血响应式移动优先精品咖啡与波霸茶自取订购 PWA，名为 [BRAND]（'[STORE_LOCATION]'），重点展示招牌饮品 '[HERO_DRINK]' 和 '[LOYALTY_CLUB]'。移动端使用简洁的 4 标签底部栏（Order、Rewards、Orders、Profile）；桌面端使用简洁的顶部栏 + 宽敞的菜单网格 + 粘性右侧 Order Bag 与 Active Queue 侧栏（绝不使用假手机边框）。以 6 张风格统一的棚拍饮品与糕点照片为锚点（每张在菜单上唯一使用，相邻照片零重复！）。包含分类跳转胶囊、交互式饮品定制底部抽屉/模态框（杯型、热/冰、冰量、甜度 %、奶替换、配料并实时计算价格）、交互式 8 印章集点卡、持久化 localStorage Order Bag 与模拟 Checkout，以及动画化的 Live Pickup Queue Ticket 屏幕（'#A-204 · Crafting -> Ready'）。

- 受众：精品咖啡馆、抹茶吧、波霸茶品牌、食品科技构建者和酒店业设计师，正在发布移动自取应用。
- 目标：交付一个开胃、有触感的自取订购 PWA 起步模板，开箱即用，具备逼真的饮品定制和自取跟踪。
- 基调：温暖的手工咖啡馆式待客之道，清爽的现代清晰感，开胃的棚拍质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（600、700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 从 Assets 下载全部 6 张风格统一的饮品与糕点 webp 照片到 public/assets/，并严格通过相对路径 ./assets/<file> 加载它们。
  - 将 6 个独特的旗舰照片菜单项、自定义选项与加价、忠诚印章奖励和 2 个预置的历史订单存储在 src/content.ts 中；在 Order Bag 中预置 1 个可自定义项，并在 localStorage 中持久化一个活跃的示例取货单选项。

## 变量
- [BRAND] — 咖啡馆与茶饮店名称（默认：“Sora Tea & Espresso”）。虚构的特色咖啡馆/波霸奶茶店名
- [STORE_LOCATION] — 取货地点与预计送达时间（默认：“Capitol Hill · Pickup in 4 min”）。紧凑的门店取货栏副标题
- [HERO_DRINK] — 招牌季节特饮（默认：“Ceremonial Oat Matcha Cloud”）。主视觉区主推饮品名称
- [LOYALTY_CLUB] — 会员计划标题（默认：“Leaf & Bean Stamp Card”）。8 次集章奖励俱乐部的名称
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/cafe-boba-mobile-ordering-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/cafe-boba-mobile-ordering-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
