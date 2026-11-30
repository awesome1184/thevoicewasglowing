# The Voice Was Glowing

Upload a screenshot of an internet comment and make the **actual letters** glow intensely. The screenshot itself is preserved: the app does not rewrite, paraphrase, or regenerate the comment.

## Use it

Open the GitHub Pages site: https://awesome1184.github.io/thevoicewasglowing/

1. Upload a PNG, JPG, or WebP screenshot (up to 15 MB).
2. Pick a neon color.
3. Set the glow intensity and spread. Both default to very high values.
4. Select **Find the words & make them glow**.
5. Download the glowing screenshot as a PNG.

## How it works

- Tesseract.js recognizes word locations in the screenshot.
- The app samples the pixels around each recognized word to isolate the original letter shapes.
- It layers several wide, bright neon blooms behind those letter pixels, then adds a white-hot core.
- The image is processed in your browser. The screenshot is not uploaded to a server. Tesseract.js and its English language data are loaded from jsDelivr when needed.

The filter works best on clear screenshots with readable, high-contrast text. If the source text blends into its background, some glyph pixels may be missed.

## Run locally

Open `index.html` in a modern browser with an internet connection (needed to load Tesseract.js and its language model). No build step, server, API key, or package installation is required.

## GitHub Pages

The `.github/workflows/deploy.yml` workflow deploys the repository root to GitHub Pages on pushes to `main` and on manual dispatch. The repository must have GitHub Actions allowed and the workflow token must have Pages deployment permissions. The first deployment may also require Pages to be enabled for the repository by an administrator.

## Files

- `index.html` — screenshot uploader, in-browser OCR, pixel-level neon glow, preview, and PNG export.
- `.github/workflows/deploy.yml` — GitHub Pages deployment workflow.
