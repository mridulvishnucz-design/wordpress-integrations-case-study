# Payments: registration → payment → invoice

```mermaid
sequenceDiagram
  participant B as Buyer (browser)
  participant WP as WordPress plugin (REST)
  participant RP as Payment gateway
  B->>WP: POST /order (form data)
  WP->>WP: validate, rate-limit, check seats, price + GST, apply discount code
  WP->>RP: create order (server-side, secret key)
  RP-->>WP: order id
  WP-->>B: order id + public key
  B->>RP: checkout popup, buyer pays
  RP-->>B: payment id + signature
  B->>WP: POST /verify
  WP->>WP: HMAC-SHA256(order_id | payment_id) == signature?
  WP->>WP: mark paid, assign invoice number, write PDF, email buyer
  RP-->>WP: webhook payment.captured / order.paid (signed)
  WP->>WP: verify webhook HMAC, mark paid if the browser never came back
```

## Key decisions
- **Price is computed on the server:** the browser never sends an amount, so a buyer can't change what they pay.
- **Two confirmation paths:** the browser's `/verify` call and the gateway's webhook. A payment is recorded even if the buyer closes the tab right after paying. Both paths check an HMAC-SHA256 signature with a constant-time comparison (`hash_equals`).
- **Invoices:**
  - numbered per financial year in a fixed format;
  - deleting the latest test invoice frees its number, so the sequence has no gaps;
  - GST is shown separately.
- **Seat limits and discount codes:** checked when the order is created, not only on the form.
- **Rate limiting:** the public endpoints count requests per IP address per hour, using WordPress transients.
- **Test mode first:** the whole flow was proven with the gateway's test keys before going live with the client's own keys. The client entered those keys; the developer never handled them.

## PDF invoices
A small PDF writer in about 110 lines of PHP:
- draws text, lines and filled boxes on an A4 page;
- needs no external library, so the plugin stays a single folder on shared hosting.
