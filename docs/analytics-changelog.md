# Analytics changelog — systemai.co.uk

System: post-redesign analytics loop (observe → one hypothesis → one change →
next window → keep or revert). Tooling: Microsoft Clarity (project
`xg8c31d1ng`, geo-based consent mode, no banner) + GA4 (`G-4ZHPB1VY2K`).

## Loop rules

- **Success metric (primary):** clicks on "Let's talk" (Calendly link).
  GA4 events: `hero_lets_talk_click`, `header_lets_talk_click`,
  `contact_book_call_click`, `cs_kestrl_lets_talk_click`,
  `cs_srama_lets_talk_click`, and since 2026-12-18 `cs_srama_book_call_click`,
  `cs_kestrl_book_call_click`, `work_with_us_book_call_click`,
  `company_book_call_click`. Clarity smart event: outbound click to
  calendly.com.
- **Window:** 100 sessions on the page being judged, or 4 weeks — whichever
  comes first. At current traffic (~180 sessions/28d, nearly all homepage)
  the homepage window is ~2–3 weeks. Case-study pages don't reach 100
  sessions in 4 weeks: judge them on trend only, never on one window.
- **One change per cycle.** During a window: change nothing except outright
  breakage.

## Baseline (control) — pre-Clarity GA4 snapshot, 2026-06-04 → 2026-07-01

- Sessions: 182 (homepage only — GA was missing from all other pages until
  2026-07-02, so case-study traffic was invisible).
- Calendly clicks: 6 (hero 3, contact 3, header 0) ≈ **3.3% of sessions**.
- Header desktop CTA: **0 clicks in 28 days**.
- Mobile menu opens: 12. Case-study card clicks: 8 (kestrl 6, srama 2).
- Engagement: avg ~12s/session (Direct), ~8s (Organic Search); engagement
  rate 39% Direct / 24% Organic Search. Most visitors leave in seconds.
- Channels (sessions): Direct 103 (57%), Organic Search 49 (27%),
  Referral 17, Organic Social 10, AI Assistant 3.
- Geo (active users): GB 51, US 38, FR 11, IN 11 — UK/EEA ≈ half of traffic
  (cookieless Clarity, fragmented sessions), US/rest gets full recordings.

## Changes

| Date | Change | Hypothesis | Metric watched | Result (next window) |
|---|---|---|---|---|
| (on publish) | Search basics, not a test: one main address per page (canonical tags without .html on the case studies, privacy and terms; sitemap.xml and llms.txt match), case study titles say what was built, structured data and llms.txt use the new home page wording. No event, link target or layout change. | Not a test. | n/a | n/a |
| (on publish) | Home page message, not a test: headline "Stop typing the same thing twice", a sub line naming the tools we connect, and the "Let's talk" and closing call buttons now say "Show us your busywork" (event names unchanged). | A visitor can say what we do after one line. | hero_lets_talk_click, contact_book_call_click and header_lets_talk_click per visitor (GA4). | |
| 2026-12-22 | Copy and order, not a test (feedback from Nawaz Haque, a former optician practice owner): "What we specialise in" now sits above the case studies and Services is first in the menu; "SMBs" is written out as small and medium-sized businesses; the Srama page's first outcome has its verb back and states the logged times (4 to 5 minutes down to 10 to 20 seconds) instead of 97%. | Owners who do not know the jargon see what we do before the proof. | Scroll depth and clicks on the services and case study sections (Clarity, GA4 nav_services_click). | |
| 2026-12-18 | Claims, booking path and hygiene fix, not a test (site review 17 Dec 2026). Both case studies end with a "Book a free 30 minute call" button to /book, visible on phones: new events `cs_srama_book_call_click`, `cs_kestrl_book_call_click` (closes issue 27). Homepage "Work with us" Let's talk now opens /book (was a mailto with no event name): `work_with_us_book_call_click`. Homepage Company "Book a call" now opens /book (was a jump to #contact, counted as generic `link_click`): `company_book_call_click`. The homepage call button reads "Book a free 30 minute call" (was "Book a 30 minute fit call"), event name unchanged. The call has one name everywhere ("free 30 minute call"). New 404 page with no GA4 or Clarity. Claims our records do not back removed or reworded (issue 36). Hero headline, hero button and the hero Let's talk event are unchanged. | Not a test. Expect more booking clicks from phones on case studies; judge on trend. | The four new events, `contact_book_call_click`, `book_booking_success` | n/a |
| 2026-11-21 | Structured data, not a test: `index.html` gets one schema.org JSON-LD block (Organization, WebSite, Service) in the head. Every value is text already on the page or in its meta tags; no address, phone, ratings or reviews. No visible change, and no script, link, event or layout change. | Not a test. Structured data is standard search markup that states who the business is and what it sells; whether AI assistants read it is not checked. | `contact_book_call_click` unchanged | n/a |
| 2026-10-24 | Copy and path fix, not a test: the homepage call button now reads "Book a 30 minute fit call" (was 20), so it agrees with the 30 minute call text above it and the 30 minute Cal.com event; the four case study arrow icons now use forward slash paths (were backslash). No link, event name or layout change. | Not a test, closes site issue 23. | `contact_book_call_click` unchanged | n/a |
| 2026-09-29 | New page, not a test: https://systemai.co.uk/book/in-person shows the Cal.com in-person event (amrhasanin/in-person) inline, same layout as /book. Short links book.systemai.co.uk/in-person and systemai.co.uk/in-person 301 to it. New GA4 event `book_inperson_booking_success` fires when a booking completes there. /book and its `book_booking_success` are unchanged. | Page added for direct links, no site-wide change. | `book_inperson_booking_success`. | n/a |
| 2026-09-28 | Booking tool swap, not a test: every booking button ("Let's talk" on all pages, "Book a 20 minute fit call" on the homepage) now opens https://systemai.co.uk/book (Cal.com inline embed, same tab) instead of calendly.com in a new tab. Button click event names unchanged. New GA4 event `book_booking_success` fires when a booking completes on /book. CSP allows app.cal.com (script, frame, connect). The Clarity smart event "outbound click to calendly.com" no longer matches anything: retarget it to page visits of /book. | Tool change only, the click metric keeps its meaning. | Button clicks as before, plus `book_booking_success`. | n/a |
| 2026-07-02 | Instrumentation only: Clarity added to all 5 pages; GA4 + analytics.js added to case-study/privacy/terms pages (was homepage-only); CSP updated for clarity.ms + unpkg.com; privacy policy discloses Clarity. | Not a site change — baseline starts on deploy. | — | — |
