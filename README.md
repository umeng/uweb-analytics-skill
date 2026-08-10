# Umeng+ U-Web Analytics Skill

友盟+ U-Web 网站统计的独立 Agent Skill 入口，用于指导 AI 编程助手在 HTML、H5、Vue、React、Next.js、Nuxt 和 SPA 项目中正确接入 U-Web。

## 统一能力来源

本项目已经与友盟统一技能库保持一致：

- [umeng-skills-index](https://github.com/umeng/umeng-skills-index)
- [U-Web 统计 SDK 集成规范](https://github.com/umeng/umeng-skills-index/blob/main/references/skills/uweb-analytics-integration.md)

本仓库的 [SKILL.md](./SKILL.md) 是独立兼容入口，并同步采用上述统一规范。若两处内容存在差异，以 umeng-skills-index 中的版本为准。

## 能力范围

- 获取并校验 U-Web siteid
- HTML/H5 同步或异步接入
- Vue、React、Next.js、Nuxt 接入
- SPA 自动 PV 与手动 _trackPageview
- 自定义事件 _trackEvent
- 用户标识 _setUUid
- 无数据、PV 重复、SPA 路由、代码部署顺序等问题排查

## 安装

git clone https://github.com/umeng/uweb-analytics-skill.git ~/.claude/skills/uweb-analytics-integration

不同 AI 编程工具的 Skills 目录可能不同，请以对应工具的官方说明为准。

## 使用示例

安装后可以直接询问：

- “在我的 HTML 网站中接入友盟 U-Web，Site ID 使用占位符。”
- “在 Next.js 项目中接入 U-Web，并处理 SPA 路由 PV。”
- “排查 U-Web 接入后没有数据的问题。”
- “为购买按钮增加 U-Web 自定义事件。”

不要自行生成真实 siteid。用户未提供时，应保留 YOUR_SITEID 占位符并提示替换。

## 官方资料

- [U-Web 产品文档](https://developer.umeng.com/docs/67963/cate/67963)
- [友盟开发者中心](https://developer.umeng.com)
