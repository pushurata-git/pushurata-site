# pushurata.com

Zero-dependency light editorial portfolio site designed for Cloudflare Pages.

## Local Preview

Open `index.html` directly in your browser, or run:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Customizing

- **Copy, projects & links:** Edit `index.html` (all placeholder slots are clearly commented).
- **Colors & typography:** Edit CSS variables at the top of `styles.css`.
- **Project screenshots:** Place `.webp` or `.png` images in an `assets/` folder and replace the `.media-placeholder` div inside each `.project-media` block with `<img src="./assets/your-image.webp" alt="...">`.
