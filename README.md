# WordPress payments and integrations: a case study

Custom WordPress plugins built for a government-procurement consultancy in India. The client and source code are private; this case study describes the problems, the design and the security choices.

## The client's problem

The consultancy trains businesses to sell on a government e-marketplace and offers a partner's online service to its customers. Before this work:
- **Training sign-ups** went through a generic online form. Payment was collected separately, and invoices were made by hand.
- **Customers of the partner service** had to log in to the partner's platform with a second password.
- **The website** had no content that brought in visitors who were searching for procurement data.

## What was built

| Plugin / component | What it does |
|---|---|
| **Training registration** | Registration form → online payment → verified confirmation → numbered GST invoice (PDF) emailed to the buyer. Admin screens for registrations, CSV export, invoice download/resend, seat limits, fees and discount codes. A second checkout for online courses |
| **Partner single sign-on** | Customers log in on the client's site; the plugin requests a signed one-time token from the partner platform and redirects them in, already signed in. Also a search page backed by the partner's API |
| **Public data dashboard** | A page of official procurement statistics with charts, refreshed once a day by a server cron job from official public sources (no scraping of tender listings). It brings in search traffic and enquiries |
| **Seasonal banner** | Small dismissible announcement bar with start/end dates |

The registration, dashboard and banner are live. The single sign-on and search are installed and waiting for the partner's production API keys before they're switched on.

## Architecture

- [docs/payments.md](docs/payments.md): order → payment → signature check → webhook → invoice
- [docs/partner-sso.md](docs/partner-sso.md): signed token single sign-on
- [docs/data-dashboard.md](docs/data-dashboard.md): daily cron → JSON → lazy-loaded charts
- [docs/security.md](docs/security.md): how payments, data and admin screens are protected

## Technology

| Area | Tools |
|---|---|
| Backend | PHP (WordPress plugins), WordPress REST API (12 custom routes), shortcodes, custom database tables, `$wpdb->prepare` throughout |
| Payments | Payment gateway Orders API and checkout, HMAC-SHA256 signature verification, webhooks |
| PDF | A small dependency-free PDF writer in PHP (A4 invoices with tables and totals) |
| Frontend | Vanilla JavaScript, scoped CSS, Elementor pages |
| Ops | cPanel cron, LiteSpeed cache rules, payment test mode before go-live |

Total: about 3,000 lines of PHP, 900 of JavaScript and 600 of CSS across the plugins described here.

## My role

**What I did:**
- worked out the client's needs and chose the payment provider and invoice rules (GST, numbering);
- designed the flows;
- tested in payment test mode before going live, and ran the go-live;
- now maintain the plugins.

**AI-assisted:** the code was written with AI pair-programming (Claude Code), under my direction and review.

## Results
- Registration, payment and invoicing became one self-service flow, with no hand-made invoices.
- Single sign-on to the partner platform is built and ready, and goes live once the partner issues production keys.
- The site gained an indexable data page that updates itself daily, at no running cost (server cron, no extra plugins).
