# Public data dashboard

A free page of official procurement statistics (order value, orders, small-business share, buyers), published to attract search traffic and enquiries.

```mermaid
flowchart LR
  CR["Server cron\nonce a day"] --> UP["update script (PHP)"]
  UP -->|"official public pages only"| SRC["Government statistics site"]
  UP --> J["data JSON file"]
  J --> JS["dashboard script"]
  JS -->|"charts drawn when scrolled into view"| PG["Dashboard page"]
  PG --> F["Enquiry form"]
```

## Design choices
- **Runs on the host itself:** nothing on an office PC and no WordPress plugin. A cron job on the hosting account refreshes the data once a day at no cost.
- **Data source:** official published statistics only. Tender listings are not scraped. The client wanted to stay clearly on the safe side legally.
- **External scripts:** CSS and JS are separate files with a version query, because WordPress rewrites `&&` in inline page scripts into HTML entities and breaks them.
- **Performance:** charts are drawn only when they scroll into view (`IntersectionObserver`), so the page stays fast.
- **Search:** Dataset and FAQ structured data (JSON-LD), and an analytics event on the call-to-action.
