# OdishaTech – Static Website

A mobile-first, single-page website for **OdishaTech**, built using semantic HTML, CSS, and vanilla JavaScript. The website provides digital solutions and website development services for businesses, startups, and professionals.

The project uses no frontend framework or build process. It can run directly in a browser or through VS Code Live Server.

**Website:** https://odishatech.in/

## 1. Open the Website

1. Open the project folder in VS Code.
2. Open `index.html`.
3. Run it using VS Code Live Server or another static file server.

No package installation is required for the website itself.

## 2. Project Structure

- `index.html` – Main website markup, SEO metadata, contact form, and website sections.
- `css/style.css` – Responsive layouts, styling, animations, and visual components.
- `js/script.js` – Navigation, mobile menu, animations, customer reviews, modal behavior, and form interactions.
- `assets/images/` – Website logo, hero visuals, service images, industry images, and other graphics.
- `google-apps-script/Code.gs` – Google Apps Script backend for customer reviews.
- `CNAME` – Custom domain configuration for odishatech.in.
- `robots.txt` – Search engine crawling instructions.
- `sitemap.xml` – Sitemap containing the website's main and location pages.
- `website-development-puri/index.html` – Location-specific website development page for Puri.
- `website-development-bhubaneswar/index.html` – Location-specific website development page for Bhubaneswar.
- `README.md` – Project documentation and SEO implementation notes.

## 3. Main Website Features

- Responsive design for desktop, tablet, and mobile.
- Modern white-and-blue visual design.
- Website development service sections.
- Industry-specific website examples.
- Pricing and project enquiry sections.
- WhatsApp and email contact options.
- EmailJS-powered contact form.
- Customer review section connected to Google Apps Script.
- Customer review submission and approval workflow.
- Search engine optimization setup.
- Dedicated location pages for Puri and Bhubaneswar.

## 4. Contact Form – EmailJS

The contact form uses EmailJS to send project enquiries directly to the OdishaTech support email.

### Main functionality

- Collects customer name, business name, email, phone number, website type, selected package, and project description.
- Sends enquiry details to the OdishaTech team.
- Sends an automatic acknowledgement email to customers through the linked EmailJS auto-reply template.
- Displays success and error messages.
- Does not require a custom backend server.

The customer-facing OdishaTech contact address is `odishatech.support@gmail.com`. The recipient for the enquiry template and the customer auto-reply are configured in the EmailJS dashboard; keep the enquiry recipient set to this business address and the auto-reply addressed to the submitted customer email.

### Configuration

The website uses the following EmailJS identifiers:

- Service ID
- Main enquiry Template ID
- Public Key

The customer auto-reply template is linked through EmailJS's Auto-Reply configuration. It should not be sent separately from the frontend.

**Security:** Only the EmailJS public key should be included in frontend code. Never expose private keys or account passwords.

## 5. Customer Reviews

The review section uses Google Apps Script as its backend.

### Functionality

- Loads reviews asynchronously when the section is approaching the viewport; review loading never blocks the rest of the page.
- Uses a two-minute session cache, updates it from the live endpoint, deduplicates identical records, and makes one bounded retry for transient failures or timeouts.
- Displays reviews in a responsive carousel.
- Supports a View All Reviews option.
- Stores new submissions as Pending for approval.
- Displays only Published reviews publicly.

Update the review endpoint in the website configuration if the deployment URL changes.

Google Apps Script handles review storage and retrieval. No private credentials should be included in the frontend.

The checked-in Apps Script source still has a placeholder spreadsheet ID. Replace it with the real sheet ID in the Apps Script project before deploying that source; the currently configured public review endpoint was checked and returned published review data.

## 6. SEO Implementation

SEO improvements have been added to help search engines understand OdishaTech's services and geographic coverage.

### On-page SEO

- Optimized page title and meta description.
- Canonical URL.
- Robots meta tag.
- Open Graph metadata.
- Twitter card metadata.
- Favicon and Apple touch icon.
- Image alt text.
- Internal links to location-specific pages.
- Lazy loading for selected below-the-fold images.
- Root-level favicon files and an Apple touch icon.
- Structured data using JSON-LD.

### Structured data

The homepage includes:

- Organization
- WebSite
- ProfessionalService
- OfferCatalog
- WebPage

The location pages include:

- WebPage
- BreadcrumbList
- Service

Structured data should be validated using:

- https://validator.schema.org/
- https://search.google.com/test/rich-results

### Local SEO

The website targets customers searching for website development services in Odisha.

Primary locations:

- Puri
- Bhubaneswar

Additional service areas include Cuttack and other Odisha districts, where supported by genuine service coverage.

Dedicated location pages currently available:

- https://odishatech.in/website-development-puri/
- https://odishatech.in/website-development-bhubaneswar/

New district pages should be created only when useful, unique, and accurate local content is available.

### SEO files

- `robots.txt` – Provides crawling instructions.
- `sitemap.xml` – Lists the website pages for search engine discovery.
- `assets/images/og-image.png` – Social sharing image.
- `favicon-48.png` – 48 × 48 browser favicon referenced by the site pages.
- `favicon-192.png` – High-resolution browser/app icon.
- `favicon.ico` – Multi-size 16 × 16, 32 × 32, and 48 × 48 browser icon.
- `apple-touch-icon.png` – 180 × 180 Apple device icon.

## 7. Google Search Console Setup

After deployment:

1. Verify the website in Google Search Console.
2. Submit `https://odishatech.in/sitemap.xml`.
3. Use URL Inspection to request indexing for the homepage and location pages.
4. Monitor indexing status, search queries, clicks, and impressions.
5. Fix any crawling or indexing issues reported by Google.

Submitting a sitemap or requesting indexing does not guarantee indexing or rankings.

## 8. Google Business Profile

For local visibility, OdishaTech should maintain a genuine Google Business Profile.

Recommended setup:

- Business name: OdishaTech.
- Primary category: Website designer or an appropriate available category.
- Add only genuine services and contact details.
- Set service areas accurately.
- Hide the address if operating as a service-area business without a public customer-facing location.
- Add real project images and updates.
- Request genuine customer reviews.

Do not use fake addresses, fabricated reviews, or misleading business information.

## 9. Performance Improvements

- The hero image is eager-loaded and prioritized, with a matching responsive preload; below-the-fold images use lazy loading and asynchronous decoding where appropriate.
- The promotional banner is served as responsive 480, 960, and 1280 pixel WebP images, with a JPEG fallback. The largest WebP is 116 KB versus 2.09 MB for the original PNG.
- The MSME logo uses responsive WebP sources and a 920-pixel PNG fallback (274 KB versus 1.69 MB for the original fallback).
- The hero laptop and featured service sections use `hero-laptop.webp` and `image-featured.webp` directly. The navigation uses the original transparent `odishatech-logo-transparent.png` directly; this 1.08 MB PNG is larger than the responsive WebP logo variants. The two resizable third-party avatars request 112-pixel images instead of 740-pixel images.
- The review endpoint loads independently of page rendering, uses a short session cache, and handles transient failures with a bounded retry.
- The primary content remains visible if JavaScript or `IntersectionObserver` is unavailable; animations honor `prefers-reduced-motion`.
- The workflow animation caches its layout measurements between resize, load, and font updates instead of repeatedly measuring cards during scroll. Programmatic scrolling uses the broadly supported `auto` behavior.
- Existing source images were retained; the original promotional and MSME PNGs were not deleted.

### Hosting and cache headers

The repository's `CNAME` configures the custom domain for GitHub Pages; no Netlify configuration or `_headers` file is present. The live GitHub Pages responses inspected during this audit used gzip compression and a 10-minute cache lifetime. Repository files cannot override GitHub Pages response headers, so no cache policy was added and no change to the live cache lifetime is claimed. HTML and the dynamic review endpoint should not receive immutable caching.

The user-provided Lighthouse baseline was 89 on mobile and desktop, both with `NO_LCP`. Local Lighthouse 12.8.2 runs through Edge varied: numeric mobile runs ranged from 58 to 63 (best observed FCP 3.4 s, LCP 4.6 s, TBT 520 ms, CLS 0), while the final mobile run and desktop run returned `NO_LCP`. The final image-delivery audit estimated 103 KiB of remaining savings, down from 414 KiB before the additional responsive sources. The hero and promotion images loaded and were visible in the local browser, and a simple control page produced an LCP entry, but the site's missing LCP event could not be isolated to a specific page element or script. These local runs are not a stable before/after comparison and do not establish a deployed score.

Test deployed performance using Google PageSpeed Insights at https://pagespeed.web.dev/ after publishing these changes. The PageSpeed API rate-limited direct audit requests. Physical iOS device testing is also still required.

## 10. Future SEO Roadmap

### Days 1–14
- Deploy all SEO files.
- Verify Google Search Console.
- Submit the sitemap.
- Configure HTTPS and domain redirects.
- Complete Google Business Profile setup.
- Improve image loading performance.

### Days 15–45
- Publish useful articles about website development.
- Create genuine project case studies.
- Improve internal linking.
- Collect authentic customer reviews.

Suggested blog topics:

- Website Development Cost in Odisha.
- Website vs Facebook Page for Small Businesses.
- What Should a Hotel Website Include?
- How to Choose a Website Developer in Odisha?

### Days 46–75
- Consider creating a Cuttack location page.
- Expand to additional districts when unique local content is available.
- Publish genuine business projects and case studies.

### Days 76–90
- Review Search Console performance.
- Improve pages receiving impressions but few clicks.
- Update content based on actual search queries.
- Monitor technical SEO and website performance.

## 11. Important Notes

- Website previews are illustrative concepts, not claims of completed client projects.
- Only genuine customer reviews should be displayed.
- Do not publish fabricated awards, ratings, testimonials, or business credentials.
- SEO improvements do not guarantee a specific Google ranking.
- Search engine indexing and ranking performance must be monitored over time.
- Google Fonts are an optional enhancement; system font fallbacks keep the website readable.

---

**OdishaTech**  
*Your Business. Our Digital Expertise.*

Website: https://odishatech.in/