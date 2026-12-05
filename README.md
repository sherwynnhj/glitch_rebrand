# Glitch Agency landing page

Concept work by Sherwyn Ng. Not an official Glitch Agency website.

## What's in this folder
- `index.html` the whole page (styles and script are inside it)
- `assets/fonts/` Oxyom and Davors
- `assets/img/` logo, ghost icons, 3D ghost renders, link preview image

## Run it on your computer
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Make the contact form send for real
1. Create a free form at https://formspree.io and copy its endpoint URL.
2. In `index.html`, find `const FORM_ENDPOINT = '';` and paste the URL between the quotes.
3. Upload the changed `index.html` to GitHub.

## Social links
Search `index.html` for `aria-label="Glitch Agency on` and replace each `href="#"` with the real profile URL.
