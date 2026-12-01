# AdvanceTek Solutions Website — Beginner Guide

This website is a static HTML, CSS and JavaScript website. You can edit it using VS Code or another text editor.

## Main files

- `index.html` — home page
- `about.html` — company/about page
- `service.html` — services
- `portfolio.html` — projects/portfolio
- `pricing.html` — service packages and starting prices
- `contact.html` — contact page
- `team.html` — team page
- `blog.html` — blog listing

## Folders

- `css/` — website styles. `style.css` is the shared template stylesheet; `pricing.css` styles the pricing page only.
- `js/` — scripts for interactive features.
- `img/` — logos, photos, illustrations and project images.
- `lib/` — template libraries such as Bootstrap plugins and icon fonts.
- `mail/` — contact form scripts and the original mail-related files. The PHP contact handler may need hosting configured for PHP and email delivery.

## Beginner editing workflow

1. Make a copy of the website folder before editing.
2. Open the folder in VS Code (File → Open Folder).
3. To change page text, open that page's `.html` file and edit the text between the HTML tags.
4. To change shared appearance, edit `css/style.css`.
5. To change pricing-page styling, edit `css/pricing.css`.
6. Images are stored in `img/`. Keep filenames unchanged when replacing images, or update their references in the HTML.
7. Preview the website by opening `index.html` in a browser. For best results, use VS Code Live Server.
8. Test all pages and contact forms before uploading to hosting.

## Pricing edits

Edit `pricing.html` to change packages, amounts or included items. The listed prices are illustrative starting prices in USD and should be reviewed before publishing as final commercial offers.

## Deployment

Upload the contents of the website folder (not this parent ZIP folder) to your hosting website root. Keep the `css`, `js`, `img`, `lib` and `mail` folders in place so paths continue to work.


## Technology Partners
- Open `technology-partners-admin.html` to add partner names, logos and website links.
- The editor stores data in this browser only. It does not sync to public visitors or other browsers. For shared live management, connect a backend or publish the exported data.
