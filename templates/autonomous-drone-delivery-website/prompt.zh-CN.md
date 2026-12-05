> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 自主无人机配送网站

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一个面向 B2B 与市政航空领域的现代网站。[BRAND] 是一家虚构的自主医疗与乡村冷链无人机配送运营商（[AIRFRAME_NAME]）。网站以一张令人屏息的黄金时刻山地航空主视觉照片开场：一架线条流畅的白色碳复合材料 VTOL 配送飞行器干净利落地升空，飞越阿尔卑斯山谷；搭配 Space Grotesk 展示字体，并可直接进入 Signature 交互式飞行走廊覆盖模拟器。在模拟器中，医院物流负责人从 3 个区域调度枢纽中选择 1 个（Valley Regional Depot、Coastal Ferry Hub、Highland Medical Base），在绘制精细的地形 SVG 飞行地图上选择一个目的地乡村诊所，并拖动冷链载荷重量滑块（0.5 kg 至 4.5 kg）——动态动画呈现抛物线飞行弧线，实时重新计算自主空中 ETA 与山地公路厢式货车 ETA（例如 11 min 对 64 min）、能耗（kWh）、电池余量百分比，以及每 100 架次节省的 CO2。网站还包含交互式机体遥测与冗余蓝图、噪声对比图表（40m 处 62 dB，对比配送厢式货车与直升机）、3 个合作伙伴区域健康网络案例研究，以及一个持久化在 localStorage 中的市政试点部署咨询抽屉。

- 受众：自主航空初创公司、医院物流总监、乡村健康网络和市政交通规划者。
- 目标：将博物馆级航空航天工业摄影与可信的交互式飞行走廊 ROI 及时间节省模拟器相结合，促使区域健康领域领导者转化为试点部署。
- 基调：沉稳的瑞士-北欧航空航天工程感、人道主义医疗的清晰感，零军事或炒作陈词滥调。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（400、500、600、700）、@fontsource/dm-sans（400、500、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有文案、变量默认值、3 个调度枢纽、6 个目的地诊所（含真实距离/公路与航空公式）、机体遥测规格、噪音对比条和 3 个合作诊所案例研究集中到 src/content.ts 中。
  - 将所有 6 张生成的航空照片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 航空公司名称（默认："StrataWing"）。虚构的自主医疗无人机运营商
- [AIRFRAME_NAME] — 旗舰 VTOL 飞行器名称（默认："SW-4 MedLift VTOL"）。虚构的自主货运飞行器型号
- [HERO_HEADLINE] — 主视觉编辑式标题（默认："Cold-chain diagnostics delivered across mountain corridors in eleven minutes."）。7-12 个词的简洁物流标题
- [CRUISE_RANGE] — 往返航程规格（默认："110 km Range"）。自主飞行航程指标
- [CONTACT_EMAIL] — 市政合作邮箱（默认："corridors@stratawing.example"）。虚构的 B2B 合作邮箱
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/autonomous-drone-delivery-website（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/autonomous-drone-delivery-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
