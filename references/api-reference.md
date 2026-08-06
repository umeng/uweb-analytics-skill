# U-Web API Reference｜埋点 API 详解

> Condensed from the official docs at https://developer.umeng.com/docs/67963/cate/67963.
> All tracking uses the global array `_czc`. Declare `var _czc = _czc || [];` first, and
> guard every call with `window._czc && window._czc.push([...])`.

## Getting the site id

`siteid` is the `id=` value in the tracking snippet URL, e.g. in
`z_stat.php?id=1279776877` the siteid is `1279776877`. Copy the snippet from the U-Web
console:【站点列表】add site →【统计代码】.

## `_setAccount`

```js
_czc.push(['_setAccount', siteid]);
```
Binds which siteid receives subsequent API calls. Required only when a page carries
multiple statistics snippets. Must appear **before** any other API and before the snippet
(recommended in the page head). A single request cannot be sent to multiple sites at once;
different pages may target different siteids.

## `_setAutoPageview`

```js
_czc.push(['_setAutoPageview', false]);
```
Turns automatic page view on/off (default `true`). When you rewrite the URL yourself
(e.g. SPA routing) and report page views manually, set this to `false` first to avoid
double counting.

## `_trackEvent`

```js
_czc.push(['_trackEvent', category, action, label, value, nodeid]);
```
| Param | Required | Notes |
|---|---|---|
| `category` | yes | Event category, e.g. `"video"`. String ≤255. |
| `action` | yes | Action, e.g. `"play"`. String ≤255. |
| `label` | no | Label, e.g. `"episode-1"`. String ≤255. |
| `value` | no | **Integer only**, e.g. price/count. |
| `nodeid` | no | Optional node id. |

Example:
```html
<button onclick="window._czc && window._czc.push(['_trackEvent','首页','疯狂抢购','飞天茅台',14999])">下单</button>
```

## `_trackPageview`

```js
_czc.push(['_trackPageview', content_url, referer_url]);
```
- `content_url` (required): a relative path starting with `/` (Chinese allowed), e.g. `/download/thunder5.0.exe`.
- `referer_url` (optional): a full referrer URL.

```js
_czc.push(["_trackPageview","/download/thunder5.0.exe","http://www.mysite.com/list/"]);
```

## `_setUUid`

```js
_czc.push(['_setUUid', 'your-user-id']);
```
Reports a custom user id (≤128 chars) so U-Web can link the visitor to your own user system.

## Open compute platform (event / virtual PV deployment)

Requires the statistics JS on the page plus a preconfig block. `_setAccount` may be omitted
for a single siteid but is required when multiple siteids are present:

```html
<script>
var _czc = _czc || [];
_czc.push(["_setAccount", "YOUR_SITE_ID"]);
</script>
```
The effective event name = `category` + `action` + `label`; rename by changing the param
values. Reports display the top 1000 events; keep event diversity ≤10000.

## Delay-click helper (report before navigating)

For links that navigate away, report the event first, then follow the href:

```javascript
function delayClick(e, o, dt, tjcb){
    var t, target = o.target, h = o.href;
    if(!target || target == '_self'){
        !!tjcb && tjcb();
        if(h){
            t = setTimeout(function(){ clearTimeout(t); location.href = h; return true; }, dt);
            if(e && e.preventDefault){ e.preventDefault(); } else { window.event.returnValue = false; }
            return false;
        }
    }
}
```
```html
<a onclick="delayClick(event,this,100,function(){_czc.push(['_trackEvent','下载','点击','安装包']);});" href="/app.apk">下载</a>
```

## Limits summary

- Event string params ≤255 chars; `value` integer only.
- Event diversity (category × action × label) ≤10000; reports show top 1000.
- `uuid` ≤128 chars.
- Heatmap available on HTTPS only.
- Snippet before `</body>` and before other analytics; `_setAccount` / `_setAutoPageview` before the snippet.
