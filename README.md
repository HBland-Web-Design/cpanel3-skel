# cpanel3-skel

Static coming-soon page copied into newly created cPanel accounts.

## Deploy

Copy the **contents** of this repository into the server's configured cPanel skeleton directory (commonly `/root/cpanel3-skel/`). The resulting page must be at `public_html/index.html` inside that directory. No build, JavaScript, PHP, or package installation is required. All fonts and visual assets are local.

Changes to the skeleton apply to accounts created afterwards. Existing accounts need a separate, deliberate update; do not overwrite a client's live website.

## Brand and design

Aligned with [HBland-Web-Design/hbland_co_uk](https://github.com/HBland-Web-Design/hbland_co_uk/tree/develop) on 30 December 2026:

- H mark and HBLAND wordmark from `src/components/Logo.astro`; favicon from `public/favicon.svg`.
- Indigo `#221a46`, violet `#8768ff`, accessible action purple `#4423c7`, and warm neutrals from `src/styles/global.css`.
- Poppins body/wordmark and Roboto headings, served as local WOFF2 files. Font licences are included in `public_html/fonts/`.
- Responsive layout, visible keyboard focus, skip link, semantic headings, and no animation.

The former page used fixed positioning and a 600px content width, an insecure HTTP font import, missing favicon references, and unused slideshow libraries. These have been replaced with a small standalone HTML/CSS page, removing approximately 7MB of legacy backgrounds and scripts.

## Customisation and launch

Edit `public_html/index.html` for copy and `public_html/css/styles.css` for styling. The page deliberately makes no claims about the account's provisioning or launch date. Links point to the HBland website rather than an account-specific control panel.

The placeholder includes `noindex, nofollow` to keep unfinished client sites out of search results. When launching the client's site, replace this placeholder and ensure the production site does not retain that directive. Remove unused placeholder assets if they are no longer needed.

## Manual checks

Open `public_html/index.html` locally, or view a newly provisioned test account. Check narrow mobile and desktop widths, zoom to 200%, and tab through the skip link and HBland links. Confirm local fonts, stylesheet, and favicon load, and that replacing the placeholder exposes the intended production index page.
