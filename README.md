# solleti.dev

Personal site and project portfolio for Sai Ram Reddy Solleti — AI/ML and IoT engineer.

Live at **[solleti.dev](https://solleti.dev)**.

## Stack

No framework and no build step: one hand-written HTML file. Fonts are Bricolage Grotesque, Inter and
JetBrains Mono from Google Fonts. The 3D glass shapes use Three.js, loaded as an ES module from jsDelivr;
everything else (bento grid, skill tabs, scroll-filled timeline, stacking project cards, the small result
charts and the counters) is hand-written CSS and vanilla JavaScript. Motion is reduced for visitors who
ask for it.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire site |
| `resume.pdf` | Résumé, linked from the nav |
| `favicon.svg` | Favicon |
| `CNAME` | Custom domain for GitHub Pages |
| `robots.txt`, `sitemap.xml` | Search indexing |
| `404.html` | Not-found page |
| `.nojekyll` | Skip Jekyll processing |

## Local preview

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying

Pushed to `main`; GitHub Pages serves from the repository root.
