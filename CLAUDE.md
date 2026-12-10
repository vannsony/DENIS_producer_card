# Release procedure: keep the GitHub app and the Claude page in sync

This repository is the **single source** of the DENIS Producer Identity Card.

The same `index.html` runs in two places:

| Place | Storage | Detected by |
|---|---|---|
| GitHub Pages app: https://vannsony.github.io/DENIS_producer_card/ | this device (localStorage + IndexedDB for photos) | `STANDALONE = true` (no `window.claude`) |
| Claude artifact, slug `86803da3-c96d-4d28-9e4a-97f6e9ee96c7` | Claude shared db + assets | `STANDALONE = false` |

## Every change

1. Edit `index.html` here and test both modes. Standalone: serve the folder on localhost. Artifact: the `window.claude` path.
2. Bump `APP_VERSION` in `index.html` **and** `VERSION` in `sw.js` to the same value. Otherwise installed phones keep the old cached copy.
3. Commit, then push to `main`. GitHub Pages redeploys by itself.
4. Republish the artifact from the same files. Use `publish_files` in `patch` mode with `index.html`, `manifest.webmanifest` and `icons/*`. The artifact does not need `vendor/` or `sw.js`.
5. The artifact declares the capabilities `{db:{}, downloads:true, assets:{}}`. If a change needs a new capability, declare it **before** publishing.

## Data model notes

- Collections: `producers`, `units`, `places`, `legs` (the routes register).
- Refs are written as `prod:<id>`, `unit:<id>` and `place:<id>`.
- `norm()` migrates older card shapes when a card loads, so keep it backward compatible.
- The PDF export embeds the card bundle as the attachment `producer-card.json`, and also as the Info key `/DenisCard` (base64). Import reads the Info key.
