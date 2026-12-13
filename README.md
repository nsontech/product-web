# Nson Tech Innovation Website

A responsive, single-page product website built with plain HTML, CSS, and JavaScript.

## Open in VS Code

1. Extract `nson-tech-website.zip`.
2. Open the extracted `nson-tech-website` folder in VS Code.
3. Open `index.html` in a browser, or install the **Live Server** VS Code extension and click **Go Live**.

No package installation or build command is required.

## Files

- `index.html` — page content and sections
- `styles.css` — layout, colors, responsive design, and animation
- `script.js` — mobile navigation, scroll effects, form validation, and contact action
- `assets/projects/` — public project photos, videos, and documents, grouped by project folder
- `assets/projects/README.md` — steps for adding a project and embedding a video
- `assets/projects/home-automation-controller/` — the controller photos and datasheet shown on the site

## Before publishing

The published contact email is `nsontechinnovation@gmail.com`.

## Add project photos or videos

Create a folder for the project inside `assets/projects/`, copy its media into that folder, then copy and edit a project card in `index.html`. Static hosting does not display files just because they are inside a folder, so each project needs a card with links to its media. See [`assets/projects/README.md`](assets/projects/README.md) for a video example and the exact steps. After adding the card and files, publish the updated site folder again.

The contact form currently validates the visitor's entries and opens their email application using `mailto:`. For submissions that work without an email app, connect the form to a service such as Formspree, Netlify Forms, or your own server endpoint.

Review the company description and technical specifications before publishing to ensure every statement matches the final production unit. The datasheet notes that relay contact ratings do not by themselves establish the complete assembly rating for household mains loads.

## Publish options

You can upload the folder to GitHub Pages, Netlify, Cloudflare Pages, or any standard web host. The entry file is `index.html`.
