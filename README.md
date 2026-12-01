# pushurata.com

Minimal, zero-dependency static site designed for Cloudflare Pages.

## Local Preview

Open `public/index.html` directly in your browser, or run:

```bash
python3 -m http.server 8080 --directory public
```

Then visit `http://localhost:8080` (along with `http://localhost:8080/bandolier/`, `/bandolier/privacy/`, and `/bandolier/terms/`).

## Deployment (Cloudflare Pages)

Connect this Git repository in the Cloudflare Dashboard (**Workers & Pages → Create → Pages → Import an existing Git repository**) with:

- **Production branch:** `main`
- **Build command:** *(leave empty)*
- **Build output directory:** `public`

Every push to `main` deploys automatically to production, and branch pushes get preview URLs.

## Customizing

- **Copy & links:** Edit `public/index.html`, `public/bandolier/index.html`, `public/bandolier/privacy/index.html`, `public/bandolier/terms/index.html`, and `public/404.html`.
- **Colors & typography:** Edit CSS variables at the top of `public/styles.css`.
