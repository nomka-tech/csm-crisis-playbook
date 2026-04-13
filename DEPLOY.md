# Put the playbook online

The playbook is static (HTML + CSS + one image). Use any of the options below.

---

## Option 1: Netlify Drop (fastest, no account required for first deploy)

1. Go to **[https://app.netlify.com/drop](https://app.netlify.com/drop)** (sign up free if prompted).
2. **Drag and drop** the entire `CSM crisis-playbook` folder onto the page.
3. Netlify will give you a live URL (e.g. `https://random-name-123.netlify.app`). You can rename it in Site settings → Domain management.

**To update later:** Drag and drop the folder again; Netlify will replace the site.

---

## Option 2: GitHub Pages (free, good for updates via Git)

1. **Create a new repository** on GitHub (e.g. `csm-crisis-playbook`). Do not add a README or .gitignore.
2. **In Terminal**, from the playbook folder, run:

   ```bash
   cd "/Users/noams/Desktop/CSM crisis-playbook"
   git init
   git add .
   git commit -m "Initial playbook"
   git branch -M main
   git remote add origin https://github.com/nomka-tech/csm-crisis-playbook.git
   git push -u origin main
   ```
   (This repo uses GitHub user **nomka-tech**; change the URL if your fork uses a different account.)

3. **Turn on GitHub Pages** (this tells GitHub to publish your folder as a website):
   - Open your repository on GitHub.
   - Click **Settings** (top menu of the repo, next to Insights).
   - In the left sidebar, under **“Code and automation”**, click **Pages**.
   - Under **“Build and deployment”**:
     - **Source:** choose **“Deploy from a branch”** (not “GitHub Actions”).
     - **Branch:** choose **“main”** from the dropdown.
     - **Folder:** choose **“/ (root)”** — that means “use the root of the repo as the site.”
   - Click **Save**.
4. After a minute or two, GitHub will build the site. Refresh the Pages settings page; you’ll see a message like “Your site is live at …”. The URL will be:  
   **`https://nomka-tech.github.io/csm-crisis-playbook/`**

**To update later:** Edit files, then `git add .`, `git commit -m "Update"`, `git push`. The site updates automatically.

---

## Option 3: Surge (one command, if you have Node.js)

From the playbook folder:

```bash
npx surge . --domain your-chosen-name.surge.sh
```

Follow the prompts (sign up free if needed). You get a URL like `https://your-chosen-name.surge.sh`.

---

## After it’s live

- Share the URL with your team.
- Optional: Add a custom domain in Netlify or GitHub Pages (both support HTTPS for custom domains).
