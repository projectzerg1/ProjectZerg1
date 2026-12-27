# ProjectZERG

A static indie-game showcase with a browser-based local admin builder.

## Preview locally
Open `index.html` in a local web server (recommended) or use GitHub Pages.

## Add games
1. Open `admin.html`.
2. Choose **Add Game**.
3. Upload one `.html` file or a `.zip` containing your game's files. For multi-file games, include the game's entry `index.html` and keep its relative assets/folders together. The admin records the entry file path inside the ZIP.
4. Add title, slug, description, category, version and optional cover.
5. Open **Publish** and download the deploy package.
6. Extract the package and upload/replace its contents in the root of your GitHub Pages repository.

## Important limitations
- This first version stores the admin working library in the current browser's localStorage. Use **Export Library Backup** regularly. Clearing browser data or using another device will not carry over the working library.
- GitHub Pages is static hosting. The admin page does not securely authenticate an owner and does not directly push to GitHub. The exported ZIP is the deployment handoff.
- For private admin access and one-click publishing, connect a secure backend/GitHub App or serverless function. Never place a personal GitHub token in public client-side code.
- Uploaded game HTML runs inside an iframe. Only upload games you trust. Review third-party code and assets before publishing.
- The browser-based ZIP tool loads JSZip from a CDN, so ZIP import/export needs an internet connection.
