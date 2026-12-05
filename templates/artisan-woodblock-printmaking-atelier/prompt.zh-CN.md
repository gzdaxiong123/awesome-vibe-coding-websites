> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 匠人木版画工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的静谧京都风格木版画（mokuhanga）旗舰网站，[BRAND] 是一家虚构的手工雕刻樱木与楮纸（kozo-washi）版画工坊，位于 [STUDIO_CITY]。网站开场是一个阳光洒落的桧木工作台主视觉区，核心是一块深雕抽象波浪山樱木版，旁边放着竹鞘马连（baren）和刚印好的靛蓝与赭石凸版版画（./images/hero-carved-cherry-woodblock.webp），左侧留出平静的负空间，用于呈现 Fraunces 展示字体、版次参数，以及通往交互式多版套准工作室（Interactive Multi-Block Registration Studio）和版画作品集抽屉（Print Folio Drawer）的主要操作入口。网站依次呈现：标志性交互式多版色彩套准与版次工作室（可单独开关 4 个雕刻木版版次：01 Sumi Key Block / 02 Prussian Indigo Wave Pass / 03 Raw Ochre Horizon Pass / 04 Vermilion Mineral Accent，可选择 Kozo Washi Weight 42gsm Thin Kozo / 68gsm Museum Hosho / 90gsm Heavy Echizen，并选择 Burnishing Pressure Whisper Bokashi / Crisp Solid，同时查看实时分层 SVG 木版印刷套准样张，其中显示 kento 角标对齐标记、颜料半透明叠印、版次数量，以及保存到滑出式版画作品集抽屉（Print Folio Drawer）并持久化在 localStorage 中的作品集价格）、三版版次与颜料库（Damp Kozo Washi Drying Rails、Mineral Pigment Ceramic Bowls、Sunlit Hinoki Printmaking Studio）、樱木雕刻与马连磨印流程（./images/cherry-woodblock-macro.webp 和 ./images/woodblock-gouges-linen.webp），以及收藏家作品集与艺术家驻留咨询区。

- 受众：纯艺术木版画工坊、档案级纸张版画出版商、当代画廊策展人和版次收藏家。
- 目标：展示多版 kento 套准精度、水性矿物颜料的半透明效果和楮纤维的持久性，同时将收藏家转化为签名版次购买和工作室参观。
- 基调：安静、触感、严谨、氛围感——阳光洒落的京都版画工作台与博物馆级版次专著相结合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将所有品牌变量、4 个可切换的木版画印次（带矿物颜料 SVG 图层）、3 种楮纸克重、2 种 bokashi 压印模式、3 个限量版画版本和 4 个木版画工艺阶段保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [BRAND] — 版画工作室名称（默认："Sakura & Kento"）。虚构的日式木版画工作室名称
- [STUDIO_CITY] — 工作坊所在城市（默认："Kyoto & Matsumoto"）。虚构的日本木版画工作坊城市
- [HERO_HEADLINE] — 主视觉标题（默认："Seasoned mountain cherry carved to print living mineral color."）。7-10 个词的静谧版画工艺标题
- [PRINT_BASE] — 起始版画价格（默认："¥48,000"）。多版限量版画的起始价格
- [STUDIO_EMAIL] — 作品集咨询邮箱（默认："folio@sakurakento.example"）。虚构的版画工作室邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/artisan-woodblock-printmaking-atelier（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/artisan-woodblock-printmaking-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
