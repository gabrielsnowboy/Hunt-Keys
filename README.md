<p align="center"><img src="icons/logo.png" alt="Hunt Keys logo" width="140"></p>

# Hunt Keys

A typing trainer for Microsoft Defender advanced hunting. You type 100 real KQL queries that follow one phishing investigation, from finding a device to confirming compromise. After each query you see what it does, how to read the results, and a deeper query to add on.

Works in any modern browser, installs on phones and computers, and works offline after the first visit. Progress and case details are saved only in the browser you use.

## Put it on GitHub Pages

1. Create a new public repository on GitHub, for example `hunt-keys`.
2. Upload everything in this folder to the root of the repository: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` and the `icons` folder.
   - On github.com: **Add file > Upload files**, drag the files and the `icons` folder in, then **Commit changes**.
   - `.nojekyll` is hidden on some computers. If you can't see it, it's fine to skip it.
3. Go to **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/hunt-keys/`.

## Install it on a phone

- **Android (Chrome or Edge):** open the site and tap **Install app** at the top, or use the browser menu and choose **Install app** / **Add to Home screen**.
- **iPhone or iPad (Safari):** tap **Share**, then **Add to Home Screen**. The app's **Install app** button shows these steps too.
- **Windows or Mac (Chrome or Edge):** click **Install app**, or the install icon in the address bar.

Installing needs HTTPS, which GitHub Pages provides. Opening `index.html` straight from your computer still works for practice, but it can't be installed that way.

## Updating the app

When you change `index.html`, open `sw.js` and bump `VERSION` (for example `hunt-keys-v2` to `hunt-keys-v3`). Installed copies then download the new version the next time they open while online.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: lessons, typing engine and styles |
| `manifest.webmanifest` | App name, colors and icons used when installing |
| `sw.js` | Service worker that saves the app for offline use |
| `icons/` | Home screen and app icons, plus the original logo (`logo.png`) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## About the queries

Table and column names follow Microsoft's advanced hunting schema reference. Some tables need specific licenses: email and click tables need Microsoft Defender for Office 365, and Entra sign-in risk data needs Entra ID P2. Example values in the queries (device, user, domain, IP) can be replaced with your own in **Case details**.
