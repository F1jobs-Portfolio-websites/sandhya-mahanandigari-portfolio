# Naga Sandhya Mahanandigari, portfolio

Static one-page site. No build step: any static host can serve this folder as is.

```
index.html                 the page
assets/site.css            all styles (light and dark follow the visitor's system setting)
assets/site.js             small enhancements: scroll reveals, count-up figures, the Selected work tabs, nav highlight
assets/files/...pdf        resume download (her default ApplyEze resume as of 3 Dec 2026)
assets/images/social-card.png  link preview image, 1200x630
assets/logos/               employer logos (Early Warning, Key Energy, Aetna, Kellogg's)
favicon.svg, apple-touch-icon.png, 404.html, robots.txt, .nojekyll
```

All copy comes from the 3 Dec 2026 resume. Nothing on the page goes beyond what that resume says.

## Preview locally

```
cd ~/sandhya-mahanandigari-portfolio && python3 -m http.server 8080
```

Then open http://localhost:8080.

## Hosting options

- **GitHub Pages**: push this folder to a repo named `<username>.github.io` (or any repo with Pages turned on, serving from the root of `main`). `.nojekyll` is already here.
- **Netlify Drop**: drag the folder onto app.netlify.com/drop.
- **Vercel**: `vercel deploy --prod` from this folder, framework "Other", no build command.

For a custom domain on GitHub Pages, add a `CNAME` file containing just the domain.

## Live site

Hosted on GitHub Pages from `main` (root) of the public repo
`F1jobs-Portfolio-websites/sandhya-mahanandigari-portfolio`:

https://f1jobs-portfolio-websites.github.io/sandhya-mahanandigari-portfolio/

A push to `main` redeploys it in a minute or two.

The canonical link, `og:url` and `og:image` in `index.html` use that absolute URL, because LinkedIn and Slack ignore a relative image path. `404.html` links with the `/sandhya-mahanandigari-portfolio/` prefix, because Pages serves it for every missing path under the project, so a plain relative path would break on nested URLs.

If the site moves to a custom domain, add a `CNAME` file containing just the domain, then change those absolute URLs in `index.html` and the `/sandhya-mahanandigari-portfolio/` prefixes in `404.html` to match.

## Updating

If her resume changes, replace the PDF in `assets/files/` and update the matching text in `index.html`. Figures such as 350+, 4,000+, 30% and 40% appear in the hero diagram caption, the numbers band and the Selected work panels, so change them everywhere they appear. The social card is a rendered PNG; regenerate it if the name or title changes.

The employer logos are shown as one-colour silhouettes through a CSS filter, so they follow light and dark mode. Sources: Early Warning and Key Energy from their own websites, Aetna and Kellogg's from Wikimedia Commons. Each logo's optical height is set by `--h` on its `.lg-*` class in `site.css`.

The page works without JavaScript (all Selected work panels show stacked) and honors reduced-motion settings.
