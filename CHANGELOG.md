# Changelog

## 2026-12-09 — `fyndra_codebase_inspection`

### Branding & Services
- Updated `index.html`, `about.html`, `services.html`, `contact.html`, `blog.html`, `careers.html`, `privacy.html`, and `terms.html` to reflect **Belvo Ventures Group (BVG)** ownership, the tagline *"Finance Simplified. Businesses Empowered."*, and Fyndra's positioning as an outsourced finance operations partner.
- Aligned all 7 service categories (`A`–`G`) on `index.html` and `services.html`, clearly distinguishing direct services from regulated work facilitated through qualified CA and professional partners.
- Switched all header and footer logo references to `assets/fyndra-logo.jpeg` with `max-width: 100%; object-fit: contain;` in `assets/css/style.css`.

### Team, Blog, SEO & Documentation
- Added a responsive `#team` section to `about.html` featuring **Piyush Yadav** and **Sryansh Bajpai** in clean text-only cards with `Web Developer` designations and no private contact details (team photographs removed).
- Expanded `blog.html` with three readable, SEO-friendly articles (`#article-bookkeeping`, `#article-gst`, `#article-cashflow`) and updated SEO metadata across `blog.html` and `careers.html`.
- Updated `README.md` page table to include `blog.html` and `careers.html`.

### Contact Form & Responsive QA Fixes
- Removed simulated form submission and false success state from `contact.html` and `assets/js/main.js`.
- Preserved client-side validation, added an honest `#form-notice` (*"Online enquiry submission is temporarily unavailable"*), preserved `belvo.buzz` and Mumbai office details, and documented the `data-endpoint` `fetch` integration hook.
- Fixed 768px tablet header clipping (`@media (max-width: 960px)`) and hero stat chip overlap (`@media (max-width: 1080px)`) in `assets/css/style.css`; verified `assets/fyndra-logo.jpeg` loading, text-only team layout, and responsiveness at `1440px`, `768px`, and `375px`.
- Added `TEST_REPORT.md` and `CHANGELOG.md` (contact form endpoint remains pending).
