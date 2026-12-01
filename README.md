# Aaron Rodrigues — personal site

A single static page: `index.html` plus the `assets/` folder. No build step.

## Put it online with GitHub Pages (free)

1. On GitHub, create a new **public** repository named exactly `Runus01.github.io`.
2. Click **Add file → Upload files**, drag in `index.html` and the `assets` folder, and commit.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the site is live at **https://runus01.github.io**.

To update it later, edit `index.html` (or upload a new copy) and commit. GitHub redeploys on every push.

## Optional: your own domain

1. Buy a domain in Cloudflare Registrar (the same account that holds oshiloot.com), for example `aaronrodrigues.dev`.
2. In Cloudflare DNS, add these records, all set to **DNS only** (grey cloud) so GitHub can issue the HTTPS certificate:
   - `A` records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record for `www` pointing to `runus01.github.io`
3. In the repo's **Settings → Pages**, type the domain under "Custom domain", save, then tick **Enforce HTTPS** once it becomes available.

## Editing notes

- Text for the journey, projects and contact sections is plain HTML near the top of `<body>`.
- Skills are the `skills` array in the script at the bottom. Each group has its own colour.
- The physics library (Matter.js 0.20.0) loads from cdnjs, with jsDelivr as a backup.
- Photos live in `assets/`. Replace `aaron.jpg` with any square photo to change the portrait.
