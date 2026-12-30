# ch-astro.com — Professional Website

A multi-page static site for Chris Hamilton

## Structure

| File | Purpose |
|------|---------|
| `index.html` | Homepage — bio, photo placeholder, external links |
| `research.html` | Research themes and recent work |
| `people.html` | People at Princeton and the Institute for Advanced Study |
| `publications.html` | Full bibliography with arXiv & ADS links |
| `errata.html` | Known errors in first-author journal papers (linked from Publications) |
| `teaching.html` | Courses, lecture notes, summer school |
| `css/styles.css` | Typography and layout |
| `js/tailwind-config.js` | Tailwind color & font tokens |

## Local preview

```bash
cd /Users/chamilton/Documents/Website
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).
