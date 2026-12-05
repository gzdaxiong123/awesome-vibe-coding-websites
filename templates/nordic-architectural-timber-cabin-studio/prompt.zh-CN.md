> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 北欧建筑木屋工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
为 [BRAND] 打造的纪念碑式北欧建筑旗舰网站，[BRAND] 是一家虚构的预制交叉层压木材（CLT）与玻璃荒野小屋工作室，位于 [STUDIO_REGION]。网站开场即呈现戏剧性的蓝调时刻暮色主视觉，核心是一座发光的炭化落叶松玻璃森林小屋，静卧于松林巨石之间（./images/hero-nordic-cabin-dusk.webp），左侧以静谧的松林夜色留白构图，衬托 Fraunces 展示字体、被动式热工 U 值读数，以及通往交互式小屋配置器与场地咨询抽屉的主要操作入口。随后进入标志性的交互式小屋占地与离网能源配置器（可切换 3 种建筑类型——Model S32 32m² Solo Studio、Model F58 58m² Two-Bay Forest Pavilion、Model C94 94m² Courtyard Retreat——选择外立面覆层：炭化落叶松 / 未处理银灰雪松 / 立边咬合锌板，并切换离网附加项：集成屋顶太阳能 6.4kW、悬挑雪松桑拿翼楼、燃木热力壁炉，同时观看一幅清晰的建筑 SVG 俯视平面图实时重绘房间开间、玻璃跨度、以米为单位的尺寸、被动式围护结构 U 值 W/m²K、CLT 固碳净吨数、吊装组装天数，以及实时交钥匙估算，并保存至滑出式场地档案抽屉，持久化于 localStorage），一个三板块建成作品与工艺专著（湖景花旗松壁炉、精密 CNC CLT 榫卯节点、悬挑峡湾桑拿露台），一条从工厂预制到 4 天吊装组装的时间轴，与椴木建筑模型（./images/basswood-scale-model.webp）并列呈现，以及一个场地可行性咨询带。

- 受众：北欧预制建筑工作室、可持续 CLT 小屋建造商、定制模块化住宅建筑师，以及建筑类房地产开发商。
- 目标：传达北欧建筑的静谧感、精密结构工程与离网信心，同时将土地所有者转化为已配置的场地可行性档案。
- 基调：安静、结构感、蓝调时刻的微光、北欧式精准——斯堪的纳维亚建筑专著遇上精密木材加工厂。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有品牌变量、3 种建筑小屋类型（含精确的 SVG 蓝图房间坐标）、3 种外墙覆层规格、3 种离网模块附加组件和 4 个起重机装配阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 建筑工作室名称（默认："Skog & Spant"）。虚构的北欧建筑木屋工作室名称
- [STUDIO_REGION] — 工作室所在地区（默认："Oslo & Gothenburg"）。虚构的斯堪的纳维亚工作室城市
- [HERO_HEADLINE] — 主视觉标题（默认："Precision timber shelters craned silently into Nordic forest."）。6-10 个词的简洁建筑风格标题
- [BASE_TURNKEY] — 32m² 工作室起价（默认："€128,000"）。交钥匙木屋起价
- [STUDIO_EMAIL] — 建筑咨询邮箱（默认："sites@skogspant.example"）。虚构的建筑工作室邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/nordic-architectural-timber-cabin-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/nordic-architectural-timber-cabin-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
