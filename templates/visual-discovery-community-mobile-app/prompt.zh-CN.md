> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 视觉发现社区移动应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个真正的三断点响应式视觉发现社区 PWA，面向 [BRAND]，这是一个由 [MEMBER_COUNT] 名成员组成的社区，分享来自 [CITY] 及周边地区的 [COMMUNITY_TOPIC]。零虚假手机边框：移动端（< 768px）采用 2 列瀑布流信息流和固定底部标签栏（Explore、Following、Post、Saved），而桌面端（>= 1024px）则扩展为左侧导航栏和 4 列瀑布流信息流。功能包括话题标签页、实时搜索、统一的编辑风格摄影、带多幻灯片查看器和串式评论的交互式笔记详情面板、自定义 Saved 看板，以及一个可用的 Create Post 编辑器，持久化到 localStorage。

- 受众：设计爱好者、家居造型师、独立创客和创作者，他们在手机和桌面上发现并保存视觉生活方式灵感。
- 目标：提供轻松、触感十足的视觉浏览、保存和发布社区体验，在手机上感觉原生，在桌面显示器上感觉开阔。
- 基调：温暖、编辑风格、精选、触感十足且社区驱动。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（600、700、800）和 @fontsource/inter（400、500、600）。
  - 将所有 6 张生成的编辑风格 WebP 照片下载到 public/images/，并使用相对路径（'./images/...'）引用它们，以便静态托管正常工作。
  - 将所有种子笔记（至少 10 条丰富的视觉笔记，复用 6 张风格统一的照片，采用不同的取景/轮播）、创作者、主题标签、默认评论和收藏板集中到 src/content.ts 中；将点赞、书签、关注、评论、自定义收藏板和新创建的帖子持久化到 localStorage 中。
  - 实现安全的底部内边距（移动端 pb-24），使固定的底部标签栏永远不会遮挡瀑布流卡片的最后一行。

## 变量
- [BRAND] — 社区应用名称（默认：“Looma”）。简短的自创视觉社区品牌
- [COMMUNITY_TOPIC] — 社区主题（默认：“interiors, ceramics, desk setups and daily craft”）。成员拍摄和分享的内容
- [CITY] — 精选城市（默认：“Copenhagen & Seattle”）。虚构的编辑型社区中心
- [MEMBER_COUNT] — 社区规模（默认：“82,400 curators”）。简短的成员数量标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/visual-discovery-community-mobile-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/visual-discovery-community-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
