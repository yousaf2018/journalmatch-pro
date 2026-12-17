# JournalMatch Pro — Zero-APC, OA Fees & Q1–Q4 Journal Finder

A free, client-side web app that helps researchers match their manuscript to Zero-APC and Open Access journals with live APC fees and Q1–Q4 quartile rankings. No server, no signup, no API key required.

## Live Demo

Hosted on GitHub Pages: https://YOUR_USERNAME.github.io/journalmatch-pro/

*(Replace `YOUR_USERNAME` with your GitHub username after enabling Pages.)*

## Features

- **Zero-APC focus**: Filter by Diamond OA (Tier A, $0), Subscription/Hybrid (Tier B), or include Paid Gold OA (Tier D).
- **Q1–Q4 quartiles**: Verified via Scimago CSV import, manual entry, Gemini verification, or citation-percentile estimates.
- **Live APC fees**: Enriched from OpenAlex Sources and DOAJ; supports USD, EUR, GBP.
- **Multi-source search**: OpenAlex semantic search → DOAJ → Europe PMC → Crossref fallback.
- **Bilingual**: English and Traditional Chinese (繁體中文).
- **Cover letter draft generator**, CSV export, journal detail drawer with manual APC/IF override.
- **100% client-side**: Runs entirely in the browser; data persists in `localStorage`.

## Tech Stack

- Single-file vanilla HTML/CSS/JS (no build step, no framework)
- OpenAlex API (Works + Sources)
- DOAJ API
- Europe PMC REST API
- Crossref Works API
- Gemini API (optional, user-supplied key for verification)

## How to Run Locally

Just open `journalmatch_pro_zero_apc_oa_fees_api_tutorial.html` in any modern browser. No installation required.

## Deploy to GitHub Pages

1. Create a new public repository on GitHub (e.g. `journalmatch-pro`).
2. Push this repository:

   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/journalmatch-pro.git
   git branch -M main
   git push -u origin main
   ```

3. In the GitHub repo → **Settings** → **Pages**.
4. Under **Build and deployment** → **Source**, select **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then click **Save**.
6. Your app will be live at `https://YOUR_USERNAME.github.io/journalmatch-pro/`.

## SEO

The HTML includes meta description, keywords, Open Graph, and Twitter Card tags for search engine indexing. Update `YOUR_USERNAME` in the `<link rel="canonical">` and `og:url` tags to match your GitHub Pages URL.

## License

MIT License
