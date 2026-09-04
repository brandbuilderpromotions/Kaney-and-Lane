# Kaney & Lane LLC — Website Recreation & Upgrade Plan (Lovable)

**Prepared:** September 4, 2026
**Client:** Kaney & Lane LLC, 1415 Mayson St NE, Atlanta, GA 30324
**Current site:** https://kaneyandlane.com (WordPress)
**Target platform:** Lovable (React + Vite + Tailwind + shadcn/ui, Supabase backend)
**Lovable workspace:** "Dustin's Lovable"

---

## 1. Executive summary

Kaney & Lane is a veteran-owned, family-run commercial exterior maintenance company that has served Atlanta since 2002. It has a strong offline reputation (BBB A+, PWNA and NAPSA memberships, owner handles every quote) but the website is a dated WordPress build with query-string URLs, thin service pages, no lead-capture beyond a phone number, and no proof elements (reviews, certifications, before/after work).

The plan is to rebuild the site in Lovable as a fast, mobile-first, lead-generation site for commercial property decision makers (property managers, HOA boards, retail/office facility managers, general contractors), with:

- A clear "Get a Free Quote" funnel with a real form that saves leads to a database and emails the owner.
- One dedicated, SEO-optimized page per service (six pages instead of three).
- Trust and proof: certifications, veteran-owned badge, reviews, before/after gallery, client logos.
- A modern careers page with an online application.
- Clean URLs, structured data, and 301-equivalent handling for the old `?page_id=` links.

Estimated build effort: 3 phases over roughly 2 to 3 weeks of part-time work in Lovable, plus client content collection.

---

## 2. How this audit was done (and what still needs a manual check)

The live domain could not be loaded from the environment used for this review (network policy blocked kaneyandlane.com, Yelp, BBB, LinkedIn, and the Wayback Machine). The audit below is reconstructed from search-engine index data for the site and from third-party directory listings (BBB, Yelp, PWNA, NAPSA, ZoomInfo, D&B, Birdeye, Indeed, The Blue Book).

**Before build starts, do a 15-minute manual pass on the live site and capture:**

1. Full-page screenshots of every page at desktop and mobile widths.
2. The logo file (SVG or high-res PNG) and any brand colors used.
3. All existing photos (download originals from the WordPress media library if there is admin access).
4. The exact copy on each page (copy/paste into a doc so nothing is lost).
5. Whether there is an existing contact form, and where submissions currently go.
6. Google Analytics / Search Console access, and the Google Business Profile owner login.

---

## 3. Current site audit

### 3.1 Business facts (verified across multiple listings)

| Item | Value |
|---|---|
| Legal name | Kaney & Lane, LLC |
| Address | 1415 Mayson St NE, Atlanta, GA 30324 (Buckhead / Downtown area) |
| Primary phone | (404) 892-8246 |
| Secondary phone (appears on Yelp) | (404) 408-3731 — confirm which one should be public |
| Founded | 2002 |
| Ownership | Veteran-owned, family business. Principals listed: Robert "Bob" Kaney, Mac Copeland |
| BBB | A+ rating, not accredited, file opened 2018 |
| Memberships | PWNA (Power Washers of North America), NAPSA (North American Power Sweeping Association) |
| Reviews | Birdeye shows 9 reviews; Yelp listing exists (two duplicate Yelp pages, should be merged) |
| Hiring | Indeed company page exists; site has a "Join Our Team" page |

### 3.2 Page inventory of the current WordPress site

| Page | URL | Notes |
|---|---|---|
| Home | `/` | Title: "Kaney & Lane LLC – Parking Lot Cleaning & Pressure Washing Company, Street Sweeper & Cleaner Atlanta GA Kaney & Lane LLC" (keyword-stuffed, brand name repeated) |
| Power Washing | `/?page_id=101` | Short service blurb |
| Parking Lot Striping | `/?page_id=102` | "Our striping skills allow us to lay out the entire parking lot surface for new and old lots alike" |
| Sweeping / Porter Services | `/?page_id=104` | "Our sweeping/porter service focuses on your property's exteriors, using the right tools to sweep clean and take care of the debris" |
| Join Our Team | `/?page_id=15` | "Join the Kaney & Lane Team" — competitive pay, flexible hours, career growth |
| Unknown | `/?page_id=25` | Indexed with the home page title; likely About or Contact. Verify manually |

Services mentioned in copy but with **no dedicated page**: graffiti removal, painting, parking lot maintenance / ongoing maintenance programs.

### 3.3 Existing messaging worth keeping

These phrases already appear on the site or in its listings and should carry over (edited for clarity):

- "Serving Atlanta since 2002"
- "Veteran owned family business"
- "The owner personally handles every quote"
- "Free quotes and fast response times" / "We return calls within two business days"
- "Fast response times, quality work, and competitive prices"
- "Atlanta's trusted parking lot cleaning experts"

### 3.4 Problems with the current site

**Technical / SEO**
- WordPress "plain" permalinks (`?page_id=101`). Google indexes these poorly and they carry no keywords.
- Title tags are stuffed and repetitive; no evidence of meta descriptions or structured data.
- No dedicated pages for graffiti removal, painting, or maintenance programs, so those searches have nothing to rank.
- No service-area pages (Buckhead, Midtown, Sandy Springs, Marietta, etc.).
- Likely slow and not mobile-optimized (typical of older WordPress themes; confirm with PageSpeed).

**Conversion**
- Phone number is the only real call to action. No quote form, no click-to-call sticky bar on mobile, no email capture.
- No proof: no reviews shown, no certification badges, no before/after photos, no client list.
- "Join Our Team" has no application form.

**Brand**
- Generic small-business template look. Does not communicate the 20+ year track record or the veteran-owned story.
- Two phone numbers and two Yelp listings create inconsistency in NAP (name, address, phone) data, which hurts local SEO.

---

## 4. Goals for the new site

1. **Generate qualified commercial leads.** Primary KPI: quote requests per month (form + tracked calls).
2. **Rank for Atlanta commercial exterior maintenance searches.** Target terms: parking lot sweeping Atlanta, commercial pressure washing Atlanta, parking lot striping Atlanta, graffiti removal Atlanta, parking lot maintenance Atlanta, porter service Atlanta.
3. **Look like the established company it is.** Trust signals above the fold.
4. **Make hiring easier.** Online application with resume upload.
5. **Be easy for the owner to update.** Lovable's chat editing plus a simple Supabase-backed leads table, no WordPress plugins to maintain.

---

## 5. Target site architecture

### 5.1 Sitemap

```
/                          Home
/services                  Services overview
/services/parking-lot-sweeping      (existing: Sweeping / Porter)
/services/pressure-washing          (existing: Power Washing)
/services/parking-lot-striping      (existing)
/services/graffiti-removal          (new)
/services/painting                  (new; curb, bollard, exterior touch-up — confirm scope with owner)
/services/maintenance-programs      (new; recurring sweeping + washing contracts)
/about                     Story, veteran-owned, team, memberships
/projects                  Before/after gallery (filterable by service)
/reviews                   Testimonials, BBB, Google/Yelp links
/service-areas             Atlanta metro coverage + optional city pages
/careers                   Join Our Team + application form (existing: ?page_id=15)
/quote                     Free quote request form (also embedded on every page)
/contact                   Phone, address, map, hours
/privacy                   Privacy policy (needed once a form collects data)
```

Optional later: `/blog` for seasonal content (pollen season washing, winter salt cleanup, ADA striping compliance).

### 5.2 Tech stack in Lovable

| Layer | Choice | Why |
|---|---|---|
| Frontend | React + Vite + TypeScript + Tailwind + shadcn/ui | Lovable default; fast, responsive, accessible components |
| Routing | React Router | Clean URLs; add a catch-all that maps old `?page_id=` links to new routes (see §9) |
| Backend | Supabase via Lovable Cloud | Store quote requests and job applications; file storage for resumes and gallery images |
| Email | Resend (Lovable integration) via an edge function | Notify owner on every quote request and application; auto-reply to the prospect |
| Forms | react-hook-form + zod | Validation, spam honeypot, optional Cloudflare Turnstile |
| SEO | react-helmet-async per page, JSON-LD `LocalBusiness` + `Service` schema, generated `sitemap.xml`, `robots.txt` | Lovable supports static public files |
| Analytics | Google Analytics 4 + call-tracking number (CallRail or Google call conversion) | Measure form and call leads |
| Maps | Google Maps embed on Contact | No API key needed for basic embed |
| Hosting | Lovable hosting with custom domain kaneyandlane.com | Built-in SSL, CDN |

### 5.3 Data model (Supabase)

```
quote_requests
  id, created_at, name, company, email, phone, property_type,
  services (text[]), property_address, lot_size_estimate, frequency
  (one-time | weekly | monthly | quarterly), message, source_page,
  utm_source, utm_medium, utm_campaign, status (new|contacted|quoted|won|lost)

job_applications
  id, created_at, name, email, phone, position, experience_years,
  has_drivers_license (bool), availability, resume_path (storage), message

projects
  id, title, service, location, before_image_path, after_image_path,
  description, featured (bool), sort_order

testimonials
  id, author, company, quote, rating, source (google|yelp|bbb|direct), featured
```

Row-level security: public can `insert` into `quote_requests` and `job_applications` only; only an authenticated admin can `select`. `projects` and `testimonials` are public `select`, admin write.

Optional admin: a simple `/admin` route behind Supabase Auth (single owner login) to view leads and mark status. If that is too much for phase 1, Resend email notifications alone are enough and the owner can read leads in the Lovable/Supabase table view.

---

## 6. Page-by-page specification

### Home
1. **Hero**: bold headline + subhead + two CTAs.
   - H1 draft: "Atlanta's Commercial Parking Lot & Exterior Cleaning Experts Since 2002"
   - Sub: "Sweeping, pressure washing, striping, and graffiti removal for property managers who need it done right the first time. Veteran-owned. Owner-quoted. Free estimates."
   - CTAs: "Get a Free Quote" (primary, scrolls/links to form) and "Call (404) 892-8246" (secondary, `tel:` link).
   - Background: real photo of a Kaney & Lane sweeper truck or crew on an Atlanta lot (not stock).
2. **Trust bar**: "Since 2002" · "Veteran-Owned" · "BBB A+ Rating" · "PWNA & NAPSA Member" · "Fully Insured" (confirm insurance wording).
3. **Services grid**: six cards linking to each service page, icon + one-line benefit.
4. **Why Kaney & Lane**: three columns — Owner handles every quote; Response within two business days; 20+ years on Atlanta lots.
5. **Before/after slider**: 3 featured projects.
6. **Who we serve**: Retail centers, office parks, HOAs & apartments, industrial, restaurants, municipal/GC partners.
7. **Reviews**: 3 featured testimonials + link to Google / Yelp / BBB.
8. **Service area map** with metro Atlanta highlighted.
9. **Quote form** (short version: name, phone, email, service, message).
10. **Footer**: NAP, hours, service list, memberships, social links, privacy.

### Service pages (same template, six times)
- H1 with service + "Atlanta" (e.g., "Commercial Parking Lot Sweeping in Atlanta, GA").
- Intro paragraph (problem → outcome).
- "What's included" checklist.
- "Best for" property types.
- Process (3–4 steps: Quote → Schedule → Service → Report/photos).
- Before/after images for that service.
- FAQ accordion (4–6 questions; also emitted as FAQ schema).
- Related services.
- Quote CTA block.

Suggested content per page:

| Page | Key points to cover |
|---|---|
| Parking Lot Sweeping / Porter | Scheduled sweeping (nightly/weekly/monthly), litter pickup, porter service, debris haul-off, dumpster pad cleanup, storm-drain clearing, NAPSA membership |
| Pressure Washing | Sidewalks, building exteriors, drive-thrus, dumpster pads, gum removal, hot-water washing, environmental water recovery (confirm), PWNA membership |
| Parking Lot Striping | New layout and re-striping, ADA-compliant spaces and signage, fire lanes, stencils, curb painting, arrows, sealcoating referral (confirm) |
| Graffiti Removal | Fast response, surface-safe methods (brick, stucco, glass, metal), anti-graffiti coatings (confirm) |
| Painting | Curbs, bollards, wheel stops, handrails, exterior touch-ups (confirm scope) |
| Maintenance Programs | Bundled recurring plans, one invoice, one point of contact, seasonal schedule |

### About
- Story: founded 2002, veteran-owned, family business, Atlanta roots.
- Owner photo and short bio (Bob Kaney), team photo.
- Values: responsiveness, accountability, safety.
- Memberships and rating badges.
- Equipment/fleet photos.

### Projects
- Filterable grid (All / Sweeping / Washing / Striping / Graffiti).
- Each card: before/after compare slider, location, service, one-line result.

### Reviews
- Pull-quote testimonials from Birdeye/Google/Yelp (get written permission or use public reviews with attribution).
- Aggregate rating widget; "Leave a review" links.

### Service Areas
- Metro Atlanta list: Buckhead, Midtown, Downtown, Sandy Springs, Dunwoody, Marietta, Smyrna, Decatur, Alpharetta, Roswell, Kennesaw, Duluth, Norcross (confirm actual radius with owner).
- Phase 3 option: individual city landing pages.

### Careers
- Headline: "Join the Kaney & Lane Team."
- Perks: competitive pay, flexible hours, career growth (from current site) + add benefits if any.
- Open roles list (editable).
- Application form with resume upload to Supabase storage.

### Quote / Contact
- Full quote form (see data model) with multi-select services and frequency.
- Click-to-call, address, hours, Google Map embed.
- Promise line: "We return every request within two business days. Most quotes are turned around faster."

### Global elements
- Sticky header with phone + "Free Quote" button.
- Mobile sticky bottom bar: Call | Text (if applicable) | Quote.
- Announcement bar option (e.g., "Now scheduling spring pressure washing").

---

## 7. Design direction

- **Tone**: Established, dependable, commercial. Not "handyman" and not corporate-generic.
- **Palette** (confirm against the logo): deep navy (#0F2A44) primary, safety yellow/orange accent (#F5A623) for CTAs, light gray backgrounds (#F5F7FA), white cards. The yellow ties to striping and safety equipment.
- **Typography**: Heading — a strong grotesque (e.g., "Barlow Condensed" or "Oswald") for an industrial feel; Body — "Inter" or "Source Sans 3".
- **Imagery**: Real job-site photos first. Where none exist yet, use tasteful stock of commercial lots and sweeper trucks as placeholders and mark them for replacement. Add a "Veteran-Owned Business" badge graphic.
- **Components**: shadcn Card, Accordion (FAQ), Tabs (gallery filter), Form, Dialog (quick quote), Badge (certifications).
- **Accessibility**: WCAG AA contrast, visible focus states, form labels, alt text on all gallery images.
- **Performance**: WebP images, lazy loading below the fold, target Lighthouse ≥ 90 mobile.

---

## 8. Build plan in Lovable (phased, with paste-ready prompts)

Create one project in the "Dustin's Lovable" workspace. Use **plan mode** for the first message so Lovable outlines the structure before writing code. Attach the logo, brand colors, and any screenshots of the current site to the first prompt.

### Phase 1 — Foundation and core pages (days 1–4)

**Prompt 1 (project kickoff):**

> Build a marketing website for Kaney & Lane LLC, a veteran-owned commercial parking lot maintenance company in Atlanta, GA, founded in 2002. Services: parking lot sweeping & porter service, commercial pressure washing, parking lot striping, graffiti removal, painting, and recurring maintenance programs. Audience: property managers, HOA boards, retail and office facility managers, general contractors.
>
> Stack: React + Vite + TypeScript + Tailwind + shadcn/ui with React Router. Mobile-first, fast, accessible.
>
> Pages and routes: `/` home, `/services`, `/services/parking-lot-sweeping`, `/services/pressure-washing`, `/services/parking-lot-striping`, `/services/graffiti-removal`, `/services/painting`, `/services/maintenance-programs`, `/about`, `/projects`, `/reviews`, `/service-areas`, `/careers`, `/quote`, `/contact`, `/privacy`, and a 404.
>
> Design: deep navy primary (#0F2A44), safety yellow accent (#F5A623) for CTAs, light gray (#F5F7FA) section backgrounds, white cards. Headings in Barlow Condensed, body in Inter. Established, dependable, commercial tone. Sticky header with phone (404) 892-8246 as a tel: link and a "Get a Free Quote" button. On mobile add a sticky bottom bar with Call and Quote buttons.
>
> Home page sections in order: hero with H1 "Atlanta's Commercial Parking Lot & Exterior Cleaning Experts Since 2002", trust bar (Since 2002 · Veteran-Owned · BBB A+ · PWNA & NAPSA Member), six service cards, "Why Kaney & Lane" three-column section (owner handles every quote, response within two business days, 20+ years on Atlanta lots), before/after showcase, "Who we serve" logos/icons, testimonials, service area map, short quote form, footer with NAP, hours, service links, and membership badges.
>
> Create a shared ServicePage layout used by all six service pages with: H1, intro, "What's included" checklist, "Best for" property types, 4-step process, before/after images, FAQ accordion, related services, and a quote CTA. Put all service copy in a single `src/data/services.ts` file so it is easy to edit.
>
> Use placeholder images for now and mark them clearly for replacement.

**Prompt 2 (SEO baseline):**

> Add react-helmet-async and give every page a unique title (under 60 chars) and meta description (under 155 chars) with "Atlanta" in service page titles. Add JSON-LD LocalBusiness schema on every page (name Kaney & Lane LLC, address 1415 Mayson St NE, Atlanta, GA 30324, phone +1-404-892-8246, foundingDate 2002, areaServed Atlanta metro) and Service schema on each service page, plus FAQPage schema from each page's FAQ. Generate `public/sitemap.xml` and `public/robots.txt`. Add Open Graph and Twitter card tags.

**Prompt 3 (legacy URL handling):**

> The old WordPress site used query-string URLs. Add logic at app startup: if the URL has a `page_id` param, redirect client-side using this map: 101 → /services/pressure-washing, 102 → /services/parking-lot-striping, 104 → /services/parking-lot-sweeping, 15 → /careers, 25 → /about. Any unknown page_id goes to `/`. Use `replace` so the old URL does not stay in history.

### Phase 2 — Lead capture and backend (days 5–8)

**Prompt 4 (enable Lovable Cloud / Supabase and forms):**

> Enable the backend. Create tables `quote_requests`, `job_applications`, `projects`, and `testimonials` with the fields listed below [paste §5.3]. RLS: anonymous users may only insert into quote_requests and job_applications; projects and testimonials are publicly readable; all writes to projects/testimonials require an authenticated user.
>
> Build the quote form (react-hook-form + zod) with fields: name, company, email, phone, property type (select), services (multi-select checkboxes), property address, estimated lot size, frequency (one-time / weekly / monthly / quarterly), message. Include a hidden honeypot field and capture `source_page` and UTM params. Show a success state with the "two business days" promise. Reuse a short version of the form in the home page and in a "Quick Quote" dialog from the header button.
>
> Build the careers application form with resume upload (PDF/DOC, max 5 MB) to a private storage bucket.

**Prompt 5 (email notifications):**

> Connect Resend. Create an edge function triggered on new rows in quote_requests and job_applications that emails the owner (address to be provided) with all fields and a link to the record, and sends a branded confirmation email to the submitter. Add error handling so a failed email never blocks the form submission.

**Prompt 6 (optional admin):**

> Add Supabase Auth with email login (single admin). Create `/admin` (protected) showing quote requests and applications in a table with status dropdown (new / contacted / quoted / won / lost), search, and CSV export. Add simple CRUD screens for projects (with before/after image upload) and testimonials.

### Phase 3 — Content, proof, and polish (days 9–12)

**Prompt 7 (gallery and reviews):**

> Build `/projects` as a filterable grid reading from the `projects` table with a before/after compare slider on each card. Build `/reviews` reading from `testimonials`, with an aggregate rating summary and buttons linking to our Google, Yelp, and BBB profiles.

**Prompt 8 (service areas):**

> Build `/service-areas` with a list of metro Atlanta cities we serve and a stylized map. Structure it so we can add individual city pages later at `/service-areas/:city` from a data file.

**Prompt 9 (analytics and performance):**

> Add Google Analytics 4 (measurement ID to be provided) with events for `quote_submitted`, `application_submitted`, `phone_click`. Convert all images to WebP with width/height attributes and lazy loading. Run a Lighthouse pass and fix anything under 90 on mobile.

**Prompt 10 (final QA):**

> Review every page for accessibility (WCAG AA contrast, focus states, labels, alt text), check all internal links, verify the 404 page, and ensure tel: links work on mobile. Then list anything still using placeholder content.

### Content and asset checklist (client-supplied, needed by Phase 3)

- [ ] Logo (SVG/PNG) and confirmation of brand colors
- [ ] 15–30 job-site photos, ideally before/after pairs, plus fleet and team photos
- [ ] Owner bio and headshot
- [ ] Which phone number is primary (892-8246 vs 408-3731)
- [ ] Business hours
- [ ] Insurance/bonding statement wording
- [ ] Confirm scope of "painting" and "maintenance programs"
- [ ] Confirm service radius / city list
- [ ] 5–10 testimonials with permission, or links to public reviews
- [ ] Client logos (with permission)
- [ ] Open positions and pay ranges for Careers
- [ ] Email address for lead notifications
- [ ] GA4 measurement ID; Google Business Profile access

---

## 9. Migration and launch checklist

1. **Freeze content** on the old site; export WordPress media library.
2. **Domain**: add `kaneyandlane.com` and `www` in Lovable project settings, update DNS at the registrar (A/CNAME per Lovable instructions), verify SSL.
3. **Legacy URLs**: the `page_id` redirect logic (Prompt 3) handles old links from directories and Google. Because Lovable serves a single-page app, the root document still loads and the client-side redirect runs.
4. **Search Console**: verify the new site, submit `sitemap.xml`, request re-indexing of the home and six service pages.
5. **NAP consistency**: update Google Business Profile, Yelp (merge the duplicate listing), BBB, PWNA, NAPSA, Indeed, and LinkedIn with the same phone, address, and new URLs. Point GBP "Website" and "Appointment" links to `/` and `/quote`.
6. **Tracking test**: submit a test quote and application; confirm owner email, auto-reply, database row, and GA4 events.
7. **Post-launch (week 2)**: check Search Console coverage, fix any crawl errors, review first leads with the owner and tune the form fields.

---

## 10. Upgrade opportunities beyond the rebuild (backlog)

- **City landing pages** for the top 8 metro suburbs (local SEO).
- **Online scheduling / recurring plan sign-up** for small properties.
- **Client portal**: service reports with photo proof after each visit (big differentiator for property managers).
- **Blog / resources**: "ADA parking compliance checklist for Georgia," "Seasonal exterior maintenance calendar for Atlanta properties."
- **Review automation**: post-job SMS/email asking for a Google review (Birdeye already exists; integrate or replace).
- **Text-to-quote**: SMS number for photo-based quick quotes.
- **Spanish-language version** of key pages if crews or clients need it.

---

## 11. Open questions for the owner

1. Which phone number should be the single public number?
2. Is "painting" a standalone service or part of striping?
3. Do you offer recurring maintenance contracts today, and at what cadence?
4. Do you want leads emailed only, or also an admin dashboard?
5. Is there a text/SMS number clients can use?
6. Any client logos or case studies we are allowed to show?
7. What is the current service radius?
8. Who will own site updates after launch (you, an office manager, or Brand Builder Promotions)?

---

## Sources used for the audit

- kaneyandlane.com pages indexed by search: `/`, `/?page_id=15`, `/?page_id=25`, `/?page_id=101`, `/?page_id=102`, `/?page_id=104`
- BBB profile: https://www.bbb.org/us/ga/atlanta/profile/janitor-service/kaney-lane-llc-0443-27888334
- Yelp: https://www.yelp.com/biz/kaney-and-lane-atlanta and https://www.yelp.com/biz/kaney-and-lane-atlanta-2
- PWNA directory: https://directory.pwna.org/USA/Georgia/Atlanta/Kaney-and-Lane-LLC/?id=1741
- NAPSA / powersweeping.org Georgia listing: https://www.powersweeping.org/sweeping-companies/georgia/atlanta/
- Birdeye reviews: https://reviews.birdeye.com/kaney-lane-llc-156204987182922
- ZoomInfo: https://www.zoominfo.com/c/kaney--lane-llc/346297001
- Dun & Bradstreet: https://www.dnb.com/business-directory/company-profiles.kaney__lane_llc.45491cfc49aa2fc2ff704185fb4b9160.html
- The Blue Book: https://www.thebluebook.com/iProView/1285753/kaney-lane-llc/subcontractors/locations-contacts/
- Indeed: https://www.indeed.com/cmp/Kaney-&-Lane
- LinkedIn: https://www.linkedin.com/company/kaneyandlane
