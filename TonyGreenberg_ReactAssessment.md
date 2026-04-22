# React Developer Assessment — TonyGreenberg.manus.space
**Prepared by:** Akash Jha  
**Date:** April 22, 2026  
**Role:** MERN Stack / React Developer

---

## Site Overview

The website is Tony Greenberg's personal thought leadership platform, built on **Manuscript.com** (a hosted CMS). It hosts 109 essays, assessment tools, a coffee-ranking engine (BrewSoul), and a curated builder network. Assets are served via **CloudFront CDN** and `files.manuscdn.com`. Third-party integrations include Twitter/X, LinkedIn, and Cloudflare email protection.

The core issue: the site is **locked inside a proprietary CMS**, which limits performance tuning, custom integrations, and scalability. Moving to a React-based stack unlocks full ownership.

---

## 1. Key Improvements

### #1 — Migrate from Manuscript.com to a Headless CMS + Next.js
The biggest constraint is the platform itself. Manuscript.com controls rendering, routing, caching, and integrations. A **Next.js (App Router) + Headless CMS** (e.g., Sanity.io or Contentful) setup would:
- Give full control over performance (SSG/ISR for essay pages)
- Allow custom React components (BrewSoul, Assessments)
- Enable proper SEO with structured metadata per essay
- Remove the `.manus.space` subdomain dependency

### #2 — Essay Archive Performance (109 cards with thumbnails)
Currently, all 109 essay cards likely load on initial render. This directly hurts **LCP (Largest Contentful Paint)** and **TTI (Time to Interactive)**. Fix: virtualized list rendering + lazy-loaded images using `react-intersection-observer`.

### #3 — Assessment & BrewSoul as Standalone React Components
The assessment tools (`/find-my/*` routes) and BrewSoul quiz appear to be CMS-embedded widgets. These should be purpose-built React components with:
- Proper state management (Zustand or React Context)
- Result persistence (localStorage + optional backend save)
- Shareable result URLs

### #4 — Email Capture → CRM Pipeline (Currently Broken Loop)
The "TIP ME OFF" email capture exists but has no visible automation behind it. Every subscriber is a lost opportunity without a welcome sequence and CRM tagging.

### #5 — No Search / Filtering is Client-Side Friendly
The essay archive has 109 essays across 6+ categories. A proper **instant search** (Algolia or Fuse.js for lightweight) would dramatically improve discoverability and time-on-site.

---

## 2. Technical Approach

### Refactor or Rebuild?
**Rebuild with data migration** — not a full-from-scratch rewrite, but a structured migration:

1. **Export all 109 essays** from Manuscript.com (via their export or scraping) → import into Sanity.io as structured documents
2. **Build Next.js 14+ (App Router)** with:
   - Static Generation (`generateStaticParams`) for all essay pages — blazing fast load
   - Incremental Static Regeneration (ISR) for new essays (revalidate: 3600)
   - Dynamic imports for heavy components (BrewSoul, Assessments)
3. **Component Structure:**

```
/app
  /layout.tsx          ← Shell, Nav, Footer
  /page.tsx            ← Homepage
  /essays
    /page.tsx          ← Archive with filtering
    /[slug]/page.tsx   ← Individual essay (SSG)
  /assessments
    /[type]/page.tsx   ← Assessment flows
  /brewsoul
    /page.tsx          ← Coffee ranking engine
/components
  /ui                  ← Reusable (Button, Card, Badge)
  /essays              ← EssayCard, EssayFilter, EssayGrid
  /assessments         ← QuestionFlow, ResultCard
  /brewsoul            ← BrewQuiz, RankingDisplay
/lib
  /sanity.ts           ← CMS client
  /analytics.ts        ← Event tracking
```

4. **Styling:** Tailwind CSS — utility-first, no runtime CSS overhead

---

## 3. Performance Optimization

### Specific Techniques I Would Implement:

| Technique | Where Applied | Impact |
|---|---|---|
| **SSG + ISR** | All 109 essay pages | Near-zero TTFB, SEO boost |
| **Next.js Image (`<Image>`)** | All essay thumbnails | Auto WebP, lazy load, correct sizing |
| **Dynamic Import** | BrewSoul, Assessment components | Removes heavy JS from initial bundle |
| **Route-based Code Splitting** | All routes (automatic in Next.js App Router) | Smaller per-page bundles |
| **Virtualized List** | Essay archive grid | Only renders visible cards |
| **Font Optimization** | `next/font` with `display: swap` | Eliminates layout shift |
| **Third-party Script Deferral** | Twitter/LinkedIn embeds | Prevents render blocking |
| **Cloudflare Pages CDN** | All static assets | Global edge delivery |

### Core Web Vitals Targets:
- **LCP** < 2.5s (currently likely 4–6s due to unoptimized images + CMS overhead)
- **CLS** < 0.1 (font swap + image dimensions fixed)
- **FID/INP** < 200ms (reduced JS bundle)

---

## 4. Integrations & Automation

### CRM Integration (Email Capture → HubSpot / ConvertKit)
Current "TIP ME OFF" form has no visible backend. Implementation:

```js
// api/subscribe/route.ts (Next.js API Route)
export async function POST(req: Request) {
  const { email, source } = await req.json();
  
  // 1. Save to ConvertKit / HubSpot
  await fetch('https://api.convertkit.com/v3/forms/{formId}/subscribe', {
    method: 'POST',
    body: JSON.stringify({ api_key: process.env.CK_API_KEY, email, fields: { source } })
  });

  // 2. Trigger welcome email sequence (automated in ConvertKit)
  // 3. Slack notification to Tony for high-intent signups
  
  return Response.json({ success: true });
}
```

### API Integrations I Would Build:
1. **Essay analytics API** — track most-read, shares, time-on-page → feed into homepage "Most Read" dynamically
2. **Assessment result API** — store results with a unique ID, enable shareable links (`/results/abc123`)
3. **BrewSoul scoring API** — stateless scoring function, cacheable at edge
4. **Contact/Engage form** → HubSpot deal creation + email notification

### Automation Workflows:
- **New essay published** → auto-tweet + LinkedIn post (via Zapier or n8n)
- **Assessment completed** → personalized follow-up email based on result type
- **Weekly digest** → top essays of the week auto-emailed to subscribers

---

## 5. Deployment & Infrastructure

### Stack:
- **Hosting:** Vercel (best-in-class Next.js hosting, zero-config CI/CD)
- **CMS:** Sanity.io (real-time collaborative editing, GROQ queries, CDN-delivered content)
- **CDN:** Vercel Edge Network + Cloudflare for DNS/DDoS protection
- **Database (if needed):** PlanetScale (serverless MySQL) or Supabase for assessment results

### Deployment Pipeline:
```
GitHub (main branch)
  → Vercel Preview Deploy (every PR — shareable preview URL)
  → Vercel Production Deploy (merge to main — zero downtime)
  → Sanity webhook triggers ISR revalidation on content publish
```

### Domain & Environment Variables:
- Custom domain (`tonygreenberg.com`) configured via Vercel DNS or CNAME to Cloudflare
- Environment variables managed in Vercel dashboard (never in `.env` committed to repo):
  - `NEXT_PUBLIC_SANITY_PROJECT_ID`
  - `SANITY_API_TOKEN`
  - `CK_API_KEY` (ConvertKit)
  - `HUBSPOT_API_KEY`
  - `NEXT_PUBLIC_GA_ID`

---

## 6. Security & Maintenance

### Security Practices I Would Implement:

1. **Environment variable hygiene** — all secrets in Vercel env, never hardcoded
2. **API route rate limiting** — `upstash/ratelimit` on subscribe and form endpoints to prevent spam
3. **Input validation** — `zod` schema validation on all API inputs
4. **CORS policy** — restrict API routes to own domain only
5. **Content Security Policy headers** — via `next.config.js` headers to prevent XSS
6. **Cloudflare WAF** — in front of domain for DDoS protection and bot filtering
7. **Dependency audits** — `npm audit` in CI pipeline, Dependabot for auto-PRs

```js
// next.config.js — Security headers
headers: [
  { key: 'X-Frame-Options', value: 'DENY' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'Permissions-Policy', value: 'camera=(), microphone=()' }
]
```

### Ongoing Maintenance:
- **Vercel Analytics** for real-time performance monitoring
- **Sentry** for error tracking (free tier covers this scale)
- **Monthly dependency updates** via Dependabot PRs
- **Sanity Studio** gives Tony full CMS control — no dev needed for content changes
- **Uptime monitoring** via Better Uptime (free tier, email alerts)

---

## 7. Ownership Mindset — First 7 Days

| Day | Action |
|---|---|
| **Day 1** | Audit the live site: Lighthouse scores, Core Web Vitals, broken links, form functionality. Document baseline metrics. |
| **Day 2** | Set up the new stack: Next.js 14 + Sanity.io + Vercel. Get a working homepage deployed to a preview URL. |
| **Day 3** | Migrate essay content from Manuscript.com → Sanity. Write migration script to preserve slugs, metadata, categories. |
| **Day 4** | Build essay archive page with filtering and lazy loading. Verify all 109 essays render correctly with SSG. |
| **Day 5** | Wire up email capture form to ConvertKit. Test end-to-end: form submit → CRM tag → welcome email. |
| **Day 6** | Rebuild BrewSoul and one Assessment as proper React components. Test on mobile and desktop. |
| **Day 7** | Go live: switch DNS, verify redirects from old URLs, run Lighthouse audit on new site, share performance delta with Tony. |

**Goal by end of Day 7:** New site live with measurably better Lighthouse scores, all content migrated, and email capture working end-to-end.

---

## Summary

The site has strong content and a clear audience — the platform is the bottleneck. Moving to **Next.js + Sanity + Vercel** gives Tony full ownership, removes the CMS tax on performance, and makes every feature (assessments, BrewSoul, email capture) a first-class React component that can be iterated on independently. The migration is low-risk because all content is preserved and the new stack is purpose-built for exactly this kind of content-heavy personal brand site.

---

*Available to discuss any part of this in detail. Happy to show code samples, a working prototype, or a live Lighthouse comparison if useful.*
