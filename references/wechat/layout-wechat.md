# WeChat Layout Guidelines / 公众号交付排版

Use this module when producing WeChat-ready HTML, Word, or paste-ready packages.

## 1. Main Delivery Shape

Preferred formal package:

- `final.md`
- `wechat-ready.html` or paste-ready article HTML
- cover and figure originals
- `发布说明.txt`
- source and visual notes

If the user requests Word-first delivery, create a `.docx` in addition to HTML.

## 2. Page Rhythm

Use:

- body font around 16px
- line height around 1.75
- restrained heading hierarchy
- paragraph spacing larger than sentence spacing
- short captions
- no nested decorative cards

Avoid:

- desktop dashboard layouts
- long gray text walls
- tiny chart labels
- random color blocks
- decorative quote boxes that do not carry meaning

## 3. Hierarchy

Order:

1. cover or title-safe visual
2. headline
3. deck / summary
4. opening scene or conflict
5. section headings with thought
6. body and visuals
7. source or note section if needed

## 4. Image Rules

Each image needs:

- setup sentence before it
- short caption or note
- follow-up sentence after it
- source or production route in release note

Never let the image carry a claim that the text does not support.

## 5. HTML Backup

For paste-ready HTML:

- use inline or self-contained CSS when platform compatibility matters
- avoid external scripts
- keep image paths relative and simple
- test at phone width
- keep tables narrow or convert them to cards

## 6. Publishing Note Template

```text
标题:
备选标题:
摘要:

发布流程:
1. 复制正文 HTML / Word 内容
2. 替换封面图
3. 检查图片路径
4. 手机预览

图片清单:
- cover.svg / cover / deterministic SVG / no external license
- fig01.svg / mechanism / deterministic SVG / source: [link]

来源清单:
- [source name] / [date] / [link] / [used for]

未解决占位:
- [TK]

敏感措辞:
- [note]

上线检查:
- 手机 390px 预览: 已检查 / 问题已修正
- AI 腔扫描: 已清理
- 图片职责: 每张已标注
- 图片可读性: 已检查
- 数字与事实: 已对照清单
- 授权与来源: 已登记
```
