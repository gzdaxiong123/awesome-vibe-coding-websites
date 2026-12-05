> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 铸造青铜五金工坊

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的雕塑感铸造厂旗舰站点——[BRAND] 是一家虚构的建筑砂型铸造硅青铜五金工坊，位于 [FOUNDRY_CITY]。首屏展开为斜射日光下的建筑主视觉，以安装在磨光浅色洞石与橡木上的凹槽深色油擦铸造青铜整体门拉手为锚点（./images/hero-cast-bronze-pull.webp），左侧以平静的石灰岩留白衬托 Fraunces 展示字体、C65500 硅青铜合金参数，以及通往 Interactive Living Patina Studio 与 Architect Sample Box Drawer 的主要操作入口。页面依次流经：Signature Interactive Living Patina Aging Timeline & Hardware Specifier（拖动 0 至 25 年活态氧化滑块，选择五金件 1200mm Pivot Pull / Weighted Mortise Lever / Fluted Cabinet Bar，挑选活态铜锈 Burnished Silicon Bronze / Oil-Rubbed Umber / Coastal Verdigris / Raw White Bronze，并选择门基材 Honed Travertine / Charred Oak / Pale Plaster，同时观看实时 SVG Architectural Door Elevation & 25-Year Patina Color Shift Preview 动态呈现青铜表面色调、实心铸造重量 kg、外伸间隙 mm、铸造交期周数与批发单价，并保存至持久化于 localStorage 的侧滑 Spec Binder Drawer）；Three-Plate Foundry & Realized Architecture Monograph（1,080°C 熔融青铜坩埚浇注、Five-Plate Living Patina Spectrum Board、Museum Travertine & Bronze Handrail）；Green-Sand Molding & Hand-Chasing Bench 区块（./images/sand-cast-levers-bench.webp 与 ./images/bronze-cabinet-hardware.webp），含 4 阶段 Foundry Protocol；以及 Architect Sample Box & Specification Band。

- 受众：建筑五金铸造厂、定制金属加工商、住宅与博物馆建筑师，以及奢华室内选材师。
- 目标：传达实心砂型铸造的材料厚重感、活态铜锈的真实性与建筑规格表的精确性，同时将选材师转化为配置五金规格册与铜锈样品盒的客户。
- 调性：雕塑感、矿物根基、触感、建筑级精确——欧洲青铜铸造厂遇上博物馆专著。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/content.ts 中保留所有品牌变量、3 种具有建筑毫米尺寸的硬件形式、4 种具有 0/5/15/25 年十六进制氧化关键帧的活青铜包浆、3 种门基材、3 个已实现的建筑委托项目，以及 4 个铸造阶段。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 青铜铸造厂名称（默认："Fonderie Brume"）。虚构的建筑用砂型铸青铜铸造厂名称
- [FOUNDRY_CITY] — 铸造厂所在地（默认："Antwerp & Verona"）。虚构的欧洲青铜铸造厂城市
- [HERO_HEADLINE] — 主视觉标题（默认："Solid sand-cast bronze that records every passing hand."）。7-10 个词、强调触感的建筑类标题
- [PULL_BASE] — 拉手起始价格（默认："€640"）。配重式插芯门锁拉手或拉手的起始批发价
- [FOUNDRY_EMAIL] — 行业规格咨询邮箱（默认："spec@fonderiebrume.example"）。虚构的铸造厂咨询邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/cast-bronze-hardware-foundry（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/cast-bronze-hardware-foundry?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
