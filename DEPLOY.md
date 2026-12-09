# Deployment Guide

Odta is a static PWA — no build step, no server-side code, no API. You just need to host the files.

## Web app manifest `id`

[`manifest.json`](manifest.json) uses `"id": "odtaulai-tasks"` as its stable install identity on each origin. The relative `start_url` and `scope` let you serve the same files at a site root or a project subpath.

Changing `id` later can make existing installs look like a separate app until old entries are removed.

## Option 1: Netlify (easiest, free, 30 seconds)

1. Go to https://app.netlify.com/drop
2. Drag the repository root (all project files) onto the page
3. Netlify gives you a URL like `https://random-name.netlify.app`
4. Visit the URL on your phone → install as PWA

**Custom domain:** Site settings → Domain management → Add custom domain.

---

## Option 2: GitHub Pages (free, permanent URL)

The live deployment uses the `main` branch and the [odta.app](https://odta.app) custom domain. To host your own copy:

1. Create a new GitHub repo (e.g., `Odta`)
2. Upload all project files to the repo root
3. Repo Settings → Pages → Source: `main` branch, `/` (root)
4. Remove the original `CNAME` from your copy, then visit `https://<username>.github.io/Odta/` once the Pages deployment completes.

---

## Option 3: Vercel (free, fast)

```bash
cd /path/to/Odta
npx vercel
```

Follow the prompts — it'll give you a URL.

---

## Option 4: Cloudflare Pages (free, great for custom domains)

1. Push files to GitHub
2. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git
3. Select the repo; build command: `(none)`; output directory: `/`
4. Deploy

---

## Option 5: Your own server (Nginx example)

Copy the project folder to your server. Nginx config:

```nginx
server {
    listen 443 ssl http2;
    server_name odtaulai.example.com;

    root /var/www/odtaulai;
    index index.html;

    # Cache static assets for 1 year
    location ~* \.(png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Service worker: never cache
    location = /sw.js {
        expires -1;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # Manifest: short cache
    location = /manifest.json {
        expires 1h;
        add_header Cache-Control "public";
    }

    # SPA fallback (not strictly needed here since we only have index.html)
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

---

## Option 6: Python one-liner (LAN / local test)

```bash
cd /path/to/Odta
python3 -m http.server 8080
# Open http://YOUR-LAN-IP:8080 from your phone (same Wi-Fi)
```

**Note:** Without HTTPS, service workers only work on `localhost`. For LAN testing on mobile, use one of the cloud options above.

---

## Option 7: Caddy (auto-HTTPS, one command)

```bash
caddy file-server --domain odtaulai.example.com --root .
```

---

## Verifying the PWA installed correctly

After deploying, visit the site and open DevTools (desktop) or Safari Web Inspector (iOS):

- **Chrome DevTools:** Application tab → Manifest → should show "Odta" with icons
- **Application tab → Service Workers:** should show `sw.js` registered and running
- **Lighthouse:** Run PWA audit — should score 100%

### Expected behavior

1. Visit site → browser shows install icon in address bar (desktop) or "Add to Home Screen" is suggested (mobile)
2. Install → app opens in its own window with the Odta icon
3. Turn off Wi-Fi → app still loads (service worker serves from cache)
4. Tasks, timers, settings all persist across sessions and reloads

---

## Troubleshooting

**"Install button doesn't appear"**
- Chrome requires: HTTPS + valid manifest + registered service worker + served from non-file URL. Check all three in DevTools.
- iOS Safari never shows an install button — users must tap Share → Add to Home Screen.

**"Service worker not registering"**
- Check the file is at exactly `./sw.js` relative to index.html
- Check DevTools Console for errors
- On file://, service workers don't work at all — must be served via http(s) or localhost

**"Offline doesn't work"**
- First visit caches everything; reload once while online before testing offline
- Check Application → Cache Storage in DevTools — should see an `odtaulai-v*` cache (version matches [sw.js](sw.js)) with precached assets

**"Audio doesn't fire in background"**
- User must interact with the page first (browser autoplay policy)
- Install as PWA for best background behavior
- Fully closing the browser stops all JavaScript — no workaround for this

---

## Custom icon

Want a different icon? Replace these files under `icons/` with your own PNGs (keep the same names and sizes):
- `icons/icon-192.png` (192×192)
- `icons/icon-512.png` (512×512)
- `icons/icon-maskable-512.png` (512×512, safe zone in center 80%)
- `icons/apple-touch-icon.png` (180×180)
- `icons/favicon-32.png` (32×32)

Root `favicon.ico` is separate; update if you replace the browser tab icon.

Then update `manifest.json` colors to match your brand:
- `background_color` — splash screen background
- `theme_color` — address bar / status bar tint

---

## Content-Security-Policy (CSP)

Odta ships a strict meta CSP in `index.html`, with no `'unsafe-inline'` in `script-src` or `style-src`. Every event handler is delegated via `data-action` / `data-on*` attributes dispatched by `js/event-delegation.js` (there are no inline `onclick` handlers), and `scripts/check-inline-handlers.mjs` fails CI if one is ever reintroduced. The dispatcher only calls handler names on its allowlist (`HANDLERS`, pinned to the sources by `tests/event-delegation-allowlist.test.mjs`). The shipped policy is:

```
default-src 'self';
base-uri    'self';
object-src  'none';
script-src  'self' 'wasm-unsafe-eval';
worker-src  'self' blob:;
style-src   'self';
img-src     'self' data: blob:;
media-src   'self' blob:;
font-src    'self' data:;
form-action 'none';
connect-src 'self' http: https: wss://*.peerjs.com wss://0.peerjs.com wss://1.peerjs.com wss://peerjs.com;
```

On most static hosts (Netlify, GitHub Pages, Vercel, Cloudflare Pages) this meta tag is what gets served and everything works. If you also send a CSP header, the browser enforces **both** policies (a resource must pass each), so a header can only tighten the meta tag, never loosen it. Mirror these directives and add what a meta tag can't carry: `frame-ancestors 'none'` (ignored in `<meta>`), and optionally the same policy for the workers (`sw.js`, `js/gen-worker.js`), which take their CSP from response headers only. Without such a header the app still refuses to be framed: `js/pwa.js` (the first window-only script) aborts the parse inside any frame and replaces the document with a link that opens Odta top-level, and `js/app.js` refuses to boot in a frame as a second guard; `tests/frame-guard.test.mjs` pins both.

Why each entry:
- `script-src 'self' 'wasm-unsafe-eval'`: every library is vendored under `js/vendor/`; Transformers.js compiles WASM for on-device embeddings. Do **not** add `cdn.jsdelivr.net` or `unpkg.com` here: they serve any npm package, which turns any HTML injection into script execution.
- `worker-src blob:`: `js/audio.js` runs its background tick worker from a blob URL.
- `media-src blob:`: the background-audio keepalive and voice-note playback both play blob URLs. Without it media falls back to `default-src 'self'` and every one is refused.
- `form-action 'none'`: the app has no form that submits anywhere.
- `connect-src http: https:`: calendar feeds in `js/calfeeds.js` accept user-configured feed and CORS proxy URLs, so the host list can't be known ahead of time (`http:` only matters when the app itself is served over http, e.g. local dev; `calfeeds.js` refuses http feeds from an https page). The `wss://*.peerjs.com` entries cover P2P sync (PeerJS) signalling.

To tighten `connect-src` (at the cost of features): drop the broad `http: https:` and list only `https://huggingface.co https://*.hf.co` (the embedding-model fallback and its CDN redirects). Note that this blocks user-configured calendar feeds and proxies. Keep the `wss://*.peerjs.com` entries only if you use P2P sync.
