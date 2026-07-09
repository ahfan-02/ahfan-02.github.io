# Personal Academic Website

Source for a GitHub Pages personal site, built with plain HTML, CSS, and JavaScript (no build step required).

## Structure

```
.
├── index.html        # Page content
├── css/
│   └── style.css      # Styles (light theme by default, dark theme via toggle)
├── js/
│   └── main.js         # Theme toggle + mobile nav
└── README.md
```

## Local preview

Just open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying to GitHub Pages

1. Create a repository named `your-username.github.io` (must match your GitHub username exactly).
2. Push these files to the root of the `main` branch.
3. In the repo, go to **Settings → Pages**, and under "Source" select the `main` branch, root folder.
4. Your site will be live at `https://your-username.github.io` within a minute or two.

## Editing content

All page content lives in `index.html`. Sections are marked with `<section id="...">` and can be reordered or removed as needed. Colors and type are controlled via CSS custom properties at the top of `css/style.css` — edit the `:root` and `[data-theme="dark"]` blocks to adjust the palette.
