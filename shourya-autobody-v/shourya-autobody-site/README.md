# Shourya Engineering Autobody — Website

Static website (HTML + CSS + JS). No build step, no server code, no database.

## Run locally
Best: run `python -m http.server` in this folder and open http://localhost:8000.
Double-clicking `index.html` also works in most browsers.

## Make changes
- **Phone numbers, email, address, WhatsApp, vehicle gallery** -> edit `js/config.js` only.
- **Texts / headings** -> edit `index.html`.
- **Colours** -> top of `css/style.css` (`--gold`, `--ember`, `--bg`).

## Replace photos
Put new JPG/PNG/WebP photos in `assets/images/vehicles/` (about 1400 px wide).
Keep the same file name to replace one, or add a new entry in `vehicles` in `js/config.js`.
Image paths must stay inside `assets/images/` (the site blocks anything else on purpose).

## Security (already built in)
- **Content-Security-Policy**: only this site's own scripts and styles run. Fonts are stored inside the site (assets/fonts), and Google Maps is the only outside source allowed, so injected scripts are blocked.
- **No backend, no database, no login**: nothing for a hacker to break into. The quote form only opens WhatsApp or email.
- **Input cleaning**: name, vehicle and message are stripped of `<` `>` and control characters and length-limited; the phone field accepts digits only; all text shown on the page is escaped.
- **Anti-clickjacking**: the site cannot be embedded inside another website.
- **Safe links**: WhatsApp and Maps open with `noopener noreferrer`.
- **Server headers** (HTTPS-only, no content sniffing, no framing, etc.) are included for every host:
  - Netlify / Cloudflare Pages: `_headers` (automatic)
  - Vercel: `vercel.json` (automatic)
  - Apache / cPanel hosting: `.htaccess` (upload with the files)
  - nginx VPS: `security-configs/nginx.conf.example`
- After going live, test at https://securityheaders.com and https://observatory.mozilla.org (aim for A or A+).

### Your own checklist (most real hacks happen here, not in the code)
1. Use hosting with free **HTTPS** (Cloudflare Pages, Netlify, Vercel).
2. Turn on **2-step verification** for hosting, domain registrar, GitHub and Gmail; use unique strong passwords.
3. Put the domain behind **Cloudflare** (free): DDoS protection, bot filter, auto-HTTPS.
4. Never put passwords or API keys inside these files (this site needs none).
5. Keep a backup zip of this folder somewhere safe.

## Launch (free options)
- **Netlify Drop**: app.netlify.com/drop, drag this whole folder in.
- **Cloudflare Pages / Vercel / GitHub Pages**: upload the folder and publish.
- Own domain: buy one (e.g. shouryaautobody.in) and connect it in the host's settings.

## GitHub Pages par upload (images ke liye zaroori)
1. Is folder ki **andar ki files** upload karo (index.html, css, js, assets ...), folder ko khud nahi. `index.html` repo ke **root** par dikhna chahiye.
2. `.nojekyll` file zaroor upload ho (hidden file hai) - isse GitHub Jekyll ke bina site serve karta hai.
3. Folder `assets/images/vehicles/` mein 6 images dikhni chahiye. File names **lowercase** hi rakho (GitHub case-sensitive hai).
4. Repo > Settings > Pages > Source: *Deploy from a branch* > Branch: `main` / `(root)` > Save.
5. 1-2 minute baad open karo, aur **Ctrl+Shift+R** se hard refresh karo.
6. Note: GitHub Pages `_headers`, `vercel.json`, `.htaccess` ko ignore karta hai. Wahan security `index.html` ke andar wale CSP meta tag se aati hai. Poori header security ke liye site ko Cloudflare (free) ke peeche rakho.
