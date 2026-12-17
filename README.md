# Divya Chacko portfolio

A static, one-page portfolio for Divya Chacko. No build step is required. GitHub Pages can serve the files from the repository root.

## Enable GitHub Pages

In `jojo62000/divya-portfolio`, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`. Save. The repository includes `.nojekyll` so Pages serves the static files directly.

The repository includes `CNAME` with `divyachacko.com`. In **Settings → Pages → Custom domain**, confirm that GitHub shows `divyachacko.com`. If it does not, enter it and save.

## Connect divyachacko.com

At the DNS provider for the domain:

- Replace any existing apex (`@`) A records with GitHub Pages' four A records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`.
- For `www`, use a CNAME pointing to `jojo62000.github.io`. Remove any conflicting `www` A, AAAA, or CNAME record first.

These are the values in GitHub's documentation as of site preparation. Check GitHub's current Pages documentation before changing DNS. DNS and certificate issuance can take time. Once GitHub validates the domain, enable **Enforce HTTPS** in Pages settings. Check both `https://divyachacko.com` and `https://www.divyachacko.com`.

Changing the existing apex DNS record moves traffic for `divyachacko.com` from its current host to GitHub Pages. It does not change the separate `impact.jojomoolayil.com` site.

## Content notes

Copy is based on the supplied LinkedIn profile PDF, the March 2025 résumé, and the user's direction. It avoids adding achievements that were not documented. Divya should review the wording before launch. The site links to LinkedIn only; her email is not published in the HTML. The hero portrait is extracted from the supplied résumé PDF. Replace `divya-portrait.png` with a higher resolution copy of the same photo if one is available.
