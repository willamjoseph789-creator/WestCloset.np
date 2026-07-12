# West Closet

A one-page website for **West Closet**, a clothing store in Kalikanagar, Butwal.
Static HTML/CSS — no build step, no dependencies.

## Structure

```
.
├── index.html      # the whole site
├── favicon.svg      # brand mark used as the browser tab icon
└── README.md
```

## Editing

Everything lives in `index.html`. A few spots you'll likely want to update:

- **Phone / contact info** — not listed on the Maps profile yet, so it isn't on the site. Search for `tag-rows` and `foot-links` to add a row once you have one.
- **Hours** — only "Open · Closes 9 PM" is shown, since that's all that was available. Search for `id="hours"` to add full weekly hours.
- **Photos** — the site currently uses line-art (hanger, garment rack, map) instead of photos. Drop image files into this folder and swap the `<svg>` blocks for `<img>` tags where you'd like real photos (hero, storefront, products).
- **Reviews** — the "Read reviews on Google Maps" button links to the store's Maps listing rather than showing invented quotes.

## Publishing to GitHub Pages

1. Create a new repository on GitHub (e.g. `west-closet`) and push these files to it:
   ```bash
   git init
   git add .
   git commit -m "Initial website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
5. GitHub will publish the site at:
   ```
   https://<your-username>.github.io/<repo-name>/
   ```
   (this can take a minute or two the first time).

### Custom domain — westcloset.np

A `CNAME` file containing `westcloset.np` is already included in this folder, so GitHub will pick it up automatically once you push.

You still need to point the domain's DNS at GitHub. Since `westcloset.np` is a root (apex) domain, not a subdomain like `www.westcloset.np`, you need **A records**, not a CNAME record in your DNS settings:

1. Log in to wherever you manage DNS for `westcloset.np`. `.np` domains are registered through [Mercantile Communications (register.com.np)](https://register.com.np), so that's likely where you'll manage this — either directly or through whoever set up the domain for you.
2. Add four **A records** for the root domain (`@` or blank host), pointing to GitHub Pages:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
3. *(Optional, for IPv6)* Add **AAAA records** for the root domain:
   ```
   2606:50c0:8000::153
   2606:50c0:8001::153
   2606:50c0:8002::153
   2606:50c0:8003::153
   ```
4. If you also want `www.westcloset.np` to work, add a **CNAME record** for the `www` host pointing to `<your-username>.github.io`.
5. Back on GitHub, go to **Settings → Pages**, enter `westcloset.np` under **Custom domain**, and save. Once DNS has propagated (can take anywhere from a few minutes to 24 hours), GitHub will verify it and offer to **Enforce HTTPS** — turn that on.

Note: some `.np` registrations only offer limited DNS control (e.g. only a redirect, no custom A records). If your control panel doesn't have a place to add A/AAAA records, you'll need to ask Mercantile Communications or your registrar to enable full DNS management first.
