# Phishing Test Result Page

A one-page, interactive landing page for a **simulated phishing exercise**. When people open it, it tells them:

> You have failed the phishing test, please take the mandatory training

It also includes a "spot the red flags" game, flip-card tips, and a button that opens the external training at <https://phishingquiz.withgoogle.com/>.

This is a static site: there is no build step, no dependencies, and no data collection.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site (HTML, CSS and JavaScript in one file) |
| `favicon.svg` | The browser tab icon |
| `robots.txt` | Tells search engines not to index the page |
| `vercel.json` | Vercel settings: security headers and clean URLs (GitHub Pages ignores this file) |
| `.gitignore` | Keeps local system files out of Git |

## Preview locally

Double-click `index.html` to open it, or serve the folder:

```bash
cd phishing-test
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

---

## Step 1: Put the site on GitHub

You need a GitHub account and Git installed (check with `git --version`).

1. **Create an empty repository.** On GitHub, click **New repository**, name it (for example `phishing-test`), and leave every "Add README/.gitignore/license" box **unchecked**. Click **Create repository**.
2. **Push the files** from this folder. Replace `YOUR-USERNAME` with your GitHub username:

   ```bash
   cd ~/phishing-test
   git init
   git add .
   git commit -m "Phishing test result page"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/phishing-test.git
   git push -u origin main
   ```

   If Git asks for a password, use a [personal access token](https://github.com/settings/tokens) or sign in with the GitHub CLI (`gh auth login`).

> **Note:** On a free GitHub plan, GitHub Pages only works with **public** repositories. Vercel can deploy from a **private** one.

---

## Option A: Deploy with GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
4. Wait a minute or two, then refresh the page. The live URL appears at the top:
   `https://YOUR-USERNAME.github.io/phishing-test/`

**To update the site:** commit and push again. Pages redeploys on its own.

```bash
git add .
git commit -m "Update page"
git push
```

**Custom domain (optional):** under **Settings → Pages → Custom domain**, enter your domain, add the DNS record GitHub shows you at your DNS provider, and tick **Enforce HTTPS**.

---

## Option B: Deploy with Vercel

### B1. Import from GitHub (recommended)

1. Go to <https://vercel.com> and sign in with GitHub.
2. Click **Add New… → Project**.
3. Find the `phishing-test` repository and click **Import**. (If it isn't listed, click **Adjust GitHub App Permissions** and allow access to it.)
4. Keep these settings:
   - **Framework Preset:** `Other`
   - **Root Directory:** `./`
   - **Build Command:** leave empty
   - **Output Directory:** leave empty
5. Click **Deploy**. About 30 seconds later you get a URL like `https://phishing-test-xxxx.vercel.app`.

From then on, every push to `main` redeploys the production site, and every pull request gets its own preview URL.

### B2. Deploy from your computer with the Vercel CLI

You need Node.js installed (check with `node --version`).

```bash
npm install -g vercel
```

```bash
cd ~/phishing-test
vercel login
```

```bash
vercel          # creates a preview deployment; accept the defaults
```

```bash
vercel --prod   # publishes to your production URL
```

**Custom domain (optional):** in the Vercel dashboard, open the project and go to **Settings → Domains**. Add your domain and create the DNS record Vercel shows you.

---

## Before you send this to anyone

- **Change the training link** if needed: search `index.html` for `phishingquiz.withgoogle.com` and replace it with your own training URL.
- **Change the deadline:** search for `id="days"` and change the `7`.
- **Get approval first.** Phishing simulations should only run with approval from your security or IT team, and the email that links here should go through your organization's approved simulation process.
- **Test the live URL** on both desktop and mobile once it's deployed.

## Troubleshooting

| Problem | Fix |
|---|---|
| GitHub Pages shows a 404 | Wait 2–3 minutes. Make sure `index.html` is at the top level of the repository, not inside a folder. |
| Vercel shows "No Output Directory" | Set Framework Preset to `Other` and leave Build and Output empty. |
| The favicon doesn't appear | Hard-refresh the page (Cmd+Shift+R on Mac, Ctrl+F5 on Windows). Browsers cache favicons aggressively. |
| `git push` is rejected | The repository was created with a README. Run `git pull origin main --allow-unrelated-histories`, then push again. |
