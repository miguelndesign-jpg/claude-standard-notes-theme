# Claude Warm — Standard Notes theme

A Claude / Anthropic-inspired warm theme for Standard Notes. It uses a parchment canvas, soft stone sidebars, espresso text, and muted terracotta accents.

## Files

- `theme.css` — the theme stylesheet.
- `ext.json` — Standard Notes extension manifest (edit the GitHub username placeholder before publishing).
- `package.json` — metadata used for Standard Notes desktop local installation.

## Free installation using GitHub Pages

Standard Notes themes are CSS extensions. Standard Notes' hosted extension flow needs a public URL for the manifest and stylesheet. You can host both for free with GitHub Pages:

1. Create a **public** GitHub repository named `claude-standard-notes-theme`.
2. Upload `theme.css`, `ext.json`, and `package.json` to the repository's root on the `main` branch.
3. Open `ext.json` and replace both instances of `YOUR-GITHUB-USERNAME` with your GitHub username. Keep the repository name as `claude-standard-notes-theme` unless you also update the URLs.
4. In the repository, open **Settings → Pages**. Set the build source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
5. After GitHub Pages has published the site, your extension manifest will be at:

   `https://YOUR-GITHUB-USERNAME.github.io/claude-standard-notes-theme/ext.json`

6. In Standard Notes, open **Extensions** → **Import Extension**. Paste that `ext.json` URL into **Extension Link**, press Enter, install the theme, and activate **Claude Warm**.

The `download_url` in the manifest points to the repository's `main` branch ZIP, which includes `package.json` and `theme.css` for desktop local installation. If you rename the repository, update the URLs in `ext.json` too.

## Notes

- This is an independent community theme, not an official Anthropic or Standard Notes product.
- No external fonts, scripts, trackers, or network assets are used by the stylesheet.
- Standard Notes' theme system applies the CSS variables across supported app surfaces. Some platform-specific controls may retain native styling.
