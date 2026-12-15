# Pondo

A simple budget tracker for your wallets (GCash, Maya, MariBank, cash), expenses, budgets and savings goals. Works offline and can be installed on your phone like an app. No backend: all data stays on your device.

## Features
- Total money across wallets and banks, with a share-of-total bar
- Add income and expenses per wallet, tap a row to see details or delete
- Paste a GCash, Maya or bank message to add a transaction
- Monthly budget per category with over-budget warning
- Weekly spending bars and a 7/14/30-day trend chart
- Savings goals

## Run locally
Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000

The service worker only works over http://localhost or https.

## Publish on GitHub Pages
1. Create a new repository on GitHub (for example `pondo`).
2. Click **Add file > Upload files** and drop everything in this folder, then commit.
3. Go to **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/pondo/`.

## Install on your phone
Open the link in Chrome (Android) or Safari (iPhone), then choose **Add to Home screen**. You can also tap **Me > Add to Home screen** inside the app.

## Notes
- Data is saved in the browser (localStorage). Clearing site data or switching browser or device starts you from zero.
- After changing files, bump the version in `sw.js` (`pondo-v1` to `pondo-v2`) so installed copies update.
- Logos are simple colored badges, not official brand logos.
