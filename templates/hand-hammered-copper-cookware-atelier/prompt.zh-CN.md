> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 手工锤制铜制厨具工坊

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的明亮诺曼底铜匠旗舰之作——一家位于 [ATELIER_TOWN] 的虚构手工锤制 3mm 锡内衬实心铜炊具工坊。页面展开即呈现阳光洒落的石灰岩厨房主视觉，以递进式重型手工锤制铜制炖锅为核心，配锻造哑光黑铸铁铆接手柄（./images/hero-hammered-copper-pans.webp），左侧以平静的浅色石灰岩留白衬托 Fraunces 展示字体、401 W/mK 铜导热率读数，以及通往交互式热响应比较器和厨房套件档案抽屉的主要操作入口。流程依次经过标志性交互式铜厚度与导热率比较器（切换主金属 3.0mm 手工锤制铜 / 2.0mm 小酒馆铜 / 三层复合不锈钢 / 搪瓷铸铁，选择器皿形状 20cm 炖锅 / 26cm 炒锅 / 32cm 椭圆焖锅，并选择手柄冶金工艺 锻造铸铁 / 实心砂铸青铜，同时观看清晰的实时 SVG 升温与关火降温曲线，将酱汁收汁响应性与其他竞争金属进行对比，并附壁厚 mm、干重 kg、纯锡熔点上限 232°C 以及定制价格，保存至滑入式厨房套件抽屉并持久化于 localStorage）、三板块铜匠与器皿专著（手工平整凹痕与实心铜铆钉、镜亮手工擦拭纯锡内壁、传家宝椭圆烤焖锅）、砧铁工坊与烹饪工作室导轨区块（./images/coppersmith-anvils-bench.webp 和 ./images/hanging-copper-rail.webp），含 4 阶段铜匠与终身重新镀锡规程，以及厨房套件与重新镀锡登记咨询带。

- 受众：传家宝铜炊具工坊、定制烹饪硬件制造商、专业餐厅设备供应商，以及高端厨房设计公司。
- 目标：颂扬热精度、手工平整铜的恒久性以及代代相传的重新镀锡养护，同时将厨师和家庭烹饪者转化为配置传家宝器皿套件的客户。
- 基调：明亮、触感丰富、烹饪级精准、经久不衰——诺曼底铜匠工作台与宁静的法国石灰岩厨房相遇。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、4 个带有 SVG 加热/冷却热曲线数组的炊具冶金配置、3 个带有精确 mm/liter/kg 规格的容器形状、2 种手柄金属、3 件传家容器以及 4 个铜匠工艺阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 铜匠工坊名称（默认：“Cuivre & Marteau”）。虚构的诺曼底手工锤制铜炊具工坊名称
- [ATELIER_TOWN] — 工坊所在地区（默认：“Villedieu & Lyon”）。虚构的法国金属加工工作室城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Three millimeters of hammered copper for instant flame control.”）。7-10 个词、强调触感与烹饪工艺的标题
- [VESSEL_BASE] — 起始奶锅价格（默认：“€460”）。20cm 手工锤制、内衬锡的铜制奶锅起始价格
- [ATELIER_EMAIL] — 工坊咨询邮箱（默认：“forge@cuivremarteau.example”）。虚构的铜匠邮箱
- [CREDIT] — 在页脚保留一个小号“Template by VibeFather”链接，指向 https://vibefather.ai/t/hand-hammered-copper-cookware-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/hand-hammered-copper-cookware-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
