# Divya Chacko portfolio

A static, one-page portfolio for Divya Chacko. No build step is required. Open `index.html` locally or serve the folder with any static web server.

## Publish with GitHub Pages

1. Create a **public** repository in the GitHub account that should own the site, for example `jojo62000/divya-portfolio`. GitHub Pages can serve a project repository at `https://jojo62000.github.io/divya-portfolio/`. The custom domain will point to this repository's Pages site.
2. Push the files in this folder to the repository's `main` branch.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. In **Settings → Pages → Custom domain**, enter `divyachacko.com`. The included `CNAME` file records the same domain in the repository.
5. At the domain's DNS provider, add four `A` records for the apex (`@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`. For `www`, add a `CNAME` pointing to `jojo62000.github.io`. These are GitHub Pages' published addresses as of site preparation; check GitHub's current documentation before changing DNS.
6. Once GitHub verifies the DNS and serves the site, turn on **Enforce HTTPS** in Pages settings. Check both `https://divyachacko.com` and `https://www.divyachacko.com`.

The site is written to work at the domain root or a GitHub Pages project path. Update the canonical and Open Graph URLs in `index.html` if the final domain changes.

## Content notes

Copy is based on the supplied LinkedIn profile PDF, the March 2025 résumé, and the user's direction. It intentionally avoids performance metrics and project claims that were not documented. Divya should review the wording before launch. The site links to LinkedIn only; her email is not published in the HTML. The hero portrait is extracted from the supplied résumé PDF. Replace `divya-portrait.png` with a higher resolution copy of the same photo if one is available.
