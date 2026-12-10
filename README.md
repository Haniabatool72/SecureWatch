# SecureWatch

**Website security monitoring platform.** Track uptime, response times, SSL certificates, HTTP security headers, broken links and unexpected content changes for your websites, with alerts and downloadable PDF reports.

Built with Node.js, Express, Supabase, vanilla JavaScript and Chart.js. All monitoring is read-only and non-intrusive.

## Features

- **Authentication:** signup, login, forgot and reset password (Supabase Auth). Each user only sees their own data.
- **Dashboard:** monitored sites, online/offline counts, sites with security issues, average response time, overall security health score, recent activity.
- **Availability monitoring:** HTTP status and response time, scheduled checks (1, 5, 15, 30 or 60 minutes), 24h / 7d / 30d uptime, full check history.
- **SSL monitoring:** validity, expiry date, days remaining, alerts for expired or soon-to-expire certificates.
- **Security headers analyzer:** Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, X-Frame-Options and Referrer-Policy, each with an explanation and a recommended fix.
- **Broken link checker:** scans up to 4 pages and 40 links, reports status codes and the page each broken link was found on.
- **Change detection:** hashes page content and flags changes between checks.
- **Alerts:** in-app alert history, plus optional email alerts (SMTP).
- **Analytics and reports:** response-time and security-score charts, uptime history strip, PDF report per website.

Checks that cannot be performed (for example SSL on an HTTP-only site, or headers when a site is down) are shown as unavailable instead of using placeholder data.

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | HTML, CSS, vanilla JavaScript, Chart.js |
| Backend | Node.js 18+, Express |
| Database and auth | Supabase (PostgreSQL + Auth) |
| Email | Nodemailer (optional) |
| PDF reports | PDFKit |

## Project structure

```
securewatch/
├── server.js           # Express app, API routes, scheduler
├── lib/
│   ├── db.js           # Supabase clients (server-side only)
│   ├── ssrf.js         # SSRF-safe HTTP/TLS client and URL validation
│   ├── monitor.js      # Uptime, SSL, headers, change detection, link scan
│   ├── headers.js      # Security header analysis
│   ├── alerts.js       # Alert creation and email delivery
│   └── report.js       # PDF report generation
├── db/schema.sql       # Database schema
├── public/             # Frontend (index.html, app.js, styles.css)
└── .env.example
```

## Getting started

### Prerequisites

- Node.js 18 or newer
- A [Supabase](https://supabase.com) project

### Setup

1. **Clone and install**

   ```bash
   git clone https://github.com/YOUR-USERNAME/securewatch.git
   cd securewatch
   npm install
   ```

2. **Create the database.** Open the Supabase SQL editor and run `db/schema.sql`.

3. **Configure Supabase Auth.** Go to Authentication > URL Configuration and add your `APP_URL` as the Site URL and as a redirect URL. Password-reset and confirmation emails need this.

4. **Set environment variables.**

   ```bash
   cp .env.example .env
   ```

5. **Run**

   ```bash
   npm start
   ```

   Open `http://localhost:3000`.

### Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `SUPABASE_URL` | Yes | Your Supabase project URL |
| `SUPABASE_ANON_KEY` | Yes | Used by the server for sign-in and sign-up only |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Server-side only. Never expose it to the browser |
| `APP_URL` | Yes | Public URL of the app, used in reset emails |
| `PORT` | No | Defaults to `3000` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | No | Enable email alerts. Without them, alerts are stored in-app only |
| `MAIL_FROM` | No | Sender address for alert emails |

## Security

SecureWatch fetches user-supplied URLs, so SSRF protection is built into the monitoring client (`lib/ssrf.js`):

- Only `http` and `https`, on ports 80, 443, 8080 and 8443. URLs with embedded credentials are rejected.
- IP-literal hosts are checked directly. Hostnames are resolved and every resolved address is checked **at connect time**, which defeats DNS rebinding.
- Loopback, private (RFC 1918), link-local, carrier-grade NAT, multicast and reserved ranges are blocked for IPv4 and IPv6, including cloud metadata addresses such as `169.254.169.254` and IPv4-mapped IPv6.
- Every redirect hop is re-validated (maximum 4 redirects).
- 8 second timeouts and a 1 MB response size cap.
- Per-user rate limits on checks and scans, 20 websites per account, 40 links per scan.
- Read-only requests only (GET and HEAD). No exploitation or intrusive testing.

Other measures: API keys stay on the server, all queries are scoped to the authenticated user, Row Level Security is enabled on all tables, requests are validated and size-limited, and Helmet sets a strict Content-Security-Policy. Rate limits are applied to the API and more strictly to authentication.

Only monitor websites you own or are authorized to monitor.

## API overview

All routes except `/api/auth/*` require `Authorization: Bearer <token>`.

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/auth/signup` `/login` `/forgot` `/reset` | Authentication |
| GET | `/api/dashboard` | Dashboard stats and recent activity |
| GET / POST | `/api/websites` | List or add websites |
| GET / DELETE | `/api/websites/:id` | Site details with history, or remove a site |
| POST | `/api/websites/:id/check` | Run a check now |
| POST | `/api/websites/:id/scan-links` | Run a broken-link scan |
| GET | `/api/websites/:id/report.pdf` | Download a PDF report |
| GET | `/api/alerts` | List alerts |
| POST | `/api/alerts/read` | Mark alerts as read |

## Deployment notes

- Deploy behind HTTPS (Render, Railway, Fly.io or a VPS with a reverse proxy).
- Run a **single instance**. The scheduler runs inside the server process. To scale horizontally, move it into a separate worker or cron job.
- Supabase access tokens expire after 1 hour by default (adjustable under Auth > JWT expiry). Token refresh is not implemented, so users sign in again after expiry.
- Check history older than 90 days is deleted automatically.

## Known limitations

- Change detection compares full-page hashes, so dynamic pages (timestamps, ads) can trigger false positives.
- The link checker scans a limited number of pages and links per run. Some sites block automated requests and may return 403 or 429.
- No automated test suite yet.

## Contributing

Issues and pull requests are welcome. Please keep monitoring read-only and run any new network code through `lib/ssrf.js`.

## License

MIT. Add a `LICENSE` file before publishing.
