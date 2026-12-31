# ReqChart — Software Requirement Changes Tracker

Track software requirement changes in an editable table with pasted screenshots or text-only entries, priorities (`High`, `Medium`, `Low`), custom columns/rows, local persistence (`IndexedDB` + `localStorage`), and structured PDF export.

## Local Usage

- **No server needed:** Open `ReqChart.html` directly in your browser.
- **Dev server:**
  ```bash
  npm install
  npm run dev
  ```
- **Build production site:** `npm run build`
- **Rebuild standalone file:** `npm run build:standalone`

## Hosting on GitHub Pages

### Option 1: Automatic Deploy with GitHub Actions (Recommended)

1. Push this project to a GitHub repository on branch `main` (`node_modules/` and `dist/` are already ignored by `.gitignore`):
   ```bash
   git init
   git add .
   git commit -m "Initial commit: ReqChart"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
2. On GitHub, open your repository → **Settings** → **Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. Open the **Actions** tab and wait for **Deploy ReqChart to GitHub Pages** to turn green. Your live URL will appear right there (`https://<your-username>.github.io/<your-repo>/`).

### Option 2: No-Build Single-File Upload (Fastest)

If you want to upload directly in the browser without `git` or GitHub Actions:
1. Create a new empty GitHub repo.
2. Copy `ReqChart.html`, rename the copy to **`index.html`**, and upload that single file to the repo root.
3. Go to **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
