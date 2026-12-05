# Eminent Clicks roadmap

## Done
- [x] Backend: profiles, roles, tool prices, payments, tool access, notifications, audit log, all five tool tables with ownership + access rules
- [x] Secure actions: submit payment (tracking code, price from the server), approve and reject (admin only, safe to repeat)
- [x] Private file storage: receipts, job photos, claim documents
- [x] Auth pages: register, login, forgot and reset password
- [x] App layout, dashboard, billing, notifications, payment window with real upload progress, live status updates
- [x] Landing page, settings page, admin payments review, all five tool modules with real CRUD
- [x] Logo assets verified and shown across the site; Google site verification tag set
- [x] PayChaser automated reminders end-to-end: claiming (duplicate-safe, catch-up windows, bounded retries), dispatcher engine, hourly managed schedule, manual "Check Invoices Now", per-channel not-configured status
- [x] PayChaser live readiness check: original backend healthy, hourly schedule active, Resend linked, and no unauthenticated reminder execution allowed
- [x] WhatsApp diagnosis: no WhatsApp connector or WhatsApp credentials are linked to this project; no messages sent

## Open
- [ ] Resend sender address: provided address does not match the verified eminentclick.com.ng domain; sending stays disabled until a matching sender is chosen
- [ ] WhatsApp PayChaser integration is blocked: Meta's existing number is registered, but no project-linked WhatsApp connection or credentials are available; use the existing account, verify credentials and status, and test only with an explicitly approved non-customer recipient without restarting authorization
- [ ] Termii setup: API credential, account base URL, and registered sender ID are not configured
- [ ] Real message delivery test once a provider is configured (needs owner approval before contacting real customers)
- [ ] End-to-end and security testing
