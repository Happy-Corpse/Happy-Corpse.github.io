# Han Zhu | Academic Homepage

Source for [happy-corpse.github.io](https://happy-corpse.github.io/).

The homepage uses `index.html` and eight paper figures in `assets/papers/`. There is no build step. GitHub Pages publishes the files from the repository root. The `.nojekyll` file tells GitHub Pages to serve the static page directly. The older Academic Pages template files remain in this repository but are not used by the homepage.

## Update the site

Edit `index.html`, commit the change, and push to `master`. GitHub Pages will publish the new version automatically.

- Edit `<p class="intro-text">` to change the opening biography or supervisor links.
- Edit the paragraph under `<section id="research">` to change the Research description.
- Each publication is one `<li>` inside `<ul class="publication-list">`. Edit its title, author names, venue, and `<p class="paper-summary">` text there. Use `<sup>*</sup>` for verified equal contribution and `<sup>#</sup>` for a verified corresponding author; leave the marker out when unverified.
- Replace a paper thumbnail by updating its matching `.webp` file in `assets/papers/`, or change its `<img src="...">` path. The image link's `href` should point to the same file. Update its `alt` text if you use a different figure.
The seven ACL Anthology paper thumbnails are cropped from Figure 1 of their PDFs. SEPA uses Figure 2, which presents the full framework, from its camera-ready PDF. Clicking a thumbnail opens a larger copy. The paper summaries and author markers were checked against the corresponding PDFs. No author-role marker is shown where the paper does not provide one.

The academic details were checked against Han Zhu's December 2026 CV. The selected publication links point to the ACL Anthology. The public page intentionally omits the phone number in the CV.
