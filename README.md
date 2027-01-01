# My E-Wardrobe — iPhone PWA (GitHub Pages Ready)

## Files in this folder
- `index.html` — Your 49-item wardrobe app with iPhone camera scanner & local IndexedDB storage
- `manifest.json` — Tells iOS to launch full-screen as a standalone app (no Safari URL bar)
- `sw.js` — Offline caching service worker so the app loads even without internet
- `icon-192.png` & `icon-512.png` — Custom burgundy EW Home Screen app icon

## Upload to GitHub Pages (3 minutes, no coding needed)
1. Sign in to [GitHub](https://github.com) and create a **new repository** (e.g. `my-wardrobe` — use a public repo for free GitHub Pages).
2. Click **Add file → Upload files**, unzip this archive, and drag **all 5 files** (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) into the repo root.
3. Click **Commit changes**.
4. Go to **Settings → Pages → Branch**, select `main` and `/ (root)`, then click **Save**.
5. Wait ~1 minute and open your live link (`https://<your-username>.github.io/<repo-name>/`) in **Safari** on your iPhone.
6. Tap Safari's **Share** button → **Add to Home Screen** → **Add**.

It will now launch full-screen from your custom `EW` icon with offline support!
