# SmartTools24

A responsive, browser-based collection of free online utilities.

## Included tools
- Word counter and case converter
- JSON formatter and validator
- Percentage, age and EMI calculators
- Image compressor and resizer
- QR code generator
- PDF merger

## Run locally
Open `index.html` in a browser, or use VS Code with the Live Server extension.

## Deploy
This is a static website. Connect this repository to Cloudflare Pages with branch `main`, framework preset `None`, build command `exit 0`, and output directory `/` (or `.`).

## Notes
Image processing and PDF merging run in the browser. QR generation and PDF merging load third-party libraries from CDNs. Update the placeholder Pages URL in `robots.txt` and `sitemap.xml` after deployment. Add genuine Privacy, Terms and Contact pages before publishing; the footer links are placeholders until those pages are created.
