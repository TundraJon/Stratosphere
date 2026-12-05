# Cache busting for a plain static web app (the Stratosphere approach)

Written so it can be dropped into another project or session as it is. It is how Stratosphere (a plain HTML/CSS/JS app on GitHub Pages, no build tools) makes sure a browser refresh gets the new files after every build, and still works offline. Two layers, plus a small script and a checklist.

## The problem

Browsers keep their own copy of every file and may reuse it for a while (GitHub Pages sends `Cache-Control: max-age=600`, so ten minutes). After a build you want a refresh to load the NEW scripts and styles, not the old ones, and never a mix of old and new.

## Layer 1: a version number on every file reference (the "version buster")

Every local file reference in `index.html` ends with `?v=<build number>`:

```html
<link rel="stylesheet" href="css/styles.css?v=90">
<script src="js/state.js?v=90"></script>
<link rel="manifest" href="manifest.webmanifest?v=90">
<link rel="icon" href="favicon.ico?v=90">
```

- The browser treats `state.js?v=90` and `state.js?v=91` as different URLs, so a new build can never be served from the old cached copy. A static host like GitHub Pages ignores the query string and sends the same file.
- **Every build changes the number, on all references at once, to the new build's number.** Mixed numbers are a bug (an old script next to a new one). `bump-version.js` below does it, and `--check` verifies it.
- `index.html` itself cannot carry a number (it is the page that holds them), which is why layer 2 matters.
- Only references in `index.html` are numbered. Files that are loaded by other files (fonts or images inside the CSS, icons listed in the manifest) are not; see "Limits".

### `bump-version.js` (Node, no dependencies; keep it next to `index.html` or in `tools/`)

```js
#!/usr/bin/env node
// Version buster helper: keeps one ?v=<number> on every local file reference in index.html.
//   node bump-version.js            raise the number by 1 on every reference (the normal build step)
//   node bump-version.js 42         set every reference to 42
//   node bump-version.js --init     first-time setup: add ?v=1 to every local asset reference that has none
//   node bump-version.js --check    only check: every reference carries the same number (exit code 1 if not)
// Works on ./index.html, or on the file given after the options (for example: node bump-version.js --check path/to/index.html).
// "Local file reference" = src="..." or href="..." pointing at a .js .css .ico .png .jpg .jpeg .gif .svg .webp
// .webmanifest or .json file that is not a full URL (http:, https:, //, data:) and has no other query string.
// Links to other pages, full URLs and references that already carry some other ?query are left alone.
const fs = require('fs');
const args = process.argv.slice(2);
const flag = args.find(a => a.startsWith('--'));
const num = args.find(a => /^\d+$/.test(a));
const file = args.find(a => !a.startsWith('--') && !/^\d+$/.test(a)) || 'index.html';
const html = fs.readFileSync(file, 'utf8');

const ASSET = /(\b(?:src|href)=")((?!https?:|\/\/|data:|#|mailto:|javascript:)[^"?#]+\.(?:js|css|ico|png|jpe?g|gif|svg|webp|webmanifest|json))(\?v=(\d+))?"/g;
const refs = [...html.matchAll(ASSET)].map(m => ({ path: m[2], v: m[4] === undefined ? null : +m[4] }));
const numbers = [...new Set(refs.map(r => r.v))];

if (flag === '--check') {
  const ok = refs.length > 0 && numbers.length === 1 && numbers[0] !== null;
  console.log(`${ok ? 'OK' : 'PROBLEM'}: ${refs.length} references, numbers used: ${numbers.map(n => n === null ? '(none)' : n).join(', ')}`);
  if (!ok) refs.filter(r => r.v === null || r.v !== numbers[0]).slice(0, 10).forEach(r => console.log('  ' + r.path + ' -> ' + (r.v === null ? 'no number' : r.v)));
  process.exit(ok ? 0 : 1);
}

let next;
if (flag === '--init') next = 1;
else if (num) next = +num;
else {
  const have = numbers.filter(n => n !== null);
  if (!have.length) { console.error('No ?v= numbers found: run with --init first.'); process.exit(1); }
  next = Math.max(...have) + 1;
}
const out = html.replace(ASSET, (m, pre, p) => pre + p + '?v=' + next + '"');
fs.writeFileSync(file, out);
const after = [...out.matchAll(ASSET)].length;
console.log(`${file}: ${after} references now carry ?v=${next}`);
```

Usage: `node bump-version.js --init` once (adds `?v=1` everywhere), then `node bump-version.js` as the last step of every build, and `node bump-version.js --check` in the tests. (Tested on the real Stratosphere `index.html`: 26 references go from 90 to 91 and nothing else in the file changes.)

## Layer 2: a service worker that asks the network first (and gives offline use)

`sw.js` sits at the site root and answers every same-origin GET:

1. **Network first.** It fetches with `cache: 'no-cache'`, which makes the browser re-check with the server instead of reusing its own HTTP-cached copy. So one reload after an update is enough, even for `index.html`, which has no version number.
2. **Falls back to its saved copy** if the network does not start answering within 3 seconds, or fails. That gives offline use. (Stratosphere also remembers "the network is down" for an hour after one failure so an offline load is instant; that part is optional.)
3. **Saves every good response** in its own cache and **deletes the older saved copies of the same file** (same path, a different `?v=` number), so each build does not leave a full set of old files behind.
4. **A numbered file that is not saved yet falls back to an older saved copy of the same path,** so a page that was refreshed before its files were all saved still works offline.
5. **First visit:** the page finished loading before the worker was active, so none of its files went through it. The page sends the worker the list of files it loaded (from `performance.getEntriesByType('resource')`) and the worker saves them.
6. `skipWaiting()` on install and `clients.claim()` on activate make a new worker take over right away.

To reuse it: change `CACHE_NAME`, and decide whether you want the one-hour "network down" shortcut (delete `getSkipUntil`, `NETWORK_DOWN_*` and the lines that use them if not). Keep it in the site root so its scope covers the whole site, and do not put a `?v=` on `sw.js` itself (the browser re-checks the worker file on its own).

### `sw.js`

```js
// Stratosphere offline cache. Network-first: try the network, and if it
// doesn't start answering within 3 seconds (or fails outright), serve the
// saved copy instead. One failed or timed-out request switches the worker to
// cache-only for an hour, so a load with no signal never makes the user wait
// again. Only same-origin GET requests are handled; everything else is left
// alone.

const CACHE_NAME = 'stratosphere-cache-v1';
const NETWORK_TIMEOUT_MS = 3000;
const NETWORK_DOWN_MS = 60 * 60 * 1000;
// Where the "skip the network until" time is kept. It lives in the cache, not
// in a variable, because the browser stops idle service workers and wipes
// their memory.
const NETWORK_DOWN_URL = new URL('network-down-until', self.registration.scope).href;
const TIMEOUT = Symbol('timeout');
const FAILED = Symbol('failed');

self.addEventListener('install', () => {
    self.skipWaiting();
});

self.addEventListener('activate', (event) => {
    event.waitUntil(
        caches.keys()
            .then((keys) => Promise.all(keys.filter((k) => k !== CACHE_NAME).map((k) => caches.delete(k))))
            .then(() => self.clients.claim())
    );
});

async function getSkipUntil(cache) {
    const res = await cache.match(NETWORK_DOWN_URL);
    if (!res) return 0;
    const t = parseInt(await res.text(), 10);
    return isNaN(t) ? 0 : t;
}

// Cached copy of a request. A numbered file (?v=) that is not saved yet falls
// back to an older saved copy of the same path, so a page that was refreshed
// before its files were still works offline. A page navigation with no copy
// of that exact URL (e.g. one with a query string) falls back to the cached
// index.html.
async function matchCached(cache, req) {
    const isNav = req.mode === 'navigate';
    const exact = await cache.match(req, { ignoreVary: true });
    if (exact) return exact;
    const older = await cache.match(req, { ignoreVary: true, ignoreSearch: true });
    if (older || !isNav) return older;
    return (await cache.match(new URL('index.html', self.registration.scope).href, { ignoreVary: true }))
        || (await cache.match(self.registration.scope, { ignoreVary: true }));
}

// A file saved under a new ?v= number replaces the older saved copies of the
// same path (any other query, including none), so each build does not leave a
// full set of old files behind.
async function pruneOlderVersions(cache, urlString) {
    const url = new URL(urlString);
    if (!url.searchParams.has('v')) return;
    const keys = await cache.keys();
    await Promise.all(keys.filter((k) => {
        const u = new URL(k.url);
        return u.origin === url.origin && u.pathname === url.pathname && u.search !== url.search;
    }).map((k) => cache.delete(k)));
}

// `background` collects work that should outlive the response (the network
// request that is still running after a timeout, and its cache write).
async function handle(req, background) {
    const cache = await caches.open(CACHE_NAME);

    if (Date.now() < await getSkipUntil(cache)) {
        return (await matchCached(cache, req)) || fetch(req);
    }

    // cache: 'no-cache' makes the browser revalidate instead of reusing its
    // own HTTP cache, so one reload after an update is enough.
    const net = fetch(req, { cache: 'no-cache' });
    background.push(
        net.then((res) => (res.ok ? cache.put(req, res.clone()).then(() => pruneOlderVersions(cache, req.url)) : null)).catch(() => {})
    );

    let timer;
    const timeout = new Promise((resolve) => { timer = setTimeout(() => resolve(TIMEOUT), NETWORK_TIMEOUT_MS); });
    let result;
    try {
        result = await Promise.race([net, timeout]);
    } catch (e) {
        result = FAILED;
    }
    clearTimeout(timer);

    if (result !== TIMEOUT && result !== FAILED) return result;

    await cache.put(NETWORK_DOWN_URL, new Response(String(Date.now() + NETWORK_DOWN_MS)));
    const cached = await matchCached(cache, req);
    if (cached) return cached;
    // Nothing saved to fall back on: keep waiting on the network request.
    return result === TIMEOUT ? net : Response.error();
}

self.addEventListener('fetch', (event) => {
    const req = event.request;
    if (req.method !== 'GET') return;
    if (new URL(req.url).origin !== self.location.origin) return;

    const background = [];
    const response = handle(req, background);
    event.respondWith(response);
    event.waitUntil(response.then(() => Promise.all(background)).catch(() => {}));
});

// First visit: the page finished loading before this worker was active, so
// none of its files passed through the fetch handler. The page sends the list
// of files it loaded, and they are saved here.
self.addEventListener('message', (event) => {
    if (!event.data || event.data.type !== 'cache-urls') return;
    event.waitUntil((async () => {
        const cache = await caches.open(CACHE_NAME);
        await Promise.all(event.data.urls.map(async (u) => {
            try {
                const url = new URL(u, self.location.href);
                if (url.origin !== self.location.origin) return;
                const res = await fetch(url.href);
                if (res.ok) { await cache.put(url.href, res); await pruneOlderVersions(cache, url.href); }
            } catch (e) { /* skip this file */ }
        }));
    })());
});
```

### `js/register-sw.js` (load it as the last script in `index.html`)

```js
    // Offline cache -- registers sw.js (see sw.js for the caching strategy).
    // Wrapped so that an unsupported or failed registration changes nothing
    // about the app.
    if ('serviceWorker' in navigator) {
        window.addEventListener('load', () => {
            const wasControlled = !!navigator.serviceWorker.controller;
            navigator.serviceWorker.register('sw.js')
                .then(() => navigator.serviceWorker.ready)
                .then((reg) => {
                    // First visit: this page finished loading before the worker
                    // was active, so none of its files passed through it. Hand
                    // it the list of what loaded so it can save them now.
                    if (!wasControlled && reg.active) {
                        const urls = [location.origin + location.pathname].concat(
                            performance.getEntriesByType('resource')
                                .map((e) => e.name)
                                .filter((n) => n.indexOf(location.origin) === 0)
                        );
                        reg.active.postMessage({ type: 'cache-urls', urls: urls });
                    }
                })
                .catch(() => {});
        });
    }
```

## Rule to put in the project's instructions file (CLAUDE.md or similar)

> **Version buster:** every file reference in `index.html` (the stylesheet, all scripts, the manifest, the favicon and the Apple icon) ends with `?v=<build number>`. Every build must change that number, on all of them at once, to the new build's number, so a browser refresh gets the new files. Run `node bump-version.js` as the last step of every build and `node bump-version.js --check` before pushing. A new script or file reference gets the same number.

## How to test it (what Stratosphere's tests check)

Run in a real headless browser (Playwright/Chromium) against a local server that sends `Cache-Control: max-age=600` like GitHub Pages. Note: Playwright turns the browser's HTTP cache off whenever a page uses request interception, so run these without `page.route`.

1. The page loads with every numbered URL: no 404s, no JS errors.
2. With the service worker blocked and the HTTP cache on, change a script on the server: with the SAME number a refresh still shows the OLD script (the problem); with the number bumped in `index.html`, a refresh shows the NEW one.
3. With the worker active: files are saved under their `?v=` URLs; after a bump, each file has only its newest saved copy and the saved-entry count does not grow with each build.
4. Offline: after one visit, stop the server and reload: the app still loads from the saved files. Also when the page has been refreshed to a new number whose files were never saved (the fallback in point 4 above).
5. `node bump-version.js --check` passes: all references carry the same number.

(In the Stratosphere repo these are `tests/test_buster.js` and `tests/test_sw.js`, run with `node tests/run.js`.)

## Limits and gotchas

- **`index.html` is not numbered.** It depends on layer 2 (and on the browser re-checking it normally). If a user ever sees an old version, one normal reload fixes it.
- **Files loaded by other files are not numbered:** fonts or images referenced inside the CSS with `url(...)`, icons listed in the web app manifest. Either never change them in place (new file name when they change), or add `?v=` inside the CSS too and bump it with the same script (extend the regex).
- **A new file reference must get a number** (run `--init`, or add `?v=<current>` by hand), or the check fails.
- **Script order matters.** If the app's scripts are classic `<script>` tags that share globals, keep the order when adding files.
- **The service worker only works on https (or localhost)** and only for the scope it is served from. GitHub Pages project sites live under `/<repo>/`; register with a relative `sw.js` as above so the scope is right.
- **Safari/iOS** behavior was not tested.
- Third-party hosts (fonts, APIs) are ignored by the worker (same-origin only). Stratosphere self-hosts its fonts for that reason.

## One-paragraph version for a new session

"Add a version buster: put `?v=1` on every local file reference in `index.html` with `bump-version.js --init`; make `node bump-version.js` the last step of every build and `--check` part of the tests; add the network-first `sw.js` and `register-sw.js` from `docs/CACHE-BUSTING.md` at the site root, with `register-sw.js` as the last script; add the rule above to the project instructions; test with the checklist."
