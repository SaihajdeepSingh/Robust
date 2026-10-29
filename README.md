# Robust Gym website

Static site, no build step.

- `index.html` is the whole page. `assets/` holds the images, posters and videos.
- Deploy: push this folder to GitHub and import it in Vercel (framework: Other), or run `vercel` in this folder.
- The page currently uses dummy details: city (Greenfield), address, phone and WhatsApp number (+91 98765 43210), coach names, hours and prices. Replace them before launch (also in `llms.txt`, and the WhatsApp/tel links near the bottom of `index.html`).
- Replace YOUR-DOMAIN in `robots.txt` and `sitemap.xml`. Add a canonical link, og:image and the full schema (address, phone, geo, image, sameAs) once real details exist.
- Swap the AI-style photos for real photos of the gym (keep the same file names, or update the paths).
