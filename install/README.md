# Install in AI coding tools｜在 AI 编程工具中安装

`uweb-analytics-integration` is a portable [Agent Skill](https://www.anthropic.com/news/skills)
— a `SKILL.md` plus reference files. Once installed, your AI coding assistant will generate
**correct U-Web integration code** (script placement, `_czc` APIs, SPA page-view handling)
whenever you ask it to add web analytics.

The skill is model- and tool-agnostic. Below are install steps for the most common tools.
No authentication is required.

## Claude Code

Personal (all projects):
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/umeng/uweb-analytics-skill ~/.claude/skills/uweb-analytics-integration
```
Or project-scoped (checked into the repo, shared with teammates):
```bash
mkdir -p .claude/skills
git clone https://github.com/umeng/uweb-analytics-skill .claude/skills/uweb-analytics-integration
```
Then in a session just ask, e.g. “给这个 Next.js 项目接入友盟网站统计”. Claude Code
auto-discovers the skill by its `description`.

## Cursor

Cursor uses project rules. Add the skill as a rule the agent always has available:
```bash
mkdir -p .cursor/rules
cp path/to/uweb-analytics-skill/SKILL.md .cursor/rules/uweb-analytics-integration.mdc
cp -r path/to/uweb-analytics-skill/references .cursor/rules/uweb-references
```
Alternatively paste the contents of `SKILL.md` into Cursor Settings → Rules (User or Project).
Reference the framework recipes with `@uweb-references/frameworks.md` when prompting.

## 通义灵码 (Tongyi Lingma)

通义灵码 supports project-level rules / custom context. Place `SKILL.md` and the
`references/` folder into your project’s rules directory (e.g. `.lingma/rules/`), or paste
`SKILL.md` into the 自定义规则 / 项目上下文 setting, then ask 灵码 to “接入友盟 U-Web 网站统计”.

## Qoder

Qoder loads skills from its skills directory:
```bash
git clone https://github.com/umeng/uweb-analytics-skill \
  ~/.qoder/skills/uweb-analytics-integration
```
(Adjust the path if your Qoder skills directory differs.) Qoder then activates the skill by
its `description` when you request web-analytics integration.

## Any other tool

The skill is plain Markdown. If your assistant supports custom instructions / context files,
paste `SKILL.md` (and, when needed, `references/api-reference.md` and
`references/frameworks.md`) into that context. That is enough for the model to generate the
correct snippet and `_czc` calls.

## Verify it works

Ask your assistant: “在我的网站里接入友盟 U-Web，站点 id 使用占位符 YOUR_SITE_ID（不要生成真实 ID），这是一个 React SPA”.
A correctly-loaded skill will:
- place the `s4.cnzz.com/z_stat.php?id=YOUR_SITE_ID&web_id=YOUR_SITE_ID` script before `</body>`,
- use `window._czc.push([...])` guarded calls,
- report route-change page views with `_trackPageview` **and skip the first one**.
