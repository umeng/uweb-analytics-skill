---
name: uweb-analytics-integration
description: Integrate Umeng+ U-Web (友盟+ 网站统计, a CNZZ-based web analytics service) into a website or web app. Use this skill when the user asks to add web analytics, page-view / event tracking, UV/PV statistics, conversion or funnel tracking to an HTML page, H5 site, mini-program web view, or a Vue / React / Next.js / Nuxt project. U-Web is script-tag based (global `_czc` object, no npm package).
license: MIT
version: 1.0.0
---

# U-Web Analytics Integration｜友盟+ 网站统计接入

Integrate Umeng+ U-Web web analytics. U-Web is the upgraded product of CNZZ statistics
and is integrated with a **single JavaScript snippet** — there is **no npm package**.
All tracking goes through the global array `_czc` via `_czc.push([...])`.

## When to use this skill

Trigger this skill when the user wants any of:
- Website / H5 / mini-program-webview traffic statistics (PV / UV / IP, sources, regions).
- Page-view tracking, including single-page-app (SPA) route-change page views.
- Custom event tracking, virtual page views, conversion / funnel analysis.
- Adding analytics to a Vue, React, Next.js, or Nuxt project.

## Prerequisites (ask the user if missing)

1. A U-Web **site id** (`siteid`). It is the `id=` value inside the tracking snippet URL,
   e.g. `z_stat.php?id=YOUR_SITE_ID` → siteid is `YOUR_SITE_ID`.
   Get it from the U-Web console: register at https://www.umeng.com/web →
   工作台【站点列表】add a site → copy from【统计代码】.
2. Whether the target is a **multi-page site** (each HTML page) or a **single-page app**
   (client-side routing). This decides whether route-change page views need manual handling.

Do NOT invent a siteid. If the user has not provided one, insert the placeholder
`YOUR_SITE_ID` and tell the user to replace it.

## Core integration (always required)

Place this snippet immediately before `</body>` on **every** page, and before any other
analytics snippet:

```html
<script type="text/javascript" src="https://s4.cnzz.com/z_stat.php?id=YOUR_SITE_ID&web_id=YOUR_SITE_ID"></script>
```

For a full-site rollout, inject it via a shared layout/template so every page includes it.
Do not place it inside an IFRAME or popup (referrer will be lost). The site domain
registered in the console must be the real serving domain.

### Async variant (optional)

```html
<script>(function(){var el=document.createElement('script');el.type='text/javascript';el.charset='utf-8';el.async=true;var ref=document.getElementsByTagName('script')[0];ref.parentNode.insertBefore(el,ref);el.src='https://w.cnzz.com/c.php?id=YOUR_SITE_ID&async=1';})();</script>
```

IMPORTANT: If you switch to the async snippet, **remove the sync snippet** — keeping both
double-counts data.

## Tracking APIs (global `_czc`)

Always guard calls: `window._czc && window._czc.push([...])`.

| API | Call | Purpose |
|---|---|---|
| `_setAccount` | `_czc.push(['_setAccount', siteid])` | Bind the receiving siteid when a page has multiple snippets. Must come **before** other APIs and the snippet. |
| `_setAutoPageview` | `_czc.push(['_setAutoPageview', bool])` | Toggle auto page view (default `true`). Set `false` before rewriting the URL to avoid double PV. |
| `_trackEvent` | `_czc.push(['_trackEvent', category, action, label, value, nodeid])` | Custom event. `category`+`action` required; `value` must be an integer; strings ≤255 chars. |
| `_trackPageview` | `_czc.push(['_trackPageview', content_url, referer_url])` | Virtual / manual page view. `content_url` is a relative path starting with `/`. |
| `_setUUid` | `_czc.push(['_setUUid', uuid])` | Report a custom user id (≤128 chars) to link with the Umeng id. |

```html
<!-- event -->
<button onclick="window._czc && window._czc.push(['_trackEvent','home','purchase','moutai',14999])">Buy</button>
<!-- virtual page view -->
<script>window._czc && window._czc.push(['_trackPageview','/download/app.exe','https://mysite.com/list/']);</script>
```

## Single-page apps (SPA)

An SPA route change does not request new HTML, so page views need handling. Two options:

- **Console auto-collect (no code):** 工作台【设置】→【插件市场】→【单页设置】, wait ~5 min.
  When this is on, do NOT also fire `_trackPageview` manually or you will double-count.
- **Manual `_trackPageview` on each route change** (when console auto-collect is off).
  CRITICAL: the initial page load already reports one auto page view, so **skip the first**
  route event to avoid double-counting the landing PV.

## Framework recipes

Read `references/frameworks.md` for copy-paste snippets covering static HTML, Vue (vue-router),
React (react-router), Next.js (App Router with `next/script`), and Nuxt (client plugin).
Each recipe uses the manual-`_trackPageview` approach with first-view skipping.

Read `references/api-reference.md` for full parameter details, limits, the open-compute-platform
event deployment, and the delay-click (report-then-navigate) helper.

## Constraints & pitfalls

- Event string params ≤255 chars; `value` must be an integer.
- Event diversity (category × action × label combinations) should stay ≤10000; reports show top 1000 events.
- `uuid` ≤128 chars. Heatmap works on HTTPS only.
- Snippet placement: before `</body>` and before other analytics snippets; `_setAccount` /
  `_setAutoPageview` must precede the snippet.
- To stop billing for a site, delete the site in the console AND remove its JS — otherwise it keeps reporting.

## Verification

After integrating, tell the user to: open the page, then check the U-Web console real-time
report (实时) for the incoming PV; for events, trigger the action and confirm it appears under
事件分析. New sites may take a few minutes to show data.
