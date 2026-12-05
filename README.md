# adrielhampton.com

Static HTML site for The Adriel Hampton Group (AHG) – *People. Insight. Technology.* Hosted on GitHub Pages (custom domain in `CNAME`).

## Structure

| Path | Page |
|---|---|
| `index.html` | Home – services, bio, testimonials, recent projects, contact |
| `about/` | Full bio of Adriel Hampton |
| `chickasaw/` | Chickasaw heritage page |
| `online-to-offline-organizing/` | O2O organizing landing page |
| `services/` | Meta lead ads, campaign websites & branding, message testing |
| `blog/` | Blog index and archived posts (2018–2023) |
| `privacy.html` | Privacy policy (noindex) |
| `images/`, `pdfs/` | Site assets – reference with absolute paths (`/images/...`) |

## Conventions

- Pure HTML/CSS/JS, no build step. Each page carries its own inline `<style>`.
- Brand: Hampton Gold `#ECB770`, teal `#36D6C3`, grey `#B7A99A`, Expensive Pleather `#504538`; Hanuman (headings) + Rubik (body).
- Tagline: **People. Insight. Technology.** – appears in the home hero, home metadata/structured data, and every page footer.
- Public title: Adriel Hampton, Principal Strategist.
- House style: Strunk and White; Oxford commas; spaced en dashes ( – ), never em dashes; rounded, self-explanatory numbers; no client names until sign-off. Archived blog post bodies are left as originally written.
- Every page has a canonical URL, favicon (the A from the AHG logo, transparent background), and Open Graph tags. Directory pages use trailing slashes (`/about/`).
- Photos: JPG, max ~1200px on the long edge. Avoid large PNGs.
- When adding or changing a page, update `sitemap.xml` (`lastmod`).
