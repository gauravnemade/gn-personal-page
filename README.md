# gauravnemade.com

Personal website for Gaurav Nemade. It's a plain static site (HTML + CSS, no build step) hosted free on GitHub Pages.

## Structure

```
index.html            Home
media/index.html      Media & Publications
bookshelf/index.html  Bookshelf & Interests
musings/index.html    Musings (+ lessons-from-yc/)
assets/style.css      Shared styles (light + dark mode)
assets/gaurav.png     Profile photo
CNAME                 Custom domain for GitHub Pages
```

## Editing

Edit the HTML directly and push to `main`. GitHub Pages redeploys in about a minute.

## Hosting setup (one time)

1. Go to **Settings → Pages** in this repo. Under **Source**, choose *Deploy from a branch*, then pick `main` and `/ (root)`.
2. At your domain registrar, add these DNS records for `gauravnemade.com`:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record for `www` → `gauravnemade.github.io`
3. Back in **Settings → Pages**, set the custom domain to `gauravnemade.com`. Once the DNS check passes, tick **Enforce HTTPS**.
