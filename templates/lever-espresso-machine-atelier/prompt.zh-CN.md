> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Lever Espresso Machine Atelier

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的米兰工业奢华旗舰体验，[BRAND] 是一家位于 [ATELIER_CITY] 的虚构机械杠杆意式浓缩咖啡机工程工坊。页面开场即进入一个极具戏剧性的磨光玄武岩主视觉区，核心是一台镜面拉丝不锈钢弹簧杠杆意式浓缩咖啡机，配油润胡桃木手柄与双黄铜压力表（./images/hero-lever-espresso-basalt.webp），左侧以深邃黑曜石负空间衬托 Fraunces 展示字体、锅炉热遥测数据，以及通往 Interactive Extraction Curve Studio 与 Build Allocation Drawer 的主要操作入口。随后依次流经 Signature Interactive Lever Extraction Curve Simulator & Atelier Trim Configurator（可选择 Lever Architecture：Dual-Spring 9-Bar Classic / Direct Manual Variable Pressure / Twin-Group Studio；选择 Roast Profile：Light Nordic / Medium Milanese / Traditional Ristretto；挑选 Chassis Finish：Brushed 316L Steel / Matte Obsidian / Raw Copper；并选择 Wood Trim：Italian Walnut / Smoked Oak / Ebony，同时观看实时动画 SVG 的 Bar-Pressure vs Seconds Extraction Curve 重绘预浸润爬升段、9.2-bar 峰值平台、自然弹簧压力衰减、锅炉热质量 kg、干重、分配交付周数，以及定制价格，并保存至滑出式 Allocation Dossier Drawer，持久化于 localStorage）、Three-Plate Engineering & Extraction Showcase（Naked Portafilter Golden Crema、Twin Analog Brass Pressure Gauges、CNC Naval Brass Thermo-Siphon Internals）、Walnut Portafilter Kit & Milanese Tasting Salon 展区（./images/walnut-portafilter-kit.webp 与 ./images/milanese-tasting-bar.webp），内含 4 阶段 Bench-Calibration Protocol，以及 Private Tasting Workshop & Allocation Inquiry Band。

- 受众：奢华意式浓缩咖啡硬件商、定制工业设计制造商、精品咖啡工程品牌，以及建筑酒店空间规格制定者。
- 目标：呈现米兰机械加工的严谨、触觉化的弹簧杠杆萃取权威感与永恒的材料持久性，同时将收藏家与咖啡馆转化为已配置的建造分配。
- 语调：建筑感、精密加工感、感官丰富、克制——米兰工业工程专著与仪式感咖啡吧的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 种杠杆架构（含精确的 SVG 提取压力曲线坐标（0–36s，0–10 bar））、3 种烘焙预设、3 种底盘金属、3 种木质饰面、3 个编号机器型号和 4 个台架校准阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的摄影图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 浓缩咖啡工坊名称（默认：“Leva Officina”）。虚构的米兰杠杆式浓缩咖啡工程工坊名称
- [ATELIER_CITY] — 工程城市（默认：“Milan & Turin”）。虚构的意大利工坊城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Nine bars of silence, milled from solid brass and steel.”）。7-11 个词的工业奢华风格标题
- [MACHINE_BASE] — 机器起售价（默认：“€5,400”）。编号单头杠杆式机器的起售价
- [ATELIER_EMAIL] — 工坊咨询邮箱（默认：“officina@levaofficina.example”）。虚构工程工坊邮箱
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/lever-espresso-machine-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/lever-espresso-machine-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
