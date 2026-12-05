# Laci

A drawer for the posts worth keeping. Save posts from Threads, X and more into folders. Everything stays on your phone.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole Laci app |
| `manifest.webmanifest` | Lets Android install Laci with its icon, and adds Laci to the Share menu |
| `sw.js` | Lets Laci open without internet |
| `icons/` | The Laci app icons |

## Put Laci online with GitHub Pages (free)

1. Sign up or log in at github.com.
2. Tap **+** (top right) → **New repository**. Name it `laci`, choose **Public**, then **Create repository**.
3. Tap **uploading an existing file**. Drag in `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` **and the whole `icons` folder**. Tap **Commit changes**.
4. Go to **Settings → Pages**. Under **Branch**, choose **main** and **/ (root)**, then **Save**.
5. Wait 1–2 minutes. Your link appears at the top: `https://YOUR-NAME.github.io/laci/`

Only the app's code is public. Your posts never go to GitHub; they stay on your phone.

## Install it on your Android phone

1. Open your link in **Chrome**.
2. Tap **⋮ → Add to home screen → Install** (or **Install app**).
3. Open Laci from the home screen icon.

Now in Threads: tap **Share** on a post → **Laci**. If Laci doesn't show in the list yet, open Laci from the home screen once, then try again.

## Move your posts from the old version

1. In the old version (on claude.ai), open **Backup and restore** at the bottom and tap **Copy backup**. If copying is blocked, the backup text appears in the box: select all and copy it.
2. In the new Laci, on the welcome screen tap **Moving from the old version? Restore a backup**, or go to **Folders → ⚙ → Backup and restore → Restore from a backup file**.
3. Paste the text into **Paste backup text**, tap **Use pasted backup**, then **Restore**.

Text, notes, tags, stars and folders move over. Screenshots from the old version can't be moved, so add them again if you need them.

## Updating Laci later

1. Upload the new `index.html` to the same repository (it replaces the old one).
2. Open `sw.js` on GitHub, tap the pencil, change `laci-v1` to `laci-v2` (then `v3` next time), and commit.
3. Close and reopen Laci on your phone, twice if needed.

## Keep your posts safe

Laci keeps everything on this phone only. Use **Backup and restore → Back up now** about once a month and send the file to Google Drive or email. Laci reminds you.
