# Framework Recipes｜各框架接入片段

Copy-paste snippets for integrating U-Web across common stacks. All examples use
`YOUR_SITE_ID` as a placeholder — replace it with your real site id. For SPAs, the initial
load already fires one automatic page view, so every recipe **skips the first** route event
to avoid double-counting the landing page.

For a runnable version of each, see the `uweb-web-demo` repository.

## Static HTML / multi-page site

Add before `</body>` on every page (use a shared template/include):

```html
<script type="text/javascript" src="https://s4.cnzz.com/z_stat.php?id=YOUR_SITE_ID&web_id=YOUR_SITE_ID"></script>
```

Track an event inline:

```html
<button onclick="window._czc && window._czc.push(['_trackEvent','home','signup','hero-cta'])">Sign up</button>
```

## Shared helper (Vue / React)

Create `uweb.js`:

```js
export function initUweb(siteId) {
  if (typeof window === 'undefined') return;
  window._czc = window._czc || [];
  const s = document.createElement('script');
  s.type = 'text/javascript';
  s.async = true;
  s.src = `https://s4.cnzz.com/z_stat.php?id=${siteId}&web_id=${siteId}`;
  document.body.appendChild(s);
}
export function trackEvent(category, action, label, value) {
  window._czc && window._czc.push(['_trackEvent', category, action, label, value]);
}
export function trackPageview(path, referer) {
  window._czc && window._czc.push(['_trackPageview', path, referer]);
}
export function setUserId(uuid) {
  window._czc && window._czc.push(['_setUUid', uuid]);
}
```

## Vue (vue-router)

Call `initUweb` once at startup, then report on route change (skip first):

```js
import { initUweb, trackPageview } from './uweb';
initUweb('YOUR_SITE_ID');

let isFirst = true;
router.afterEach((to) => {
  if (isFirst) { isFirst = false; return; } // initial PV already auto-reported
  trackPageview(to.fullPath);
});
```

## React (react-router)

```js
import { useEffect, useRef } from 'react';
import { useLocation } from 'react-router-dom';
import { trackPageview } from './uweb';

export function useUwebPageview() {
  const location = useLocation();
  const isFirst = useRef(true);
  useEffect(() => {
    if (isFirst.current) { isFirst.current = false; return; }
    trackPageview(location.pathname + location.search);
  }, [location]);
}
```
Call `initUweb('YOUR_SITE_ID')` once (e.g. in your root entry) and `useUwebPageview()` inside
a component rendered under the router.

## Next.js (App Router)

`app/UwebScript.tsx` — load the SDK with `next/script`:

```tsx
'use client';
import Script from 'next/script';

export default function UwebScript() {
  return (
    <>
      <Script id="uweb-init" strategy="beforeInteractive">
        {`window._czc = window._czc || [];`}
      </Script>
      <Script
        src="https://s4.cnzz.com/z_stat.php?id=YOUR_SITE_ID&web_id=YOUR_SITE_ID"
        strategy="afterInteractive"
      />
    </>
  );
}
```

`app/UwebPageview.tsx` — report on navigation (skip first):

```tsx
'use client';
import { useEffect, useRef } from 'react';
import { usePathname, useSearchParams } from 'next/navigation';

export default function UwebPageview() {
  const pathname = usePathname();
  const searchParams = useSearchParams();
  const isFirst = useRef(true);
  useEffect(() => {
    if (isFirst.current) { isFirst.current = false; return; }
    const qs = searchParams.toString();
    window._czc && window._czc.push(['_trackPageview', pathname + (qs ? `?${qs}` : '')]);
  }, [pathname, searchParams]);
  return null;
}
```
Render both `<UwebScript />` and `<UwebPageview />` in `app/layout.tsx`.

## Nuxt (client plugin)

`plugins/uweb.client.ts`:

```ts
export default defineNuxtPlugin((nuxtApp) => {
  window._czc = window._czc || [];
  const s = document.createElement('script');
  s.async = true;
  s.src = 'https://s4.cnzz.com/z_stat.php?id=YOUR_SITE_ID&web_id=YOUR_SITE_ID';
  document.body.appendChild(s);

  const router = useRouter();
  let isFirst = true;
  router.afterEach((to) => {
    if (isFirst) { isFirst = false; return; }
    window._czc && window._czc.push(['_trackPageview', to.fullPath]);
  });
});
```

## SPA note

If you enable console auto page-view collection (【设置】→【插件市场】→【单页设置】), do NOT
also call `_trackPageview` manually — pick one approach or you will double-count page views.
