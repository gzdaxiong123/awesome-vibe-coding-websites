> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 建筑温泉疗养地

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的静谧建筑奢华旗舰网站，[BRAND] 是一家虚构的北欧-日式温泉浴场与雪松桑拿静修所，位于 [LOCATION]。网站以令人屏息的大气主视觉开场，核心是全出血摄影：蒸腾的深色玄武岩水池，四周环绕炭化木墙；宁静的衬线字体；实时泉水温度条（`41°C Thermal · 88°C Cedar Sauna · 7°C Cold Plunge`）；以及直达仪式环线规划器与浸泡通行证预订抽屉的快捷入口。页面依次呈现三厅建筑之旅（玄武岩温泉厅、板条桧木桑拿房、露天冷水浸泡庭院与茶廊）、标志性的交互式热力环线规划器（选择仪式节奏——恢复性 60m、北欧冷热交替 90m、深暮 120m——以查看精确的温度过渡、生理指引，并运行一个平静的交互式阶段倒计时器）、建筑材料档案（烧杉雪松、磨光火山玄武岩、泉水矿物遥测）、季节性浸泡通行证与私人套房卡片，点击可打开侧滑预订抽屉（日期窗口、宾客人数 1–4、通行证选择、植物茶搭配，持久化于 localStorage 并即时生成预订编号），以及静默礼仪常见问题。

- 受众：建筑浴场、奢华康养度假村、精品北欧桑拿、日式旅馆温泉静修所及酒店建筑设计师。
- 目标：唤起触觉般的静谧、温暖的雪松蒸汽，以及 Peter Zumthor 级别的建筑式 stillness，将访客转化为高意向的浸泡预订。
- 语调：低语般、建筑感、元素化、深度恢复——零康养陈词滥调或喧闹的水疗折扣。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有静修所变量、3 个带阶段时长/温度的热循环仪式、4 个建筑材料规格、浸泡通行证等级、植物附加项目和礼仪常见问题保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 静修所名称（默认：“Kuro & Cedar”）。虚构的建筑浴场名称
- [LOCATION] — 静修所位置（默认：“Hood River Gorge · Pacific Northwest”）。虚构的风景地点
- [HERO_HEADLINE] — 主视觉标题（默认：“Architecture shaped by steam, dark basalt, and quiet water.”）。6-10 个词的宁静建筑风格标题
- [DAY_PASS_PRICE] — 浸泡通行证起价（默认：“$95”）。浸泡通行证起价字符串
- [CONCIERGE_EMAIL] — 静修所礼宾邮箱（默认：“sanctuary@kurocedar.example”）。虚构的预订邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/architectural-thermal-spa-retreat（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/architectural-thermal-spa-retreat?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
