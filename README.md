# Hemisphere Legal Support

Marketing site + Insights blog for **Hemisphere Legal Support** — a managed network for cross-border legal support across Latin America. One accountable provider for service of process, apostilles, translations, company formation, and arbitration support. **Ecuador is the first live operational market and regional headquarters**; other markets are scaffolded as Launching / Coming soon.

Plain static HTML on GitHub Pages — no build step — matching the same deployment pattern as the firm's other sites (recaldelaw.com, autowarrantylawyer.com, investorclaimscounsel.com).

> **Positioning guardrails (keep all copy on-message):** Hemisphere is **not a law firm** and does **not give legal advice**; it is **not a marketplace, directory, or referral service**. The client contracts one accountable provider and never selects or supervises the underlying local specialists. Every page with procedural information carries the "general information, not legal advice" disclaimer.

## Structure

```
/index.html            Homepage (self-contained: all CSS inline)
/blog.css              Shared styles for the Insights index, posts + country pages
/insights/index.html   Blog index (newest-first; hand-maintained)
/<post-slug>/index.html  One folder per post (30 posts)
/<country>/index.html  Country landing pages: ecuador, mexico, colombia, argentina,
                       chile, peru, uruguay, venezuela (linked from Markets section)
/favicon.svg  /robots.txt  /sitemap.xml  /404.html  /CNAME
```

**Country pages** share `/blog.css` (country-page styles live at the bottom of it). The homepage Markets section links to each via clickable cards plus a "go to your country" dropdown. Statuses (Live / Launching / Coming soon) are placeholders — Ecuador is Live + regional HQ. To add/adjust a country, edit the card in `index.html`, the page under `/<country>/`, the chooser `<option>`, and `sitemap.xml`.

The homepage is intentionally one self-contained file (CSS in a `<style>` block) because it's proven and easy to ship. Blog pages share `/blog.css`, which re-declares the same design tokens so the blog stays visually consistent with the homepage.

## Run locally

No tooling required. Either open `index.html` directly, or serve the folder so absolute (`/...`) links resolve:

```bash
cd hemispherelegalsupport.com
python3 -m http.server 8000   # then visit http://localhost:8000
```

Use a server (not `file://`) for accurate testing, since internal links and the `/blog.css` reference are root-absolute.

## Add a blog post

1. Create a folder named with the URL slug: `/<slug>/index.html`.
2. Copy an existing post (e.g. `service-of-process-and-evidence-in-ecuador/index.html`) and change only:
   - `<title>`, meta description, `og:*`, and `<link rel="canonical">` (use the new slug).
   - Both **JSON-LD** blocks: `Article` (headline, description, `datePublished`, `articleSection`, `mainEntityOfPage`) and `BreadcrumbList` (position-3 name + URLs).
   - The breadcrumb/`crumb` market label, the two `article-tags` chips (category + market), the `<h1>`, and the `article-meta` line (date · market · reading time).
   - The `article-body` content and the `article-cta` heading/paragraph.
   - The `post-nav` "next" link.
3. Add the post to **three** places:
   - `/insights/index.html` — add a `.blog-entry` card (keep newest-first order).
   - `/sitemap.xml` — add a `<url>` entry.
   - Optionally the homepage Insights teaser (see below).
4. Keep the disclaimer box wording unchanged at the bottom of every post.

**Post categories/markets in use:** Service of Process · Service & Evidence · Letters Rogatory · Document Authentication · Certified Translations · Powers of Attorney · Company Formation · Registry Searches · Arbitration Support · markets: Ecuador / Mexico / Regional.

### Homepage Insights teaser
The homepage `#insights` section shows **3 hand-curated cards** (currently the two Ecuador flagship posts + the Mexico service post) rather than auto-pulling the 3 newest — there's no build step to do that automatically. If you add a post that should be featured, edit the three `<article class="insight">` blocks in `index.html`.

## Deploy (GitHub Pages)

Same flow as the other sites:

1. Create a GitHub repo (e.g. `hemispherelegalsupport.com`) and push this folder to `main`.
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main` / root.
3. `CNAME` already contains `hemispherelegalsupport.com`; point the domain's DNS at GitHub Pages and the custom domain resolves. (No GitHub Actions workflow needed — Pages serves the static files directly.)

## TODO before launch

1. **Brand name** — "Hemisphere Legal Support" is a working name. Clear it for **trademark + domain availability** before committing (also appears as the product name *HemisphereDesk*). If renamed, find/replace across all files + rename the folder/CNAME.
2. **Domain & DNS** — confirm `hemispherelegalsupport.com` (or the final domain), register it, set DNS for GitHub Pages, and update `CNAME` + every absolute URL (canonical/OG/sitemap/robots/JSON-LD).
3. **Contact details** — phone is the placeholder `+1 (305) 000-0000`; email is `orders@hemispherelegalsupport.com`; LinkedIn is `#`. Replace with real values.
4. **Order form (Formspree)** — `#orderForm` in `index.html` posts to Formspree via AJAX. To go live: create a form at [formspree.io](https://formspree.io/), set its email to your inbox, and replace `YOUR_FORM_ID` in the form's `action="https://formspree.io/f/YOUR_FORM_ID"` with the real ID. **Until that ID is set the form runs in demo mode** (shows the success state without sending). Notes: the form collects the attorney's **email** (Formspree uses it as reply-to) and generates an `HLS-2026-#####` reference sent with each submission; **file uploads require a paid Formspree plan** (free-plan submissions still work, just without attachments — confirm your plan before relying on the upload field). On a send failure the form shows a "email us directly" fallback.
5. **Market statuses** — currently Ecuador = Live (Regional HQ); Mexico/Colombia = Launching; Peru/Chile/Panama = Coming soon. Set the real statuses.
6. **Stats** — the dark stats band and the "6 markets / 24h / 3 languages / 1 contact" figures are placeholders; replace with real numbers.
7. **Legal review** — the 30 Insights posts and the 8 country pages are accurate as general guidance (convention/apostille facts cross-checked against the HCCH status table) but should get a **local-counsel review** per country before relying on them, and `publishDate`s confirmed. Each carries the not-legal-advice disclaimer.
8. **`og-image.png`** — referenced in meta tags but not yet created. Add a 1200×630 share image at the site root.
9. **Español site** — top-bar "Español →" and the footer note are placeholders for a future Spanish-language site for local firms (no destination yet).
10. **Analytics** — none installed. Add Plausible or GA4 + a privacy note if required.

## Content notes

- 30 posts: 10 original seed posts plus 20 per-country procedural guides (service of process, apostilles, company formation, powers of attorney) across Mexico, Colombia, Argentina, Chile, Peru, Uruguay, Venezuela, and Ecuador. Ecuador-weighted overall, reflecting it as the first operational market.
- Removed from the original mockup per the brief: testimonials, the "Who We Support" client grid, and the named-firm logo strip (replaced with a neutral capability strip — no company names). The portal mockup uses a generic "Client workspace" label, not a real client.
