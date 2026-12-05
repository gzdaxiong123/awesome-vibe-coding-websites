> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 号角音箱与电子管音频工坊（Horn Speaker & Tube Audio Atelier）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的温暖发烧友工艺旗舰，这是一家位于 [STUDIO_CITY] 的虚构号角扬声器与真空管放大器工坊。页面以黄金暮色雪松聆听室主视觉开场，主体是一台由涂油胡桃木与堆叠波罗的海桦木制成的巨型指数号角扬声器（./images/hero-birch-horn-speaker.webp），左侧以沉静的烟熏胡桃木留白衬托 Fraunces 展示字体、101dB 灵敏度读数，以及通往交互式房间声学配置器与试听档案抽屉的主要操作入口。页面依次流经：标志性交互式聆听室声学与电子管搭配配置器（滑动房间面积 18–65 m²，选择号角架构 Compact Coaxial 96dB / Reference Birch Tractrix 101dB / Twin-Bass Field-Coil 104dB，选择电子管拓扑 300B 8W SET / 2A3 3.5W Triode / KT88 28W Push-Pull，并选择木皮饰面 Oiled Walnut / Smoked Oak / Baltic Birch，同时实时更新 SVG 频率响应 28Hz–22kHz 与指向性图、余量 SPL dB、灵敏度效率、交付周数，以及定制配对估价，并保存至持久化于 localStorage 的滑出式聆听档案抽屉）、三板块工艺与冶金专论（发光的 300B 三极管灯丝、点对点银质塔柱布线、层压桦木号角喉部工艺）、步进衰减器与东京—哥本哈根聆听沙龙板块（./images/stepped-attenuator-panel.webp 与 ./images/japanese-listening-salon.webp），其中包含 4 阶段 120 小时煲机协议，以及一个私人聆听试听横幅。

- 受众：定制高端音响扬声器制造商、发烧友电子管放大器工坊、聆听酒吧建筑师，以及奢华声学工艺品牌。
- 目标：传达温暖的三极管亲密感、手工层压声学木工艺与精密点对点电子技术，同时将发烧友与建筑师转化为按房间匹配的试听档案。
- 语调：温暖、静谧、共鸣、模拟般精准——东京爵士喫茶店的亲密感遇上丹麦橱柜制作工艺。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 种号角架构、3 种电子管放大器拓扑、3 种木饰面、SVG 频率响应曲线数据点、3 套参考系统和 4 个工坊校准阶段保留在 src/content.ts 中。
  - 将全部 6 张生成的图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 音频工坊名称（默认：“Klang & Kissa”）。虚构的日丹号角音频工作室名称
- [STUDIO_CITY] — 工坊城市（默认：“Kyoto & Aarhus”）。虚构的号角与电子管工坊城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Birch acoustic horns voiced for single-ended triode warmth.”）。7-10 个词、富有意境的音频工艺标题
- [SYSTEM_BASE] — 起步系统价格（默认：“€14,800”）。定制号角对或一体化 300B 系统的起步价格
- [STUDIO_EMAIL] — 试听室邮箱（默认：“listening@klangkissa.example”）。虚构的工作室邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/horn-speaker-tube-audio-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/horn-speaker-tube-audio-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
