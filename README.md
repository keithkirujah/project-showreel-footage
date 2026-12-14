# Developer Portfolio — Project Showreel

A responsive, static portfolio showcasing four products and their walkthrough videos.

## Featured projects

- **NextGen ERP Desktop** — Python, PySide6, SQLite, ReportLab. Offline-first Windows business management software.
- **99 COMPUTERS** — Retail and IT services website with product discovery and staff catalogue workflows.
- **Kabuko Homes** — Kenyan property discovery platform for sales, long-term rentals and short stays.
- **Chrismaic International Limited** — Construction company website and service presentation.

## Run locally

Open `index.html` in a browser, or serve this folder with any static web server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deployment

This is a static site and can be deployed to Vercel, Netlify or GitHub Pages. For Vercel, import this repository and use:
- Framework preset: Other
- Build command: leave empty
- Output directory: `.`

The project walkthrough MP4 files are loaded on demand from this repository's `main` branch. They are not downloaded until a visitor opens a walkthrough.

## Notes

- The ERP is a desktop application, not a browser-based live demo. Its repository link is provided instead.
- Kabuko Homes is a private source repository; only its public website is linked here.
- All four walkthroughs are loaded from the existing showreel footage assets.
