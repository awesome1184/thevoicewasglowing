# The Voice Was Glowing

A small, browser-based filter that turns a rough internet comment into a clearer, kinder version, then previews it with a neon text glow.

## Use it

1. Open [the live page](https://awesome1184.github.io/thevoicewasglowing/) once GitHub Pages is enabled.
2. Paste or type a comment.
3. Pick a tone: **Kind**, **Clear & direct**, or **Positive**.
4. Choose a glow color and intensity.
5. Select **Make it glow**, then copy the result.

You can also press **Ctrl/⌘ + Enter** while typing to run the filter.

## Run locally

No build step, dependencies, API key, or server are required. Open `index.html` in a modern browser.

## How the filter works

The app runs entirely in the browser. It uses a small set of phrase-level substitutions for common insults and hostile wording, normalizes shouting and repeated punctuation, and applies the selected tone. It does not call an AI service, scrape comment URLs, or send text to a server. Paste the comment text you want to transform.

The rewrite is intentionally lightweight. It can miss context, change nuance, or produce an awkward sentence, so review the output before posting.

## Deploy with GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)`, then save.
4. GitHub will publish the static site at the URL above after the Pages build completes.

## Files

- `index.html` — the complete responsive app, styles, and client-side filter.
