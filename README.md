# The Voice Was Glowing

Upload a screenshot of an internet comment and make the **actual letters** glow with an oversized neon bloom. The screenshot stays the screenshot: the app does not rewrite, paraphrase, or regenerate the comment.

## Use it

Open the GitHub Pages site: https://awesome1184.github.io/thevoicewasglowing/

1. Upload a PNG, JPG, or WebP screenshot (up to 15 MB).
2. Pick a neon color.
3. Set glow intensity and spread. Both default to maximum.
4. Select **Find the words & make them glow**.
5. Open **Edit selection** to click individual words or drag a box around a passage. Click **Select all** or **Clear** to change the selection.
6. Download the glowing screenshot as a PNG.

## What it does

- Tesseract.js recognizes word locations in the screenshot.
- The app detects predominantly bright screenshots and automatically converts them to a dark-mode look before rendering the result. Dark screenshots are left as they are.
- It samples the pixels around recognized words to isolate the original letter shapes.
- It layers several oversized neon blooms behind those letter pixels, then adds bright centers. At high settings the bloom is intentionally allowed to wash over and partly obscure the lettering.
- After OCR, the selection editor lets you toggle words individually or drag a rectangle to select a passage. Only selected words receive the glow; use **Select all** or **Clear** to change the selection.
- The image is processed in your browser. The screenshot is not uploaded to a server. Tesseract.js and its English language data are loaded from jsDelivr when needed.

The filter works best on clear screenshots with readable text. OCR uses the original screenshot before the dark-mode conversion. If the source text blends into its background, some glyph pixels may be missed.

## Run locally

Open `index.html` in a modern browser with an internet connection (needed to load Tesseract.js and its language model). No build step, server, API key, or package installation is required.

## GitHub Pages

The `.github/workflows/deploy.yml` workflow deploys the repository root to GitHub Pages on pushes to `main` and on manual dispatch. The repository must have GitHub Actions allowed and the workflow token must have Pages deployment permissions.

## Files

- `index.html` — screenshot uploader, in-browser OCR, automatic dark-mode conversion, pixel-level neon glow, preview, and PNG export.
- `.github/workflows/deploy.yml` — GitHub Pages deployment workflow.
