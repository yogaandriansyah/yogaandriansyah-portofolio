# Yoga Andriansyah — IT Professional Portfolio

A responsive, bilingual personal portfolio website built with HTML5, CSS3, and vanilla JavaScript. Designed for GitHub Pages hosting.

## Features
- Responsive dark modern / corporate tech layout
- English and Indonesian language switcher
- Professional profile, experience, skills, project, certification, and contact sections
- Download links for IT and HR CV PDFs (the homepage CTA currently downloads the IT CV)
- Mobile navigation
- Project and certification content areas ready for future additions

## Run locally
Open `index.html` in a browser, or use a local static server such as VS Code Live Server.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `yogaandriansyah.github.io`.
2. Upload the contents of this folder to the repository root.
3. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`.
4. Save and wait for GitHub Pages to publish the site.

No PHP backend is used in this first static version. GitHub Pages does not execute PHP. A Laravel/PHP backend can be added later and hosted separately if dynamic features are needed.

## Update content
- Main content and section structure: `index.html`
- Visual design: `assets/css/style.css`
- Translations and menu behavior: `assets/js/main.js`
- Profile image: `assets/images/yoga-portrait.png`
- CV files: `assets/docs/`

Replace placeholder project/certification content or add more cards in `index.html` when documentation is ready.
