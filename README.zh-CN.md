# 周树人写作工坊

<p align="center">
  <img src="assets/zhoushuren-logo.svg" alt="Zhoushuren Writing Studio logo" width="260">
</p>

周树人写作工坊是一套面向 AI agent 的写作与出版工作流，用来生产可发布的中文和英文内容。

它支持微信公众号文章、Medium/Substack 英文长文、研究笔记、观点文章、创始人备忘录、演讲稿、数据叙事、统计图、HTML 预览和完整发布包。

它的目标很明确：把一个粗糙主题、草稿、访谈、资料包或研究问题，推进成一篇有观点、有人味、有来源、有排版、有视觉质量的成稿。

## 能交付什么

- `final.md`：可发布正文、长文、备忘录、演讲稿、评论或研究笔记。
- 平台预览：`wechat-ready.html`、`medium-ready.html` 或干净网页 HTML。
- 视觉资产：封面、时间轴、证据卡、机制图、数据图、统计图谱、地图、词云或有来源的信息图。
- `publishing-note.md` 或 `发布说明.txt`：标题组、副标题、社交文案、来源提示、视觉说明、复制发布步骤和 AI 腔清理说明。

## 核心标准

好文章不只是句子流畅。

这套流程会检查：

- 是否有明确、可争论的观点
- 标题是否有张力和搜索价值
- 开头是否具体
- 手机阅读节奏是否顺
- 来源是否严肃
- 句子是否像真人写作
- 视觉是否抬高文章质感
- 数据图是否真的推进论证
- 是否适配目标平台
- 发布前是否通过质量门槛

如果一段话、一张图或一个封面可以放进任何文章里，它通常就需要重做。

## 示例

- [中文公众号文章示例](examples/fable-zhipu/final.md)
- [微信公众号 HTML 预览示例](examples/fable-zhipu/wechat-ready.html)
- [英文研究文章示例](examples/ai-data-centers/final.md)
- [Medium 风格 HTML 预览示例](examples/ai-data-centers/medium-ready.html)
- [研究图表和统计图谱示例](examples/ai-data-centers/charts)

## 工作流入口

从这里开始：

- [SKILL.md](SKILL.md)

如果你的 agent 需要从 `skills/` 目录读取技能，可以使用：

```text
plugins/zhoushuren-writing-studio/skills/zhoushuren-writing-studio
```

如果你的工具不能安装插件，可以使用聊天工具提示词：

- [DeepSeek / Doubao 提示词包](prompts/deepseek-doubao.md)

## 作为插件安装

这个项目同时支持 marketplace 风格安装和普通 agent 直接读取。

Codex / OpenAI 风格 marketplace：

```bash
codex plugin marketplace add https://github.com/WhispeRre/zhoushuren-writing-studio
```

Claude 风格 marketplace：

```bash
claude plugin marketplace add https://github.com/WhispeRre/zhoushuren-writing-studio
```

插件文件：

- [Codex manifest](plugins/zhoushuren-writing-studio/.codex-plugin/plugin.json)
- [Claude manifest](plugins/zhoushuren-writing-studio/.claude-plugin/plugin.json)
- [Codex marketplace](.agents/plugins/marketplace.json)
- [Claude marketplace](.claude-plugin/marketplace.json)

## 核心模块

- [references/editorial-lessons.md](references/editorial-lessons.md)：标题、观点、AI 腔、公众号节奏和封面质量规则。
- [references/human-voice.md](references/human-voice.md)：人话改写和 AI 腔清理。
- [references/source-quality.md](references/source-quality.md)：高质量来源规则。
- [references/research-data.md](references/research-data.md)：研究和证据纪律。
- [references/data-visuals.md](references/data-visuals.md)：图表选择和统计图规范。
- [references/visual-production.md](references/visual-production.md)：视觉方向和生产规则。
- [references/editorial-qa.md](references/editorial-qa.md)：最终编辑检查。
- [references/release-gate.md](references/release-gate.md)：上线交付门槛。

平台模块：

- [references/wechat/chinese-finance-tech-writing.md](references/wechat/chinese-finance-tech-writing.md)：中文财经科技文章模式。
- [references/wechat/wechat-layout-patterns.md](references/wechat/wechat-layout-patterns.md)：公众号手机阅读节奏和版式范式。
- [references/wechat/layout-wechat.md](references/wechat/layout-wechat.md)：公众号交付排版。
- [references/medium-writing-patterns.md](references/medium-writing-patterns.md)：英文 Medium/Substack 长文模式。
- [references/platform-formats.md](references/platform-formats.md)：平台格式选择。

## 视觉原则

视觉风格必须来自文章本身。

不要默认深色科技风，不要默认紫色渐变，不要默认通用科技卡片，也不要为了显得严肃而加图。

每张图都要先明确职责：

- 封面
- 证明
- 解释
- 转场
- 对比
- 统计证据
- 分享卡包装

再根据文章内容选择视觉方向：

- Clean Analyst：财经、策略、市场分析、公共数据
- Event Pricing Board：监管冲击、市场重估、估值叙事
- Public Ledger：政策、机构、文件、公共记录
- Energy / Infrastructure Report：能源、气候、工业系统、物流
- Product Interface：SaaS、AI 工作流、企业软件
- Data Evidence：统计、对比、有来源的主张
- Human Profile：创始人、团队、访谈
- Conceptual Cover：当抽象隐喻足够强时使用

拒绝的封面模式包括：抽象市场叙事里的山峰、旗帜、火箭、廉价上升箭头、通用节点图、手机上看不清的小字、装饰性深色板，以及只有作者自己能理解的隐喻。

## 来源标准

背景研究必须使用严肃来源。

优先使用：

- 公司官方公告和文档
- 监管机构、政府部门、标准组织和法院记录
- 一手数据集和研究机构
- 经审计的公开文件
- 有署名、有来源链的商业、科技和财经报道

拒绝使用：

- 通用 SEO 解释文
- 无来源统计页面
- AI 汇总页
- 没有一手链路的随机博客
- 搬运和截图证据

## 质量门槛

发布前必须确认：

- 中心观点可见
- 标题有张力和搜索价值
- 没有无来源的事实主张
- 没有薄弱来源链
- 没有通用 AI 填充段落
- 没有编造出来的战略、产品或架构概念
- 没有装饰性图表
- 没有默认视觉模板
- 封面提高文章质感
- HTML 图片路径可用
- 手机阅读排版可读
