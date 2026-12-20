NOTEPARV UPDATE SETUP

1. Keep your existing logo.jpg in the GitHub repository root. Do not delete it.
2. Replace the existing index.html with this package's index.html.
3. Replace manifest.json and sw.js with the included versions (or keep the same filenames in the repository root).
4. Commit the changes to the main branch.
5. Open your GitHub Pages URL in Chrome and refresh. If the installed app still shows the old design, close it fully and open the website once to let the new service worker update.
6. Existing notes remain in the same browser because this update keeps the storage key noteparv_v1. Still, export a JSON backup before updating as a precaution.

IMPORTANT: logo.jpg is intentionally not included because your existing repository already has that file. Keep it in the same folder as index.html.
