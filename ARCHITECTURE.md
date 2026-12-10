# All Clean Home — architecture notes

These notes describe the real site as of December 2026. They are derived from the private codebase; nothing here is aspirational. Items still on the SEO backlog are called out as unbuilt.

## 1. System overview

allcleanhome.com is a single Astro project with static output. There is no server runtime: every route is rendered to HTML at build time and served from Vercel's CDN. The only request-time dependencies are third-party services the browser talks to directly.

```mermaid
flowchart LR
    subgraph Repo["Astro 6 project"]
        L[Layout.astro<br/>head, SEO, JSON-LD, GA4, header + footer]
        P[Pages<br/>index, about-us, our-services,<br/>testimonials, get-an-estimate,<br/>thank-you, 404]
        C[Components<br/>Header, Footer]
        CSS[global.css<br/>Tailwind v4 @theme + custom CSS]
        JS[site.ts<br/>vanilla client behaviour]
        A[public/<br/>images, logos, favicons,<br/>robots.txt, manifest]
    end

    B[astro build] --> V[Vercel CDN<br/>www.allcleanhome.com]
    Repo --> B

    V --> U[Visitor browser]
    U -->|POST estimate form| F[Formspree]
    U -->|gtag.js after load| GA[Google Analytics 4]
    V --> SE[Search engines and AI crawlers<br/>sitemap, robots.txt, JSON-LD]
```

## 2. Pages and routing

| Route | Purpose | Notes |
|---|---|---|
| `/` | Home: hero, about split, services grid, "why us", how it works, reviews, service areas, FAQ, CTA | `FAQPage` JSON-LD; animated stats bar; hero particles; parallax photo grid |
| `/about-us/` | Meet the owner, differentiators, products used, guarantee | |
| `/our-services/` | Full checklists for regular, spring and move-in/out cleaning plus add-ons | |
| `/testimonials/` | All real customer reviews | |
| `/get-an-estimate/` | Estimate request form and contact details | Form posts to Formspree |
| `/thank-you/` | Post-submission confirmation | `noindex`, excluded from sitemap |
| `/404` | Custom not-found page | `noindex` |

Astro is configured with `trailingSlash: 'always'` so every canonical URL ends in a slash. `vercel.json` adds 301 redirects for the previous site's `/book-now` and `/contact-us` paths (with and without slashes) to `/get-an-estimate/`.

## 3. Layout and head

`Layout.astro` wraps every page and takes `title`, `description`, an optional `ogImage`, `noindex`, `activePage` (for nav highlighting) and optional hero preload hints. It emits, in order:

1. Favicons, Apple touch icon and the web manifest.
2. **GA4 bootstrap** as an inline script that defines `gtag` immediately but only appends `gtag.js` after the window `load` event (or on the next tick if the document is already complete). Events queued before the script arrives are replayed by the data layer. Since December 2026 the tag is emitted only on Vercel's production deployment, so preview deploys, local builds and test runs never count a visit.
3. **SEO meta**: title, description, canonical (built from `Astro.site` + pathname), conditional `robots: noindex, nofollow`, Open Graph (`website` type, `en_US`, site name), Twitter `summary_large_image`, and `geo.region` / `geo.placename` for Charlotte, NC.
4. Optional `<link rel="preload" as="image" imagesrcset=… fetchpriority="high">` for the hero on pages that pass it.
5. **`LocalBusiness` JSON-LD** with `@id`, name, description, URL, telephone, email, image, logo, price range, postal address, geo coordinates, Monday–Saturday opening hours, `areaServed` (Charlotte), `sameAs` profiles (Facebook, Yelp, Google, BBB) and an `OfferCatalog` of five services (house cleaning, recurring, move in / move out, one-time deep clean, spring cleaning). An `aggregateRating` is intentionally absent until the Google Business Profile is rebuilt (see §8).
6. **`WebSite` JSON-LD** with the site's name, an `alternateName` and URL, so Google can show "All Clean Home" as the site name in results.
7. Header and footer components around the page slot, then the client script.

## 4. Styling

- **Tailwind CSS v4** through the Vite plugin. `global.css` declares the brand palette inside `@theme` as `--color-a-*` tokens (green, greenDark, greenLight, mint, cream, charcoal, gray, gold), which become Tailwind utilities such as `bg-a-green`, and repeats the same values in `:root` as plain CSS variables (`--a-green`, `--a-greenDark`, `--a-greenLight`, `--a-mint`, `--a-cream`, `--a-charcoal`, `--a-gray`, `--a-gold`) for hand-written CSS.
- Hand-written CSS in the same file covers what utilities express poorly: keyframe animations, card hover states, the header's glassmorphism and dual-logo swap, form controls and the dotted background pattern.
- **Fonts** are self-hosted through Fontsource packages: Outfit for headings, display text and buttons, Inter as the default body family set in `@theme`.
- Only one of the original design concepts ("Concept A", the green and natural theme) was carried into production; the other concepts stayed in a separate design repository.

## 5. Client-side behaviour

`src/scripts/site.ts` is a single file of independent IIFEs, each guarded so it no-ops on pages without its markup:

- **Sticky header**: adds a `scrolled` class past 50px to switch from transparent-over-hero to a white glass bar; the class is forced on while the mobile menu is open.
- **Mobile menu**: toggles the drawer and swaps the hamburger/close icon.
- **Reveal on scroll**: an `IntersectionObserver` adds `visible` to `.section-fade` sections and `.stagger-child` items at 10% visibility, with an immediate pass for anything already in the viewport on load.
- **FAQ accordion**: `[data-faq]` buttons toggle their sibling panel and rotate the chevron.
- **Hero particles**: twelve randomly sized, positioned and timed bubbles appended to `#hero-particles`.
- **Animated counters**: elements in `#stats-bar` count from 0 to `data-count-to` over 1.8s with cubic ease-out, honouring `data-suffix`, `data-decimal` and `data-separator`, triggered once.
- **Parallax photo grid**: while the homepage's `.parallax-grid` is on screen, its images shift up to 12px in alternating directions as the page scrolls.
- **"How it works" line**: the connector line between the steps (`#steps-line`) is revealed once its container is 30% visible.

No framework, bundler plugin or third-party script is involved beyond what Astro emits.

## 6. Forms

The estimate form is a plain `<form method="POST">` pointed at a Formspree endpoint, with required name, email and phone, plus optional service type, frequency and a message. A short script on the page sends it with `fetch` and an `Accept: application/json` header, so the visitor stays on the site: the button reads "Sending..." while the request is out, a successful response moves the visitor to `/thank-you/`, and a failed one re-enables the button and asks them to try again or call. Formspree emails the submission to the business. `/thank-you/` is `noindex` and excluded from the sitemap so it never appears in search. There is no server code and no secret in the deploy.

## 7. Build, hosting and search plumbing

- `astro build` produces the static site; Vercel builds on every push to `main`.
- `@astrojs/sitemap` writes `sitemap-index.xml` with a filter that drops `/thank-you/`; `public/robots.txt` allows all agents and points at the sitemap.
- Domain: `www.allcleanhome.com` is primary; the apex 308-redirects to `www`.
- Google Search Console is verified (HTML file), the sitemap is submitted and indexing was requested.
- GA4 property installed in the layout as described in §3.
- **Browser tests** (added December 2026): 17 Playwright tests, each run in Chromium at desktop and phone size against `astro preview` of the built site. They load every page and check it fits the screen's width, check the business details in the structured data, walk the menu, open and close a FAQ, count the reviews, read `robots.txt` and the sitemap, check the redirects in `vercel.json`, and exercise the estimate form empty, filled in, and with the request failing. The test browser blocks every request to another host, so no estimate request is sent and analytics never sees a test visit.
- **CI** (added December 2026): a GitHub Actions workflow builds the site and runs the browser tests on every push to `main` and every pull request. It uses no secrets. Vercel still builds and deploys on its own.

## 8. Known gaps (as of December 2026)

Tracked in the private repo's SEO to-do list and not yet built:

- Re-creating the Google Business Profile (the old listing was removed) and then adding `aggregateRating` back to the schema.
- A designed 1200×630 Open Graph image; the hero photo is used for now.
- Individual service pages (for example move-in/move-out cleaning) and a blog for long-tail local searches.
- Facebook Pixel, if paid social is resumed.
