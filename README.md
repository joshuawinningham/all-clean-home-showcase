# All Clean Home — local service business website

**Live:** https://www.allcleanhome.com/
**Built and operated by:** [Joshua Winningham](https://www.joshwinningham.com)

> The source code for allcleanhome.com is private. This repository is a public showcase: a product overview, [architecture notes](ARCHITECTURE.md) derived from the real codebase, and [screenshots](screenshots/) of the live site. A code walkthrough is available on request via https://www.joshwinningham.com/#contact.

## What it is

All Clean Home is a residential house-cleaning company in Charlotte, North Carolina that I founded in 2008. This is its marketing website: seven pages that explain the service, show real customer reviews, list the neighborhoods served, and turn a visitor into an estimate request by phone or form.

The site replaced an older marketing site in 2026. It was rebuilt from static design concepts into an Astro project so every page ships as plain HTML and CSS, loads fast on a phone, and carries the structured data that local search and AI assistants use to describe a business.

## Who uses it

- **Charlotte homeowners** comparing cleaning services: they read what a visit includes, check the service area and reviews, and request a free estimate.
- **Search engines and AI assistants**: every page carries canonical URLs, Open Graph and Twitter cards, and JSON-LD for the business, the website and the homepage FAQs.
- **The business owner**: a single-location company with no franchise layer, so the site is deliberately simple to keep current.

## My role

I own the business and built the site solo: content, design system, Astro implementation, forms, structured data, analytics, hosting and DNS. I also handle the follow-up work in the SEO backlog (service pages, Google Business Profile, a designed Open Graph image).

## Key features

- **Seven static pages**: home, about, services, testimonials, get-an-estimate, thank-you (noindex) and a custom 404.
- **Estimate request form** posted to Formspree with a thank-you confirmation page, plus click-to-call on every page.
- **Local-business structured data**: `LocalBusiness` JSON-LD with address, geo coordinates, hours, service catalog and social profiles, a `WebSite` block that gives Google the site name, and `FAQPage` JSON-LD on the homepage for rich results.
- **Search hygiene**: canonical URLs, Open Graph and Twitter cards, geo meta tags, an auto-generated sitemap that excludes the thank-you page, `robots.txt`, trailing-slash consistency and 301 redirects from the old site's `/book-now/` and `/contact-us/` URLs.
- **Performance**: hero image preloaded with `fetchpriority="high"`, self-hosted Outfit and Inter fonts, WebP imagery, and GA4 loaded after the `load` event so analytics never blocks the largest contentful paint.
- **Small, dependency-free client script**: glassmorphism sticky header with dual logo swap, mobile menu, scroll-triggered section and staggered-child reveals, FAQ accordion, animated stat counters, a floating-particle hero, a parallax photo grid and a "how it works" line reveal, all in one vanilla TypeScript file.
- **Automated checks on every pull request**: GitHub Actions builds the site and runs 17 Playwright browser tests of every page, the menu, the FAQ and the estimate form at desktop and phone size.
- **Design system in CSS**: brand colors as CSS custom properties exposed through Tailwind v4's `@theme`, so utilities and hand-written CSS share one palette.

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Astro 6 (static output) |
| Styling | Tailwind CSS v4 via `@tailwindcss/vite`, `@theme` design tokens, hand-written component CSS |
| Fonts | `@fontsource/outfit` (display) and `@fontsource/inter` (body), self-hosted |
| Forms | Formspree (plain HTML form, sent with `fetch` by a short page script) |
| SEO | `@astrojs/sitemap`, JSON-LD in the layout, `robots.txt`, `vercel.json` redirects |
| Analytics | Google Analytics 4, deferred until after page load |
| Hosting | Vercel, `www` primary with the apex domain redirecting (308) |
| Testing and CI | Playwright (Chromium, desktop and phone size), GitHub Actions |

## Why it's built this way

- **Static first.** A local service site changes a few times a year and has no logged-in users. Rendering everything at build time removes servers, databases and runtime errors from the picture, and makes the site as fast as the host's CDN.
- **One layout owns the head.** Titles, descriptions, canonical URLs, social cards, geo tags and the `LocalBusiness` schema live in a single `Layout.astro`, so a page cannot ship without them and a business fact (phone, hours, address) is changed in one place.
- **Forms without a backend.** Formspree receives the estimate request and emails it; the site only needs a form and a thank-you page. That keeps the deploy free of secrets and server code.
- **Analytics after paint.** GA4's `gtag.js` is injected after the `load` event rather than in the head, which measurably improves LCP on mobile without losing sessions.
- **Redirects preserve old links.** The previous site's booking and contact URLs still appear in directories and emails, so they 301 to the estimate page instead of 404ing.
- **Keep the JavaScript boring.** The shared interactive layer is one file of small IIFEs with no framework (the estimate page adds one short submit handler), because a header toggle and a few reveal animations do not justify shipping a runtime.

## Screenshots

| | |
|---|---|
| ![Home](screenshots/01-home.png) | ![Services](screenshots/02-services.png) |
| ![Estimate form](screenshots/03-estimate-form.png) | ![About](screenshots/04-about.png) |

## Source and walkthrough

The production repository is private because it contains the business's content and configuration. I am happy to walk through the layout, the structured data and the deployment on a call: **https://www.joshwinningham.com/#contact**.
