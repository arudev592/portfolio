# ARUNALU — Personal Portfolio Website

A responsive, standalone filmmaker and visual designer portfolio built with plain HTML, CSS and JavaScript.

## Files
- `index.html` — page structure and editable text
- `style.css` — visual styling, responsive layouts and image backgrounds
- `script.js` — mobile navigation, reveal animations and current year
- `assets/` — reserved for your local images, logos and media

## Preview locally
1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. For best results, run a local static server (for example, VS Code Live Server).

## Replace before publishing
This is a design prototype populated with sample project titles and placeholder copy. Replace these with real work and accurate details.

### 1. Hero and project images
Open `style.css` and search for `background-image`.
Replace the Unsplash image URLs with your own images. Recommended:
- Hero: wide landscape image, 2200 × 1400 px or larger
- Project images: 1200 × 1500 px (portrait) or 1600 × 1100 px (landscape)
- Closing image: wide landscape image

You can also put images in `assets/` and use paths such as:
`background-image: url("assets/hero.jpg");`

### 2. Portrait
The About portrait is currently a CSS placeholder. Replace the `.portrait-placeholder` element in `index.html` with:
`<img class="portrait-image" src="assets/arunalu-portrait.jpg" alt="Arunalu">`
Then add this CSS:
`.portrait-image { width:100%; aspect-ratio:4/5; object-fit:cover; display:block; }`

### 3. Contact and social links
In `index.html`, replace:
- `hello@arunalu.com` with your real email
- Instagram and Behance profile URLs with your actual profiles
- Any sample project names, descriptions and dates with verified project information

### 4. Fonts
The site loads Google Fonts (DM Sans, DM Mono and Playfair Display). A connection is required. If you want fully self-hosted fonts, download appropriately licensed font files and update the CSS.

## Hosting
This is a static website. It can be hosted on services such as Netlify, GitHub Pages or other static web hosts. It is not a native Wix template and cannot be imported as an editable Wix Studio site by uploading this ZIP. It can be hosted independently, or its design can later be recreated/adapted in Wix.

## Notes
- No build tools or package installation required.
- Mobile navigation and scroll reveal effects are included.
- Uses remote Unsplash image URLs as temporary visual placeholders; replace them with your own licensed imagery before public launch.
- Check all links and test on mobile before publishing.


## Multi-page portfolio structure
- `index.html` — homepage and overview
- `graphic-design.html` — graphic design showcase
- `video-editing.html` — video editing showcase
- `filmmaking-landscape.html` — landscape / widescreen filmmaking (16:9)
- `filmmaking-vertical.html` — vertical filmmaking (9:16)

All pages share the same header, footer, typography and colour system. Update the navigation links consistently if you rename pages. Replace the gallery placeholders with real project images, titles, roles and dates before launch.
