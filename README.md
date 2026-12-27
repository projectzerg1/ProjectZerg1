# ProjectZERG
Minimal static game catalogue for GitHub Pages.

## Upload
Upload the CONTENTS of this folder to the ROOT of your GitHub repository. `index.html`, `admin.html`, and `games.json` must be at repository root.

## Admin
Open `/admin.html`, add a game as a single HTML file or a ZIP containing its full game folder. The ZIP should contain its launch `index.html` at its top level. Changes are saved in this browser only. Use Publish > Download Deploy Package, extract it, and upload/replace its contents in the repository root to publish for everyone.

GitHub Pages is static hosting; this admin page does not have server-side accounts or direct GitHub publishing. Never put a GitHub token in browser code.
