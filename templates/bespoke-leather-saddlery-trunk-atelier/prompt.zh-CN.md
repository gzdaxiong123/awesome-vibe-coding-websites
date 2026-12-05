> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制皮革马具箱工坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的传家级直营鞍具旗舰店，[BRAND] 是一个虚构的欧洲植鞣马具皮革与旅行箱工坊，位于 [ATELIER_CITY]。首屏以浓郁的明暗对照（chiaroscuro）主视觉开场，核心是一张微距棚拍照片：手工缝制的干邑色马具皮革旅行箱边角，配实心铸黄铜搭扣（./images/hero-bridle-trunk.webp），左侧留出沉静的浓缩咖啡色阴影，用于承载 Fraunces 展示字体、每英寸针数工艺指标，以及通往 Patina Aging Timeline 与 Bespoke Trunk Commission Builder 的路径。页面依次流经：标志性交互式植鞣革包浆老化时间轴滑块（可在 3 种皮料——Natural Vachetta、Cognac Bridle、Deep Havana——之间连续拖动，从 Year 0 Fresh Cut → Year 1 Sunlit Honey → Year 5 Travel Amber → Year 10 Burnished Chestnut，实时观察触感色板渐变、表面光泽、折痕包浆笔记与推荐的牛脂/蜂蜡保养节奏在卷起皮革皮料图版 ./images/rolled-leather-hides.webp 旁动态更新）、精选鞍具与旅行箱目录（含交互式皮色选择器、五金饰面切换（Unlacquered Cast Brass / Brushed Palladium），以及实时 3 首字母盲压印预览，并汇入持久化于 localStorage 的侧滑 Atelier Commission Bag）、三章工作台工艺随笔（Twin-Needle Linen Saddle Stitch、Forged Pricking Irons & Awls、Oak-Bark Pit Tanning），以及 Private Limestone Salon Appointment 预约带。

- 受众：定制皮革工艺工坊、手工鞍具制造商、奢华旅行箱工坊，以及传家质感 DTC 品牌。
- 目标：传达世代级的耐用性、植鞣革包浆的浪漫，以及一丝不苟的手工缝制，同时将藏家转化为定制旅行箱与皮具委托客户。
- 语调：传家、触感、克制、深具工艺感——欧洲传统鞍具工作台遇上建筑感沙龙。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 种皮革皮料及其 10 年包浆色阶、5 件定制皮革单品、五金饰面以及终身重新缝线规格保留在 src/content.ts 中。
  - 将所有 6 张生成的摄影图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 马具工坊名称（默认：“Maison Varenne”）。虚构的欧洲高级定制皮革马具与旅行箱品牌名
- [ATELIER_CITY] — 工坊所在城市（默认：“Lyon & Florence”）。虚构的欧洲马具城市
- [HERO_HEADLINE] — 主视觉标题（默认：“Oak-bark bridle leather saddle-stitched strictly by two needles.”）。6-10 个词的传家工艺标题
- [TRUNK_PRICE] — 旗舰周末旅行箱价格（默认：“€3,850”）。高级定制周末旅行箱起价
- [SALON_EMAIL] — 高级定制沙龙邮箱（默认：“salon@maisonvarenne.example”）。虚构的高级定制咨询邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/bespoke-leather-saddlery-trunk-atelier（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bespoke-leather-saddlery-trunk-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
