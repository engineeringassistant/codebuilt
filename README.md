# CodeBuilt Website

A responsive, static website for CodeBuilt, designed for GitHub Pages.

## Included
- Responsive dark-theme landing page
- CodeBuilt introduction, philosophy and Agile-inspired approach
- Development capabilities and portfolio sections
- Portfolio category filters
- APK, scripts, documentation and video resource sections
- Mobile navigation and subtle scroll reveals
- No build tools or server-side dependencies

## Before publishing
Update the placeholder links in `index.html`:
- Replace `https://github.com/` with your actual GitHub profile or organisation URL.
- Replace `https://www.youtube.com/` with your CodeBuilt YouTube channel URL.
- Update the four sample portfolio cards with real project details.
- Add actual release and documentation URLs only after the files are reviewed and published.
- Add your preferred contact method when ready.

The project cards are illustrative portfolio categories, not claims that those specific products are released.

## Publish using GitHub Pages
1. Create or open the repository intended for the website.
2. Upload the contents of this folder to the repository root. `index.html` must be at the root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages deployment to complete. The URL is shown in Settings → Pages.

For a personal site, the repository is normally named `<github-username>.github.io`.
For a project repository, GitHub Pages normally publishes under `https://<github-username>.github.io/<repository-name>/`.

## Recommended release workflow
- Keep source code in its own repository.
- Publish APKs, installers and versioned packages through GitHub Releases.
- Link release assets from the website rather than committing large binaries to the website repository.
- Host demonstration videos on YouTube and embed or link them from a project page.
- Do not publish API keys, tokens, passwords, private configuration files or personal data.
- For Android APKs, provide version, Android requirements, release notes and a checksum where practical.

## Local preview
Open `index.html` in a modern browser. For a local development server, use the VS Code Live Server extension or run `python -m http.server 8000` from this directory.
