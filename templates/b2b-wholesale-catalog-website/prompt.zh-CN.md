> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# B2B 批发商品目录网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个精致的 B2B 批发贸易目录与订购工作室，服务于 [BRAND]——一家位于 [STUDIO_REGION] 的虚构手工粗陶陶瓷与酒店餐具工坊。打开后呈现全出血、阳光充沛的窑炉工作室主视觉照片，展示堆叠的斑点粗陶盘与青瓷碗，搭配 Fraunces 展示字体，以及一个交互式贸易账户栏，酒店买家可在其中切换“访客目录视图”与一键“以贸易伙伴身份登录（Harbor Bistro · Net-30 条款已解锁）”（持久化于 localStorage——解锁 15% 贸易定价、Net-30 开票以及优先窑炉烧制配额！）。流畅贯穿一个可筛选的批发系列目录（餐具、碗与器皿、咖啡与茶、餐桌水瓶；6 个 SKU 与定制工作室摄影一一对应），配有交互式釉色样本选择器（Raw Speckled Sand、Ash Celadon、Kiln Basalt、Iron Oxide）以及实时三级批量箱装定价（1–4 箱 / 5–14 箱 / 15+ 箱自动重新计算单价与箱成本），一个标志性的按 SKU 快速订购矩阵（按 SKU 代码筛选/搜索，例如 KK-101，在表格行中直接输入箱数，带实时 MOQ 校验与一键“将所有箱加入报价篮”），一个滑出式请求报价批发篮，显示总件数、托盘重量估算、Net-30 资格以及 PO 提交确认，外加一个专用的“打印 / 保存产品线表 PDF”视图，通过 @media print 整洁格式化。

- 受众：酒店餐具供应商、独立陶瓷工坊、餐厅采购总监以及精品批发 B2B 品牌。
- 目标：将实用型 B2B 批发目录转变为宁静的 Kinfolk 级贸易展厅，具备真实的箱装分级计算、SKU 快速订购以及可打印的产品线表。
- 基调：触感黏土的诚实、平静的日式-北欧建筑纪律、清晰的批发规格表达。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、600、italic）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有文案、变量默认值、6 个手工粗陶 SKU（含精确尺寸/箱装数量/MOQ/三级定价/釉面选项）、窑烧规格和示例酒店业买家画像存储在 src/content.ts 中。
  - 将所有 6 张生成的陶瓷工作室照片下载到 public/images/，并通过 ./images/<file> 引用。
  - 添加专用的 @media print 样式表，以便点击 'Print Line Sheet' 时生成干净的多行批发规格表，并隐藏导航界面元素。

## 变量
- [BRAND] — 陶瓷供应商名称（默认：“Kama & Kiln”）。虚构的手工陶瓷工作室名称
- [STUDIO_REGION] — 工作室所在地（默认：“Kyoto & Portland”）。虚构的工作室城市
- [HERO_HEADLINE] — 主视觉编辑式标题（默认：“High-fire stoneware crafted for restaurants that serve with restraint.”）。7-12 词的编辑式行业标题
- [LEAD_TIME] — 标准烧制交付周期（默认：“3–4 Weeks Kiln Dispatch”）。批发履约周期
- [TRADE_EMAIL] — 贸易部邮箱（默认：“trade@kamakiln.example”）。虚构的批发账户邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/b2b-wholesale-catalog-website（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/b2b-wholesale-catalog-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
