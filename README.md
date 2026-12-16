# My-portfolio

Portfolio for Hasan KH Shifat (KH Shifat), live at https://hasankhshifat.com (Cloudflare Pages project `portfolio`).

- `src/` is the site source: five pages (Home, Services, Projects, About, Contact) plus privacy, 404,
  `robots.txt`, `sitemap.xml`, `llms.txt`, `_headers` and assets.
- Cloudflare builds from `kh-shifat-portfolio.zip` (build command unzips it into `dist`). After editing `src/`,
  rebuild the zip: `rm -f kh-shifat-portfolio.zip && (cd src && zip -qr -X ../kh-shifat-portfolio.zip . -x '.*')`.
- `SEO.md` lists the SEO/GEO setup and the owner to-dos.
