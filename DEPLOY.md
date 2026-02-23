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
   git remote add origin https://github.com/YOUR_USERNAME/csm-crisis-playbook.git
   git push -u origin main
   ```
   Replace `YOUR_USERNAME` with your GitHub username.

3. On GitHub: **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** → Folder: **/ (root)** → Save.
4. After a minute or two, the site will be at:  
   **`https://YOUR_USERNAME.github.io/csm-crisis-playbook/`**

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
