# solo-secure.com

US website for Solo Secure Technologies USA, Inc., the US business of the Solo Secure Group. Currently a holding page, hosted on GitHub Pages.

## Files

| File | Purpose |
|---|---|
| index.html | Holding page |
| privacy.html | US privacy notice |
| accessibility.html | Accessibility statement |
| assets/ | Images: hero, studio photo, logo, leadership photos, partner logos |
| fonts/ | Michroma and Inter, hosted here rather than loaded from Google |
| 404.html | Page shown for any missing address |
| og-image.jpg | Preview image when the site is shared on LinkedIn, X or messaging apps |
| solo-pro-tower-datasheet-us.pdf | Pro Tower datasheet, US version |
| solo-ultra-tower-datasheet-us.pdf | Ultra Tower datasheet, US version |
| robots.txt | Lets search engines and AI crawlers read the site, and points to the sitemap |
| sitemap.xml | List of pages for Google and Bing |
| llms.txt | Plain summary of the US business for AI assistants |
| site.webmanifest | App name and icons for phones |
| favicon.ico, favicon.svg, apple-touch-icon.png, icon-192.png | Browser and phone icons |
| .well-known/security.txt | Where to report a security issue |
| CNAME | Tells GitHub Pages to serve the site at www.solo-secure.com |
| .nojekyll | Lets GitHub Pages publish the .well-known folder |
| 615cf428190b83ba47e988e47b92e185.txt | IndexNow key, so Bing can be told about changes straight away |

## After each update

1. Change the lastmod date in sitemap.xml for anything that changed.
2. Tell Bing and other IndexNow engines:
   https://www.bing.com/indexnow?url=https://www.solo-secure.com/&key=615cf428190b83ba47e988e47b92e185
3. In Google Search Console, use URL inspection on the changed page and click Request indexing.
