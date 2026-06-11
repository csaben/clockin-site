# clockin-site

Public static site for the **clockin** app — just the two pages Apple requires:

- `index.html` → Support page → `https://csaben.github.io/clockin-site/`
- `privacy/index.html` → Privacy Policy → `https://csaben.github.io/clockin-site/privacy/`

This is intentionally a **separate, public** repo so the main `clock-in` app repo can stay
private (GitHub Pages on a private repo needs a paid plan; these pages are public anyway).

## Publish with GitHub Pages
1. Create a **public** repo named `clockin-site` on GitHub (under the `csaben` account).
2. Push this folder to it (commands below).
3. Repo **Settings → Pages** → **Source: Deploy from a branch** → Branch: `main`, Folder: `/ (root)` → Save.
4. Wait ~1 minute. The pages go live at:
   - Support: `https://csaben.github.io/clockin-site/`
   - Privacy: `https://csaben.github.io/clockin-site/privacy/`

## Push (from this folder)
```bash
git init -b main
git add -A
git commit -m "clockin support + privacy pages"
git remote add origin git@github.com:csaben/clockin-site.git
git push -u origin main
```
(Or `gh repo create csaben/clockin-site --public --source . --push` if you use the GitHub CLI.)

## Editing
Plain HTML — edit the files and push; Pages redeploys automatically. The content mirrors
`clock-in/docs/` in the app repo; keep them in sync if you change one.
