# Rise Orbits — Website (Cleaned 3 Dec 2026)

Static agency website for **Rise Orbits** (riseorbits.com), Multan, Pakistan.
Contact: WhatsApp +92 328 7356272 · info@riseorbits.com

## What's in here

- 27 HTML pages (public site + login/signup/password pages + 2 dashboards)
- `assets/` — CSS, JS, images, fonts, PHPMailer, contact-form mailer
- `sitemap.xml`, `robots.txt` (dashboards + auth pages are blocked from search engines)

## Hosting

Upload the contents of `riseorbits-complete/` to any static/PHP host (e.g. Hostinger).
The only server-side piece is the contact form: `assets/inc/sendemail.php`
(PHPMailer via Gmail SMTP).

## BEFORE YOU USE THE CONTACT FORM

Open `assets/inc/sendemail.php` and set `SMTP_PASSWORD` to a Gmail **App password**
for the sending account. The file currently has a clearly-marked placeholder there —
the form will NOT send mail until you fill it in. Never share a file containing a
real password.

## Dashboards — DEMO ONLY (read this)

`admin-dashboard.html` and `client-dashboard.html` are **front-end demos with no
backend**. All data lives in one in-memory JavaScript `state` object:

- Edits made in the admin panel (clients, blog, portfolio, pricing, testimonials,
  team, site info) disappear when the page is refreshed and are invisible to
  other devices/browsers.
- Client login/signup accepts any email + password and redirects — there are no
  real accounts, sessions, or verification emails.
- The admin login checks a password stored in the page's own JavaScript. This is
  a demo convenience only — it is NOT secure. Do not rely on it. A real backend
  (server + database + hashed passwords) is required before real use.
- The numbers in the admin (revenue, clients, GA4 traffic, app installs) and the
  client/chat/form records are **demo seed data**, not real business data.
  Clear/replace them before real use.

See `RiseOrbits-Cleanup-Report-2026-12-03.md` (delivered alongside the ZIP) for the
full list of what was changed, what is still demo-only, and what the owner still
needs to decide/provide.

## Hosting — clean URLs

This site uses clean extensionless URLs (e.g. `/about`, `/service-wordpress-woocommerce`). It needs Apache with `mod_rewrite` enabled and the included `.htaccess` file uploaded to the site root. On Nginx or another server, add an equivalent rewrite: serve `<path>.html` when it exists, and 301-redirect any `*.html` request to the same path without the extension. Without the rewrite, clean URLs will 404.
