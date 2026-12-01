# PFRS Books — GitHub Pages Edition

This is an independent, plain HTML/CSS/JavaScript browser edition based on the supplied browser-captured Base44 page.

## Files
- `index.html` — page structure
- `style.css` — responsive styling
- `js.script` — requested plain JavaScript source copy
- `js.script.js` — same JavaScript, with a `.js` extension so browsers serve it with a JavaScript MIME type
- `assets/favicon.svg` — app icon

## Run in VS Code
1. Extract this ZIP.
2. Open the extracted `PFRSledger_GitHub_Ready` folder in VS Code.
3. Install the **Live Server** extension.
4. Right-click `index.html` and choose **Open with Live Server**.

## Publish with GitHub Pages
1. Create a GitHub repository (for example `pfrsledger`).
2. Upload all files and folders from this project to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## Important limitations
The uploaded ZIP was a browser-captured Base44 deployment, not the original editable source repository or a database export. It contains a compiled frontend bundle and references to Base44-hosted authentication, entities, uploads and APIs. Those backend services cannot be converted into GitHub Pages merely by removing the Base44 URL.

This edition removes Base44 SDK/host dependencies and provides a standalone local accounting workspace with businesses, chart of accounts, parties, balanced journal entries, journal book, ledger summaries, financial statement summaries, printing and JSON backup/restore. Data is saved in the current browser using `localStorage`; it is not shared between users/devices and can be lost if browser storage is cleared. Some operational modules are placeholders and the financial summaries are simplified; review them before statutory or tax use.

For a true multi-user production system, connect a separately hosted backend/database and implement authentication, access controls, server-side validation, backups and audit logging. GitHub Pages hosts static files only; it does not run a database or server-side code.
