# Fyndra Website QA Test Report

- **Date:** 2026-12-09
- **Target URL:** `http://localhost:8000`
- **Pages Tested:** `index.html`, `services.html`, `about.html`, `blog.html`, `careers.html`, `contact.html`, `privacy.html`, `terms.html`
- **Viewports Tested:** Desktop (`1440px`), Tablet (`768px`), Mobile (`375px`)

## Summary of Observed Results

| Area | Result | Details |
|---|---|---|
| HTTP Status (all 8 pages) | PASS | All 8 HTML pages returned `200 OK`. |
| JS Console & Page Errors | PASS | `0` console errors and `0` uncaught page errors across all 8 pages. |
| Navigation, CTAs & Footer Links | PASS | Header links, `Get Started`, `Explore Our Services`, `Talk to Us`, and footer links (`services.html#svc-a`..`#svc-g`, `about.html#audience`, `blog.html`, `careers.html`, `contact.html`, `privacy.html`, `terms.html`) resolve cleanly. |
| Official Logo (`assets/fyndra-logo.jpeg`) | PASS | `GET /assets/fyndra-logo.jpeg` returned `200 OK`; renders cleanly in header (`43.28 × 28 px`) and footer (`44.06 × 30 px`) with preserved aspect ratio. |
| Team Section (`about.html#team`) | PASS | Text-only cards (`0` `<img>` tags) for **Piyush Yadav** and **Sryansh Bajpai** with `Web Developer` designations; 2 columns at `1440px`/`768px`, stacked 1 column at `375px`. |
| Blog Anchors (`blog.html`) | PASS | All 3 `"Read article →"` links scroll to `#article-bookkeeping`, `#article-gst`, and `#article-cashflow`; outbound links to `services.html#svc-a`, `#svc-b`, `#svc-d` and `contact.html` work. |
| Contact Form (`contact.html`) | PASS | Empty submit triggers inline validation errors. Valid submit shows honest `#form-notice` (*"Online enquiry submission is temporarily unavailable"*) with no false success. Verified `belvo.buzz` link preserved. |
| Content & Branding | PASS | All 7 service categories (`A`–`G`) and **Belvo Ventures Group (BVG)** ownership verified across all pages. Tagline *"Finance Simplified. Businesses Empowered."* present in all footers and hero/about copy. |
| Responsive Layout (`1440px`, `768px`, `375px`) | PASS | `0` horizontal document overflow (`scrollWidth <= innerWidth`), team/blog/services grids stack cleanly, 768px/375px burger menu works without header clipping, and hero stat chips on `index.html` have zero overlap. |

## Pending Items

1. **Contact Form Backend Integration:** Set `data-endpoint="<verified-endpoint-url>"` on `#contact-form` in `contact.html` (handled by `initForm()` in `assets/js/main.js`).
