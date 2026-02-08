# iglobalconsults-support

Static site for **GlobalHealth Connect** privacy, support, and terms pages. Use these URLs in App Store Connect and in the app.

## Contents

| Page | File | Use in App Store |
|------|------|------------------|
| **Privacy Policy** | [privacy.html](privacy.html) | **Required** – Privacy Policy URL (6.2) |
| **Support & Contact** | [support.html](support.html) | **Required** – Support URL (6.3) |
| **Terms of Use** | [terms.html](terms.html) | Optional – link from app or store listing |
| **Landing** | [index.html](index.html) | Optional – links to all of the above |

## Hosting (e.g. GitHub Pages)

1. **Create a new GitHub repository** (e.g. `iglobalconsults-support` or `globalhealth-connect-support`).
2. **Push this folder** to the repo:
   ```bash
   cd iglobalconsults-support
   git init
   git add .
   git commit -m "Initial: privacy, support, terms pages"
   git remote add origin https://github.com/YOUR_USERNAME/iglobalconsults-support.git
   git branch -M main
   git push -u origin main
   ```
3. **Enable GitHub Pages:** Repo → **Settings** → **Pages** → Source: **Deploy from branch** → Branch: **main** → **Save**.
4. **Your base URL** will be: `https://YOUR_USERNAME.github.io/iglobalconsults-support/` (or the repo name you chose).

## URLs for App Store Connect

After Pages is live, use:

| Field | URL |
|-------|-----|
| **Privacy Policy URL** | `https://YOUR_USERNAME.github.io/iglobalconsults-support/privacy.html` |
| **Support URL** | `https://YOUR_USERNAME.github.io/iglobalconsults-support/support.html` |

Replace `YOUR_USERNAME` and repo name with your actual GitHub username and repository name.

## Custom domain (optional)

You can point a domain (e.g. `support.iglobalconsults.com`) to this site later via GitHub Pages custom domain or a CNAME record.

## Editing

- **Support email:** Edit the email in `support.html` (currently `support@iglobalconsults.com`).
- **Privacy / Terms:** Edit `privacy.html` and `terms.html` as needed; update the “Last updated” date when you make changes.
