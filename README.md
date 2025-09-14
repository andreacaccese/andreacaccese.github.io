# Push.fm-style Link Page (GitHub Pages)

A minimal, fast "link in bio" / smart link page inspired by Push.fm, built with just HTML + CSS. No build tools, no dependencies. Perfect for GitHub Pages or Netlify.

## ✏️ Customize
- Replace **cover.jpg** with a background/cover image (optional). The page will blur it for a nice backdrop.
- Replace **artwork.jpg** with your artwork or avatar.
- Edit text and URLs in **index.html**:
  - `<h1>`, `.subtitle`, `.note`
  - Each `<a class="btn" href="...">` link
  - Social links near the bottom

## 🚀 Deploy on GitHub Pages
1. Create a new public repo (e.g. `andreacaccese-links`).
2. Upload `index.html`, `styles.css`, and your images (`cover.jpg`, `artwork.jpg`).
3. (Optional) Keep `.nojekyll` in the repo root to skip Jekyll processing.
4. In **Settings → Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`.
5. Wait for the Pages URL to appear (e.g. `https://<username>.github.io/andreacaccese-links/`).

### Custom Domain on GitHub Pages
1. In **Settings → Pages → Custom domain**, enter `www.andreacaccese.com` (or a subdomain like `links.andreacaccese.com`).
2. In **Namecheap DNS**:
   - Add **CNAME** for `www` → `<username>.github.io`
   - If using `links.andreacaccese.com`, set CNAME for `links` → `<username>.github.io`
3. Back on Pages, enable **Enforce HTTPS** once the certificate is ready.

💡 If you want the apex (naked) domain `andreacaccese.com` to point to Pages:
- Easiest: set a URL Redirect in Namecheap to `https://www.andreacaccese.com`.
- Advanced: use ALIAS/ANAME (if your DNS supports it) to point root to `<username>.github.io`.

## 📸 Images
- Place `cover.jpg` and `artwork.jpg` in the repo root.
- If you don't add them, the page still works. You can keep the default placeholders or edit the HTML to remove the tags.

## 🧪 Local Preview
Open `index.html` directly in your browser to preview changes before committing.

## 🧰 Netlify (Optional Alternative)
- Drag & drop the folder into Netlify, then add a custom domain (e.g. `links.andreacaccese.com`).
- Set DNS CNAME `links` → `YOUR-SITE.netlify.app`.
