# dotring-site

Static GitHub Pages website for **Dotring**, including the Privacy Policy and Support pages required for App Store Connect.

## Live URLs

- **Home:** https://bradbonner.github.io/dotring-site/
- **Support:** https://bradbonner.github.io/dotring-site/support.html
- **Privacy Policy:** https://bradbonner.github.io/dotring-site/privacy.html

## Files

- `index.html` — Landing page overview for Dotring
- `privacy.html` — Privacy Policy (zero data collection, local `UserDefaults` storage, Apple StoreKit for optional Dotring Pro purchases/restores)
- `support.html` — FAQ, clue guide, Dotring Pro / Restore Purchases guide, and bug/feature reporting via GitHub Issues
- `styles.css` — Responsive light/dark stylesheet matching Dotring's palette
- `.nojekyll` — Disables Jekyll processing on GitHub Pages

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.
