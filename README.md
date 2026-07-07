# Zhoushuren Writing Studio

[中文说明](README.zh-CN.md)

<p align="center">
  <img src="assets/zhoushuren-logo.svg" alt="Zhoushuren Writing Studio logo" width="260">
</p>

Zhoushuren Writing Studio is an agent-ready editorial system for producing publish-ready writing in Chinese and English.

It supports WeChat articles, Medium/Substack essays, research notes, op-eds, founder memos, speeches, data storytelling, statistical graphics, HTML previews, and complete publishing packages.

The goal is simple: turn a rough idea, draft, notes, transcript, or research question into work that has a point of view, reads like a human wrote it, cites serious sources, and looks ready to publish.

## What It Produces

- `final.md`: publish-ready article, essay, memo, speech, or research note.
- Platform preview: `wechat-ready.html`, `medium-ready.html`, or clean web HTML.
- Visual assets: covers, timelines, evidence cards, mechanism diagrams, data charts, statistical atlases, maps, word clouds, or source-backed explainers.
- `publishing-note.md`: title options, subtitle/deck, social copy, source cautions, visual notes, paste steps, and AI-feel cleanup notes.

## Core Standard

Strong writing needs more than fluent paragraphs.

This workflow checks for:

- a clear, arguable stance
- a title with tension and search value
- a concrete opening
- paragraph rhythm that works on mobile
- serious source discipline
- human sentence texture
- visuals that raise the article's perceived quality
- data graphics that clarify the argument
- platform-specific packaging
- a final QA gate before release

If a paragraph, chart, or cover could appear in any article on the internet, it usually needs to be rebuilt.

## Examples

- [Chinese WeChat article sample](examples/fable-zhipu/final.md)
- [WeChat HTML preview sample](examples/fable-zhipu/wechat-ready.html)
- [English research article sample](examples/ai-data-centers/final.md)
- [Medium-style HTML preview sample](examples/ai-data-centers/medium-ready.html)
- [Research charts and atlas sample](examples/ai-data-centers/charts)

## Workflow Modules

Start with:

- [SKILL.md](SKILL.md)

## Install As A Plugin

This repository is packaged for both marketplace-style plugin installation and direct agent reading.

Codex / OpenAI-style marketplace:

```bash
codex plugin marketplace add https://github.com/WhispeRre/zhoushuren-writing-studio
```

Claude-style marketplace:

```bash
claude plugin marketplace add https://github.com/WhispeRre/zhoushuren-writing-studio
```

If your agent does not support plugin marketplaces yet, point it at:

```text
AGENTS.md
```

or copy this skill folder into your agent's skills directory:

```text
plugins/zhoushuren-writing-studio/skills/zhoushuren-writing-studio
```

For chat-only tools such as DeepSeek, Doubao, Kimi, Qwen, or a browser chatbot, use the copy-paste prompt pack:

- [DeepSeek / Doubao prompt pack](prompts/deepseek-doubao.md)

The chat-only path cannot install a plugin, but it can follow the same editorial workflow if you paste the prompt, then paste your topic, draft, notes, or source links.

Plugin manifests:

- [Codex manifest](plugins/zhoushuren-writing-studio/.codex-plugin/plugin.json)
- [Claude manifest](plugins/zhoushuren-writing-studio/.claude-plugin/plugin.json)
- [Codex marketplace](.agents/plugins/marketplace.json)
- [Claude marketplace](.claude-plugin/marketplace.json)

Core references:

- [references/editorial-lessons.md](references/editorial-lessons.md): hard-won rules for titles, stance, anti-AI prose, WeChat rhythm, and cover quality.
- [references/human-voice.md](references/human-voice.md): human voice editing and AI-feel reduction.
- [references/source-quality.md](references/source-quality.md): top-tier source rules.
- [references/research-data.md](references/research-data.md): research and evidence discipline.
- [references/data-visuals.md](references/data-visuals.md): chart selection and statistical graphics.
- [references/visual-production.md](references/visual-production.md): visual direction and production rules.
- [references/editorial-qa.md](references/editorial-qa.md): final editorial checks.
- [references/release-gate.md](references/release-gate.md): go-live quality gate.

Platform references:

- [references/wechat/chinese-finance-tech-writing.md](references/wechat/chinese-finance-tech-writing.md): Chinese finance and technology article patterns.
- [references/wechat/wechat-layout-patterns.md](references/wechat/wechat-layout-patterns.md): WeChat mobile reading rhythm and layout archetypes.
- [references/wechat/layout-wechat.md](references/wechat/layout-wechat.md): WeChat-ready layout guidance.
- [references/medium-writing-patterns.md](references/medium-writing-patterns.md): English Medium/Substack-style essays.
- [references/platform-formats.md](references/platform-formats.md): platform-specific format choices.

## Visual Principle

The visual style must come from the article.

No default dark mode. No default purple. No generic tech cards. No chart added just to look serious.

Before creating a visual, choose the job:

- cover
- proof
- explanation
- transition
- comparison
- statistical evidence
- share-card packaging

Then choose the direction from the story:

- Clean Analyst: finance, strategy, market analysis, public data
- Event Pricing Board: regulatory shock, market repricing, valuation narrative
- Public Ledger: policy, institutions, filings, public records
- Energy / Infrastructure Report: power, climate, industrial systems, logistics
- Product Interface: SaaS, AI workflow, enterprise software
- Data Evidence: statistics, comparisons, source-backed claims
- Human Profile: founders, teams, interviews
- Conceptual Cover: abstract thesis when the metaphor is strong enough

Rejected cover patterns include literal mountain/flag/summit graphics, cheap up-arrows, generic node maps, unreadable tiny labels, decorative dark plates, and private metaphors the reader has to decode.

## Source Standard

Background research must use serious sources.

Preferred:

- official company announcements and documentation
- regulators, agencies, standards bodies, and court records
- primary datasets and research institutions
- audited public filings
- reputable business, technology, and financial publications with named reporting

Rejected:

- generic SEO explainers
- unsourced statistics pages
- AI-summary pages
- random blogs with no primary trail
- reposts and screenshot-only evidence

## Agent Compatibility

Works with:

- Claude Code
- Claude CLI
- Codex CLI
- local CLI agents that can read files, browse/search when needed, rewrite drafts, run scripts, and produce Markdown/HTML/SVG outputs

Search keywords:

- Zhoushuren Writing Studio
- WeChat article workflow
- Medium writing workflow
- Claude Code writing skill
- Claude CLI writing workflow
- Codex CLI writing skill
- AI human voice editing
- data storytelling workflow
- research essay workflow
- statistical graphics workflow

## Quality Gate

Before release:

- the central stance is visible
- the title has tension and search value
- no unsupported factual claims remain
- no weak source chain remains
- no generic AI filler remains
- no invented strategy/product frame remains
- no decorative chart remains
- no default visual style remains
- the cover improves the article's perceived quality
- HTML image paths work
- mobile layout is readable

---

# Zhoushuren Writing Studio 中文说明

Zhoushuren Writing Studio 是一套面向 AI agent 的写作与出版工作流，用来生产可发布的中文和英文内容。

它可以处理微信公众号文章、Medium/Substack 英文长文、研究笔记、观点文章、创始人备忘录、演讲稿、数据叙事、统计图、信息图、HTML 预览和完整发布包。

目标很明确：把一个粗糙主题、草稿、访谈、资料包或研究问题，推进成一篇有观点、有人味、有来源、有排版、有视觉质量的成稿。
