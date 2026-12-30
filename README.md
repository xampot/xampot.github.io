# Online Portfolio — Edsel Rey C. Tampos

Static HTML/CSS/JS portfolio, ready for GitHub Pages.

## Files

- `index.html` — single-page site (hero, performance work, WordPress sites, landers, CV, contact)
- `styles.css` — dark theme, responsive, no frameworks
- `script.js` — mobile nav + footer year only (~1 KB)

## Deploy to GitHub Pages (free subdomain)

1. Create a new GitHub repository named **`<your-username>.github.io`**
   (e.g. if your GitHub username is `edselrey`, the repo must be `edselrey.github.io`)
   — this gives you the free subdomain `https://<your-username>.github.io/`
2. Upload these three files to the repo root (or push via git):
   ```powershell
   cd C:\Users\HOME\Documents\Opencode\wp-editor\portfolio
   git init
   git add .
   git commit -m "Initial portfolio"
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**
4. Site live in ~1 minute at `https://<your-username>.github.io/`

Alternative: any repo works if you put files in `/docs` and select `main / docs` as the Pages source.

## Contact form

The form posts to [FormSubmit.co](https://formsubmit.co) (free, no signup) and
delivers to `tampos.edselrey@gmail.com`.

- **First submission only:** FormSubmit sends a one-time activation email —
  click the confirm link in that email, then the form works permanently.
- To change the recipient: edit `action="https://formsubmit.co/<email>"` in `index.html`.

## Custom domain later (optional)

Buy a domain (~$10–15/yr), add a `CNAME` file containing your domain to the repo root,
and set it under **Settings → Pages → Custom domain**.
