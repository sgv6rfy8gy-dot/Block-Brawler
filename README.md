# LA Block Brawler — hosting guide

## Put it on GitHub Pages (one time)
1. On github.com tap **+ → New repository**. Name it e.g. `la-block-brawler`. Keep it Public. Create it.
2. Tap **Add file → Upload files**. Unzip this folder first, then drag in **everything inside it**
   (index.html, sw.js, manifest.webmanifest, the `icons` and `img` folders, `.nojekyll`).
   Uploading folders works from a computer; on a phone use the GitHub app or a desktop-mode browser.
3. Commit. Then go to **Settings → Pages**, set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, Save.
4. After a minute your game is at `https://YOURNAME.github.io/la-block-brawler/`

## Install on your phone
- **iPhone/iPad (Safari):** open the link → Share → **Add to Home Screen**. 
- **Android (Chrome):** open the link → ⋮ → **Install app**.
Open it once while online and let it sit ~10 seconds. After that it works with no internet.

## Updating the game
Replace the changed files in the repo, then open `sw.js` and change `brawler-v1` to `brawler-v2` (any new name).
That makes phones re-download. Open the app once online to pick up the update.

## Tips
- Play fullscreen from the home-screen icon. Open fold + portrait = metal handheld layout.
- If a new version doesn't show up, delete the home-screen icon and add it again.
