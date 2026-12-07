# PoseCam

Camera pose-guide web app: pick a reference pose or let Auto-pose generate one for whatever the camera sees. Static site, no build step.

## Run locally (VS Code)
1. Open this folder in VS Code (`code .`).
2. Install the recommended **Live Server** extension.
3. Right-click `index.html` -> **Open with Live Server**. (`localhost` allows camera access.)

## Publish to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-user>/posecam.git
git push -u origin main
```

## Deploy to Vercel
**Option A, dashboard:** vercel.com -> Add New Project -> import the GitHub repo -> Framework Preset: *Other* -> Deploy. Every push to `main` redeploys.

**Option B, CLI:**
```bash
npm i -g vercel
vercel        # preview
vercel --prod # production
```

Vercel serves over HTTPS, which the browser requires for camera access. `vercel.json` allows the camera for this site.
