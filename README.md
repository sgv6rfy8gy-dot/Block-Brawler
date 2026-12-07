# LA Block Brawler — hosting guide (flat version)

Every file sits in one folder, so you can upload them all at once.

## Put it on GitHub Pages (one time)
1. github.com → **+ → New repository**, name it e.g. `la-block-brawler`, Public, Create.
2. **Add file → Upload files**, then choose/select ALL files from this folder (select all in the picker) and upload.
   (52 files; GitHub allows up to 100 per upload.) Wait for every file to finish, then **Commit changes**.
3. **Settings → Pages**: Source = Deploy from a branch, Branch = main, folder = / (root), Save.
4. After about a minute: `https://YOURNAME.github.io/la-block-brawler/`

## Install on your phone
- iPhone (Safari): open the link → Share → **Add to Home Screen**.
- Android (Chrome): ⋮ → **Install app**.
Open it once online and leave it ~10 seconds; after that it works offline.

## Updating
Re-upload the changed files (same names overwrite), then in `sw.js` change the version number (e.g. `brawler-v3` to `brawler-v4`)
so phones fetch the new version. If it doesn't update, delete the home-screen icon and re-add it.
