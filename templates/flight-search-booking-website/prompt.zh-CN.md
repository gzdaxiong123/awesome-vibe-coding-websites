> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 航班搜索预订网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个完整、编辑风格的航班搜索与端到端预订网站，[BRAND] 是一家虚构的精品国际航空公司，基地设在 [HOME_HUB]。网站打开即呈现一张全出血的黄金时刻航空摄影主视觉图，俯瞰海岸地平线上方阳光照耀的云层，并配有一个可立即使用的玻璃拟态航班搜索引擎（可切换往返 / 单程 / 多城市，在 4 条精选旗舰航线之间互换出发地/目的地 IATA 代码——里斯本 LIS、京都 KIX、雷克雅未克 KEF、苏黎世 ZRH——选择乘客人数与舱位等级：Signature Suite 对比 Essential Main）。首屏之下无缝衔接一个交互式 7 天灵活日期票价矩阵（点击任意日期单元格即可重新计算票价）、可筛选的实时航班结果（按直飞 / 1 次经停、出发时间窗口和舱位等级筛选）、一个标志性的交互式 SVG 飞机客舱座位图选择器（精细的 A321 风格机身示意图，可点击的 1-2-1 Signature Business 全平躺座椅采用 Champagne Brass 配色，2-3-2 Essential Main 座椅显示座椅间距、靠窗/靠走道标签、已占用座位以及实时座位升级票价差额）、行李与北欧/地中海餐饮附加项，以及一个乘客结账与可打印数字登机牌生成器（带有清晰的 SVG 条形码、登机口/座位/登机组信息显示、@media print 样式以及 localStorage 预订持久化）。

- 受众：精品航空公司、旅行预订平台、奢华酒店运营商和航空 UX 团队。
- 目标：将通常嘈杂的航班搜索界面提升为一个宁静、Monocle 级别的预订旗舰，具备真实的多步骤座位图和登机牌交互性。
- 基调：平静的瑞士-欧洲式待客之道、航空级精准、触感清晰——零闪烁倒计时器或折扣聚合器式的杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、600、italic）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有文案、变量默认值、4 个与其照片一一对应的编辑目的地、7 天票价矩阵价格、8 条真实航班行程、客舱座位图占用与定价布局、餐饮/行李附加项以及示例乘客默认值存储在 src/content.ts 中。
  - 将所有 6 张生成的航空和目的地照片下载到 public/images/ 中，并通过 ./images/<file> 引用。
  - 添加一条简洁的 @media print 规则，使点击 'Print Boarding Pass' 时仅打印清晰的登机牌票据。

## 变量
- [BRAND] — 航空公司名称（默认："Vespera Air"）。虚构的精品航空公司名称
- [HOME_HUB] — 主要枢纽城市与 IATA 代码（默认："Zurich (ZRH)"）。出发枢纽机场
- [HERO_HEADLINE] — 主视觉编辑式标题（默认："Unhurried long-haul flights designed like a quiet hotel."）。6-10 个词的沉稳旅行标题
- [CARRIER_CODE] — 2 字母航班前缀（默认："VS"）。虚构的 2 字母航班号代码
- [CONCIERGE_EMAIL] — 旅行服务台邮箱（默认："desk@vesperaair.example"）。虚构的礼宾邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/flight-search-booking-website（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/flight-search-booking-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
