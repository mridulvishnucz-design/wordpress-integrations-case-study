# Security choices

| Area | Measure |
|---|---|
| Payment integrity | Server-side price; HMAC-SHA256 checks on both the browser confirmation and the webhook; `hash_equals` for comparisons |
| Secrets | Gateway and partner keys are stored in the WordPress options table, are entered by the site owner in the admin screens, and are never sent to the browser or kept in code |
| Database | All queries with parameters go through `$wpdb->prepare`; custom tables created with `dbDelta` |
| Output | All output is escaped (`esc_html`, `esc_attr`, `esc_url`, about 250 uses); all input is sanitised (`sanitize_text_field`, `sanitize_email` and others) |
| Admin screens | Capability checks (`current_user_can`) on every admin action; nonces on forms |
| Invoices | Stored in a folder that the plugin locks against web access (`Require all denied`); downloaded only through an admin-checked handler |
| Abuse | Per-IP hourly rate limits on the public endpoints; seat limits enforced on the server |
| Partner API | Signed requests, origin allow-list, calls made from the server only |
