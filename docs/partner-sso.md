# Partner single sign-on

The client offers a partner's online platform to its customers. Customers should start from the client's website, not from a second login page.

```mermaid
sequenceDiagram
  participant C as Customer
  participant WP as Client site (plugin)
  participant P as Partner platform API
  C->>WP: log in on the client's page
  WP->>P: POST issue-token (api key, timestamp, signature, Origin)
  P-->>WP: one-time SSO token
  WP-->>C: redirect to partner ?ssoToken=…
  C->>P: arrives signed in
```

## Details
- **Signed requests:** each request is signed with `sha256(key + secret + timestamp)` (or HMAC; the plugin detects which one the partner expects). It also sends an `Origin` header that the partner checks against an allow-list. The secret never leaves the server.
- **Short-lived tokens:** the token is one-time and short-lived, and the customer's password never passes through the client's site.
- **Search:** the same plugin offers a search page. It calls the partner's search API from the server through the plugin's own REST routes, so the API key isn't exposed to the browser.
- **Admin tools:** a "Test connection" button shows whether the keys and signing method work before the page goes live.

## Status
Built and installed. It goes live when the partner issues production API keys.
