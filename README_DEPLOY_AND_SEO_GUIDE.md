# YMAR Infotech SEO-Ready Vercel Website

Live target URL: https://ymarinfotech.vercel.app/

## Files included
- `index.html` - SEO improved one-page website
- `robots.txt` - allows Google crawling and points to sitemap
- `sitemap.xml` - homepage URL for Google discovery
- `vercel.json` - static deployment headers and clean URL settings
- `site.webmanifest` - basic PWA/browser metadata
- `assets/favicon.svg`, `assets/apple-touch-icon.png`, `assets/icon-512.png`, `assets/ymar-og.png` - favicon and social sharing assets
- `404.html` - simple not found page
- `future-domain-redirect-example.vercel.json` - example for future .com migration only; do not use now unless you replace YOUR-DOMAIN.com

## How to upload on Vercel
1. Extract this ZIP.
2. Open Vercel dashboard.
3. Create a new project or open existing YMAR Infotech project.
4. Upload/import the extracted folder.
5. Make sure `index.html`, `robots.txt`, `sitemap.xml`, and `vercel.json` are in the project root.
6. Deploy.
7. After deployment, open these URLs and confirm they work:
   - https://ymarinfotech.vercel.app/
   - https://ymarinfotech.vercel.app/robots.txt
   - https://ymarinfotech.vercel.app/sitemap.xml

## Google Search Console steps
1. Open Google Search Console.
2. Add property as URL Prefix: https://ymarinfotech.vercel.app/
3. Verify ownership. If Google gives a meta tag, paste it in `index.html` where this comment exists:
   `PASTE_YOUR_SEARCH_CONSOLE_CODE_HERE`
4. Submit sitemap path: `sitemap.xml`
5. Use URL Inspection for `https://ymarinfotech.vercel.app/` and click Request Indexing.

## Searches where the site should appear first after indexing
- YMAR Infotech
- YMAR Infotech Lucknow
- ymarinfotech
- ymarinfotech.vercel.app

## Generic searches that may take more time/backlinks
- IT company in Lucknow
- software company Lucknow
- website development company Lucknow
- CRM ERP software company Lucknow
- WhatsApp automation company India

## Future .com migration
When you buy a custom domain, for example `ymarinfotech.com`:
1. Add the domain in Vercel.
2. Update all URLs in `index.html`, `robots.txt`, and `sitemap.xml` from `https://ymarinfotech.vercel.app/` to your new domain.
3. Deploy the same website on the new domain.
4. Add a 301 permanent redirect from `ymarinfotech.vercel.app` to the new `.com` domain.
5. Verify both domains in Google Search Console.
6. Use Google Search Console Change of Address tool after redirects are working.

Do not delete the old Vercel URL immediately after migration. Keep redirect active for several months.
