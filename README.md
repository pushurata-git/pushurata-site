# pushurata.com

Zero-dependency light editorial portfolio site designed for Cloudflare Pages.

## Local Preview

Open `public/index.html` directly in your browser, or run:

```bash
python3 -m http.server 8080 --directory public
```

Then visit `http://localhost:8080`.

## Deployment (Cloudflare Pages)

Connect this Git repository in the Cloudflare Dashboard (**Workers & Pages → Create → Pages → Import an existing Git repository**) with:

- **Production branch:** `main`
- **Build command:** *(leave empty)*
- **Build output directory:** `public`

Every push to `main` deploys automatically to production, and branch pushes get preview URLs.

## Customizing

- **Copy, projects & links:** Edit `public/index.html` (all placeholder slots are clearly commented).
- **Colors & typography:** Edit CSS variables at the top of `public/styles.css`.
- **Project screenshots:** Place `.webp` or `.png` images in `public/assets/` and replace the `.media-placeholder` div inside each `.project-media` block with `<img src="./assets/your-image.webp" alt="...">`.
