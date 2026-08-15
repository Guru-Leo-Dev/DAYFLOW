# DayFlow — PWA package

## What's in here
```
index.html            the app itself
manifest.json          tells the OS the app's name, colours, and icons
sw.js                   service worker — caches the app shell for offline use
icons/                  app icons (16, 32, 180, 192, 512, and a maskable 512)
```

## Important: this needs to be hosted, not double-clicked
Opening `index.html` straight from your file system (`file://…`) will show
the planner fine, but **the install prompt and offline caching won't work**.
Browsers only allow those over HTTPS (or `localhost` while testing). This
isn't a DayFlow limitation — it's a security rule every browser enforces for
service workers.

Easiest free options, keeping all files in the same relative structure shown
above:
- **GitHub Pages** — push this folder to a repo, enable Pages, done.
- **Netlify Drop** — drag the folder onto app.netlify.com/drop.
- **Vercel / Cloudflare Pages** — same idea, drag-and-drop or connect a repo.

Once it's live on a real URL:
- **Android/Chrome**: visit the site → menu → "Install app" (or a banner
  offers it automatically).
- **iPhone/Safari**: visit the site → Share → "Add to Home Screen" (iOS
  doesn't show an automatic install banner, this is the only way).
- **Desktop Chrome/Edge**: an install icon appears in the address bar.

## Testing locally before you deploy
From inside this folder:
```
python3 -m http.server 8000
```
then visit `http://localhost:8000/index.html` — localhost is treated as a
secure origin, so the service worker and install prompt both work there too.

## A reminder about your data
The service worker only caches the app's code (HTML/CSS/JS/icons) so it can
*load* offline. Your tasks still live only in the page's memory, exactly as
before — closing the app or clearing site data clears them. Keep using the
Backup tab to export a `.json` backup regularly; that hasn't changed.

## Swapping the icon
Regenerate the six PNGs in `icons/` at the same filenames and pixel sizes
(16, 32, 180, 192, 512, and a 512 maskable version with the artwork kept
inside the middle ~80% of the canvas), or edit `manifest.json` if you add
different sizes.
