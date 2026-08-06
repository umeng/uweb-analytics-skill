# uweb-analytics-skill

**An [Agent Skill](https://www.anthropic.com/news/skills) that teaches AI coding assistants to integrate Umeng+ U-Web web analytics correctly.**
**一个让 AI 编程助手正确接入「友盟+ U-Web 网站统计」的 Agent Skill。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

---

## English

AI coding tools (Cursor, Claude Code, 通义灵码, Qoder, …) increasingly write the analytics
code for new websites and H5 pages. This skill packages the official U-Web integration
knowledge into a portable `SKILL.md`, so that when you ask your assistant to “add web
analytics”, it generates the **right** code the first time — correct script placement, the
`_czc` tracking APIs, and single-page-app page-view handling.

U-Web is script-tag based: there is **no npm package**. Everything runs through the global
array `_czc`.

### What's inside

| Path | Purpose |
|---|---|
| [`SKILL.md`](./SKILL.md) | The skill itself — when to use it, the core snippet, all 5 `_czc` APIs, SPA rules, pitfalls. |
| [`references/api-reference.md`](./references/api-reference.md) | Full API parameters, limits, open-compute-platform events, delay-click helper. |
| [`references/frameworks.md`](./references/frameworks.md) | Copy-paste recipes for static HTML, Vue, React, Next.js, Nuxt. |
| [`install/README.md`](./install/README.md) | How to install the skill in Claude Code, Cursor, 通义灵码, Qoder, and others. |

### Quick install

Claude Code (personal):
```bash
git clone https://github.com/umeng/uweb-analytics-skill \
  ~/.claude/skills/uweb-analytics-integration
```
See [`install/README.md`](./install/README.md) for Cursor / 通义灵码 / Qoder and other tools.

### Try it

Ask your assistant: *“在我的 Next.js 项目里接入友盟 U-Web 网站统计，站点 id 用 12345678。”*
It should place the tracking script before `</body>`, use guarded `window._czc.push([...])`
calls, and report SPA route changes while skipping the first (auto-reported) page view.

### Runnable examples

For full runnable projects across five frameworks, see the companion repo
[**uweb-web-demo**](https://github.com/umeng/uweb-web-demo).

### Official links

- Product｜产品官网: https://www.umeng.com/web
- Docs｜开发文档: https://developer.umeng.com/docs/67963/cate/67963

---

## 中文

AI 编程工具（Cursor、Claude Code、通义灵码、Qoder 等）正越来越多地为新网站和 H5 页面
编写统计代码。本 Skill 将友盟 U-Web 的官方接入知识打包成可移植的 `SKILL.md`：当你让助手
「接入网站统计」时，它能**一次生成正确的代码**——正确的脚本位置、`_czc` 埋点 API、以及
单页应用的 PV 处理。

U-Web 基于脚本标签接入，**没有 npm 包**，所有埋点都通过全局数组 `_czc` 完成。

### 目录内容

| 路径 | 用途 |
|---|---|
| [`SKILL.md`](./SKILL.md) | Skill 本体：何时使用、核心统计代码、5 个 `_czc` API、SPA 规则、注意事项。 |
| [`references/api-reference.md`](./references/api-reference.md) | API 参数详解、限制、开放计算平台事件、延迟跳转脚本。 |
| [`references/frameworks.md`](./references/frameworks.md) | 静态 HTML、Vue、React、Next.js、Nuxt 的接入片段。 |
| [`install/README.md`](./install/README.md) | 在 Claude Code / Cursor / 通义灵码 / Qoder 等工具中的安装方法。 |

### 快速安装

Claude Code（个人级）：
```bash
git clone https://github.com/umeng/uweb-analytics-skill \
  ~/.claude/skills/uweb-analytics-integration
```
其他工具见 [`install/README.md`](./install/README.md)。

### 试用

对助手说：*「在我的 Next.js 项目里接入友盟 U-Web 网站统计，站点 id 用 12345678。」*
它应把统计脚本放在 `</body>` 前，使用带判空的 `window._czc.push([...])`，并在单页路由
切换时上报 PV、同时跳过首次（已自动上报的）PV。

### 可运行示例

五种框架的完整可运行示例见配套仓库
[**uweb-web-demo**](https://github.com/umeng/uweb-web-demo)。

### 官方链接

- 产品官网：https://www.umeng.com/web
- 开发文档：https://developer.umeng.com/docs/67963/cate/67963

---

## Contributing｜贡献

Issues and PRs welcome — especially additional framework recipes and corrections that keep
the skill in sync with the official docs.

## License

[MIT](./LICENSE) © 2026 Umeng+ (https://www.umeng.com)
