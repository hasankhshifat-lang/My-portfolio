# SEO + GEO setup: hasankhshifat.com (2026-12-16)

## What was wrong (live site, before)
- About, Services, Projects and Contact all had `<link rel="canonical" href="https://hasankhshifat.com/">`, so Google
  treated them as duplicates of the homepage and would not index them on their own.
- All five pages had the homepage's meta description, Open Graph tags and schema; sub-pages had no `<h1>`.
- No `robots.txt`, `sitemap.xml` or `llms.txt`: those URLs (and any typo URL) returned the homepage with status 200
  (soft 404s), because the site had no `404.html`.
- Internal links went to `about.html` etc., which Cloudflare 308-redirects to `/about` (an extra hop on every link).
- Schema was a bare Person with an empty `sameAs`; the site's own name variants ("KH Shifat" vs the domain's
  "Hasan KH Shifat") were never connected.
- The `portfolio-dzy.pages.dev` copy was indexable as duplicate content.

## What is in place now
- Per page: unique title, meta description, canonical (clean URL), Open Graph/Twitter tags, one `<h1>`, static nav
  links, breadcrumb schema. Pages keep only their own sections in the HTML, so crawlers that don't run JavaScript
  (GPTBot, ClaudeBot, PerplexityBot and others) see the real page and not the homepage.
- JSON-LD graph on every page: `WebSite`, `Person` (KH Shifat, alternateName Hasan KH Shifat), `ProfessionalService`
  with the 8 services; plus `FAQPage` (Services), `ItemList` of projects (Projects), `AboutPage`, `ContactPage`.
- `robots.txt` (everyone allowed, AI crawlers included) + `sitemap.xml` (with image entries).
- `llms.txt`: plain-text summary of who KH Shifat is, services, process, pages and projects, for AI assistants.
- `404.html` (real 404 status, noindex), `favicon.svg`, `_headers` (noindex on pages.dev, 7-day asset cache).
- About page text names "Hasan KH Shifat (KH Shifat)" once, so search engines and AI tie the domain to the person.
- Bridal project image on the homepage: 886 KB PNG -> 43 KB WebP.
- Visual design unchanged (checked side by side with the live site at 1280 px).

## Owner to-dos (can't be done from code)
1. Google Search Console: add the domain property `hasankhshifat.com` (DNS TXT record in Cloudflare), submit
   `https://hasankhshifat.com/sitemap.xml`, then use URL Inspection -> Request indexing for /, /services, /projects,
   /about, /contact.
2. Bing Webmaster Tools: import from Search Console and submit the sitemap. Bing feeds ChatGPT search and Copilot.
3. Social profiles: in `src/script.js` the `instagram`, `facebook`, `linkedin` and `email` fields are still
   `YOUR_...` placeholders, so the social icons link to `#`. Send the real profile URLs; they then go into the icons and
   the Person schema `sameAs` (the main way Google and AI engines confirm who a person is).
4. Use the same one-line description everywhere (LinkedIn headline, Upwork, Fiverr, GitHub, Facebook):
   "KH Shifat (Hasan KH Shifat), AI expert and web designer in Singapore: AI-powered websites and AI voice
   assistants for small businesses." Consistent wording across sites is what AI assistants repeat.
5. Earn mentions: link the portfolio from every client site footer you built ("Website by KH Shifat"), directory
   profiles (Clutch, GoodFirms, DesignRush) and real client reviews (Google Business Profile if you serve walk-in
   clients in Singapore).
6. Monthly: ask ChatGPT, Perplexity and Google "who is KH Shifat", "Hasan KH Shifat web designer",
   "AI web designer Singapore" (3 runs each) and note whether the site is cited.
