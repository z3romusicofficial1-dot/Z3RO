# Z3RO Portfolio Website

A lightweight, responsive, single-page portfolio for Z3RO, an independent electronic music producer. Built with semantic HTML, CSS and vanilla JavaScript for GitHub Pages.

## Project structure

```text
.
├── index.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── .nojekyll
├── LICENSE
├── README.md
└── assets/
    ├── css/styles.css
    ├── js/main.js
    └── images/favicon.svg
```

## Run locally

No build tools or package installation are required.

- Open `index.html` directly in a browser, or
- Run a local static server from this directory, for example: `python -m http.server 8000`
- Visit `http://localhost:8000`

Google Fonts are loaded remotely. If unavailable, the page falls back to system sans-serif fonts.

## Deploy to GitHub Pages

1. Create a repository named exactly `YOUR-USERNAME.github.io` in your GitHub account.
2. Upload the contents of this folder to the repository root (not the parent folder).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site.
7. Open `https://YOUR-USERNAME.github.io/`.

Do not publish until you have reviewed the public email address, social links, project descriptions and all artwork/content.

## Update content

### Edit the homepage
Open `index.html` in a text editor. Update the About text, project titles, service descriptions and links.

### Add a project
Copy one `<article class="work-card">...</article>` block inside `.work-grid`. Update its title, category, number and visual class. Add an actual release link only when you have a verified public URL.

### Add a project image
Place the optimized image in `assets/images/`, then replace the relevant abstract `.work-visual` block with an `<img>` element and descriptive `alt` text. Keep images compressed and appropriately sized.

### Update social links
Search `index.html` for the existing YouTube and LinkedIn URLs. Replace them with verified public profile URLs. The GitHub profile link is intentionally omitted until its exact URL is confirmed.

### Update email
Search for `z3romusicofficial1@gmail.com` in `index.html` and replace every occurrence with the public contact address you want to display.

### Update SEO after deployment
Once the final website URL is known:
- Add a canonical link to the `<head>` of `index.html`.
- Add the final site URL to `sitemap.xml`.
- Add a `Sitemap:` line with the final sitemap URL to `robots.txt`.
- Update Open Graph metadata if a dedicated share image is added.

### Update the CV
No CV download is included because a verified CV has not been supplied. Add one only after reviewing its contents for private information.

## Privacy and security

- No analytics, trackers, backend, forms or third-party scripts are included.
- No passwords, tokens or private credentials belong in this repository.
- The supplied email is displayed as the public contact address.
- Review all content and links before publishing.

## Accessibility and performance

- Semantic landmarks and heading structure.
- Skip link and visible keyboard focus.
- Mobile navigation with `aria-expanded`.
- Reduced-motion preference support.
- Lightweight vanilla JavaScript and CSS.
- No external JavaScript dependencies.

## Known limitations

- No automated Lighthouse, browser matrix or screen-reader test has been run in this package-generation environment.
- GitHub profile identity and repository contents have not been verified.
- No official release artwork, audio previews, CV or verified release URLs were supplied, so the work cards use CSS-generated abstract visuals and link to the YouTube channel.
- The sitemap and canonical URL need the final deployment URL.


### YouTube project videos
The Selected Work section embeds four YouTube videos. YouTube supplies each video title in its player; update the video IDs in `index.html` if you want to change the selection.
