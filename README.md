# Kato Steak House — Static Website (GitHub Pages)

Contains a production-ready static site for **Kato Steak House** (luxury steakhouse in Accra).

## Included
- `index.html`, `about.html`, `menu.html`, `contact.html`
- `assets/` (logo, favicon)
- `CNAME` configured to `katosteak.com`
- Simple contact form that opens user's mail client pre-filled to `order@katosteak.com`

## Option A — Upload via GitHub (web)
1. Sign in to GitHub as **MaliciousTone89**.
2. Create a new repository named `katosteak` (Public).
3. On the repo page, click **Add file → Upload files**.
4. Drag the contents of the unzipped folder into the uploader (do not upload the parent folder).
5. Commit the changes to the `main` branch.
6. Go to **Settings → Pages**:
   - Under "Build and deployment", choose **Source: Branch: main / Root** and save.
   - Under "Custom domain", enter `katosteak.com`. Save.
7. GitHub Pages will provide status. Wait until the site shows as published.

## Option B — Using Git (recommended if comfortable)
In your terminal:
```bash
unzip katosteak_site.zip
cd katosteak_site
git init
git checkout -b main
git add .
git commit -m "Initial site for Kato Steak House"
# Replace the remote URL with your repo after you create it on GitHub
git remote add origin https://github.com/MaliciousTone89/katosteak.git
git push -u origin main
```
Then follow Step 6 above to enable Pages and set the custom domain.

## DNS setup (required for `katosteak.com` root domain)
Add these records at your domain registrar or DNS provider:

**A (apex) records** — point root (`@`) to GitHub Pages IPs:
- 185.199.108.153
- 185.199.109.153
- 185.199.110.153
- 185.199.111.153

**CNAME** — for `www`:
- Host: `www`
- Type: `CNAME`
- Value: `MaliciousTone89.github.io`

> Note: Some DNS providers accept `username.github.io` or `username.github.io/katosteak`. Use `MaliciousTone89.github.io`.

Also ensure a `CNAME` file exists in the repository root. This repo includes one set to `katosteak.com`.

Propagation can take from a few minutes to 24 hours. After DNS resolves, go to the repository Settings → Pages and check "Enforce HTTPS".

## Email (Zoho Mail) — high-level steps
1. Sign up at Zoho Mail (Free plan for custom domain).
2. Add domain: `katosteak.com`.
3. Verify domain ownership — Zoho will give a TXT record value (example: `zb1234567890`). Add the TXT record at your DNS provider (Host `@` or blank). Wait until verified.
4. Add MX records:
   - `mx.zoho.com` Priority 10
   - `mx2.zoho.com` Priority 20
   - `mx3.zoho.com` Priority 50
5. Add SPF (TXT) record (single record recommended):
   - Host: `@`
   - Value: `v=spf1 include:zoho.com ~all`
6. (Optional but recommended) Configure DKIM inside Zoho and add the DKIM TXT record they provide.
7. Create mailbox `order@katosteak.com` in Zoho Mail Admin panel.

After MX records propagate you can send/receive to `order@katosteak.com`.

## Contact form behavior
- The included contact form uses `mailto:` to open the user's email client, pre-filled to `order@katosteak.com`.
- For a server-handled form (so the site can receive orders without relying on user's mail client) use a form service (Formspree, Netlify Forms, or a small server-side lambda). If you want this configured, provide access to the chosen provider.

## SSL / HTTPS
- GitHub Pages issues a Let's Encrypt certificate automatically once DNS is configured.
- In repository Settings → Pages, enable "Enforce HTTPS" after certificate issuance completes.

## Notes
- If you prefer the site at the root of your GitHub Pages (username.github.io), create a repository named `MaliciousTone89.github.io` and deploy the same files; then the site will publish at `https://MaliciousTone89.github.io`.
- This package is intentionally minimal and fast. Images use external CDN URLs (Unsplash). Replace with locally stored optimized images under `assets/` if desired.

