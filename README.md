# My cut list

A small daily tracker for the foods I've cut, my own rules and my weight. One sticker a day.

## Put it online (GitHub Pages)

1. Create a new repo, for example `cut-list`.
2. Upload these files to the root of the repo: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. Go to **Settings → Pages**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, then save.
4. After a minute it's live at `https://<your-username>.github.io/cut-list/`.

## Install it on your phone

Open the link in Chrome, tap **⋮ → Add to home screen → Install**. It opens full screen like an app and works offline.

## Your data

Everything is saved in your phone's browser, never in this repo. Use **Backup → Save backup** now and then. To move to a new phone, install it there and use **Restore backup**.

## Changing the files later

When you edit any file, change `VERSION` at the top of `sw.js` (for example to `cutlist-v2`) so phones pick up the new version.
