# Workout_Schedular

Simple static workout pages (Core & Back). This repository contains two HTML workout pages and a small redirect helper for GitHub Pages.

## Files of interest
- `workoutPro.html` - The main workout page (your "Pro" version).
- `workout.html` - An alternate workout page.
- `index.html` - Redirects to `workoutPro.html` so GitHub Pages has a default landing page.

## Quick publish to GitHub Pages
1. Ensure the branch you want to publish (likely `master` or `main`) contains the files above.
2. Commit & push changes locally, e.g. (PowerShell):

```powershell
git add .
git commit -m "Add README and index redirect"
git push
```

3. On GitHub: Repository → Settings → Pages. Under "Source" select the correct branch and the `root` folder (unless you use `/docs`). Save. Wait ~30–60s and open the published URL shown there.

Direct URLs to test (replace `USERNAME` and `REPO`):
- https://USERNAME.github.io/REPO/
- https://USERNAME.github.io/REPO/workoutPro.html

## Local preview
- Open `workoutPro.html` directly in your browser, or serve the folder with a simple server for correct relative paths:

```powershell
# If you have Python installed
python -m http.server 8000
# then open http://localhost:8000/workoutPro.html
```

## Notes & tips
- Filenames are case-sensitive on GitHub Pages. Use exact case when linking.
- If you prefer no redirect, rename `workoutPro.html` → `index.html` and remove the redirect file.
- If Pages still shows 404 after pushing, check: Pages settings, the Actions tab for build errors (if using a build), and the Pages deployment logs.

## Contact
If you want, I can rename `workoutPro.html` to `index.html`, move files to `/docs`, or add a CI workflow to auto-deploy — tell me which and I'll make the change.
