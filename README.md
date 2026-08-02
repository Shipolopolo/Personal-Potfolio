# EPM Web Solutions — Website

Premium, mobile-first marketing site for EPM Web Solutions. Single-page, no build step, no dependencies. Just static files.

## What's inside
- `index.html` — the full site (HTML, CSS, JS inline)
- `404.html` — branded not-found page
- `favicon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — icons
- `og-image.png` — link-preview image for WhatsApp / Facebook / Twitter
- `manifest.webmanifest` + `sw.js` — makes the site installable (PWA) and work offline
- `robots.txt`, `sitemap.xml` — SEO basics

## Key features
- Interactive **Instant Quote Builder** that sends the quote to WhatsApp
- **Before/After** drag slider
- Contact form that compiles into a WhatsApp message (with email fallback) + validation
- Dark / light mode, sticky mobile action bar, animated stats, scrollspy nav
- Full SEO: Open Graph, Twitter cards, LocalBusiness + FAQ structured data
- Accessibility: skip link, visible focus, keyboard-operable slider, reduced-motion support

## Deploy (Cloudflare Pages — recommended)
1. Push this folder to a GitHub repo (or drag-and-drop the folder in the Cloudflare Pages dashboard).
2. In Cloudflare Pages: **Create project → Direct Upload** (or connect the repo).
3. Build command: *(none)*. Output directory: `/` (the folder root).
4. Deploy. Connect your custom domain when ready.

## Deploy (GitHub Pages)
1. Create a repo and upload these files to the root.
2. Settings → Pages → Source: `main` branch, `/root`.
3. Save. Your site goes live at the Pages URL.

## ONE thing to change before going live
Search-and-replace the placeholder domain `epmwebsolutions.co.ke` with your real domain in:
- `index.html` (canonical, og:url, og:image, twitter:image, structured data)
- `robots.txt`, `sitemap.xml`

The link-preview image (`og-image.png`) needs a real absolute URL to show up on WhatsApp, so this step matters for sharing.

## Contact details used
- WhatsApp: +254 768 038 600
- Email: ericpaulmacharia@gmail.com

Designed by Eric Paul Macharia.
