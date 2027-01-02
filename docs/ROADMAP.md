# Powers Assets Prospecting Desk — Product Roadmap

This roadmap is a guide, not a promise that every integration is available now. The guiding rule is to keep the current workflow useful without paid services, then add infrastructure only when volume or revenue justifies it.

## Current foundation — v1.1.0

- Mobile-first dashboard and prospect directory.
- Local IndexedDB records and offline-ready PWA shell.
- Google Maps search URL builder and manual listing-link capture.
- Website presence verification states.
- CSV import/export and full JSON backup/restore.
- Duplicate suggestions, dismissal and user-approved merge.
- Lead qualification, priorities, tags, transparent local fit scoring with visible reasons, pipeline and archive.
- Lost-deal reasons and scheduled nurture review tasks.
- Industry-specific audit recommendation templates with industry-based defaults.
- Proposal version history for commercial changes.
- Website audit notes, scorecards and free audit shortcuts.
- Outreach drafts, do-not-contact handling and activity timeline.
- Follow-up tasks, due dates, ICS export and basic reminders.
- Proposal tracking, reports and workspace settings.

## Next improvements — no paid API required

1. Add configurable scoring weights and allow a user to mark a score reason as relevant/not relevant.
2. Add editable custom industries, service catalogues, outreach templates and custom fields.
3. Improve CSV import with user-controlled column mapping, field validation and a full duplicate-resolution preview before committing rows.
4. Add a proposal-to-client handoff checklist and project delivery tracker.
5. Add stronger local backup history, scheduled export prompts and restore verification (browser downloads still require user permission).
6. Add accessibility checks, automated regression tests and repeatable browser-based release testing.

## Cloud synchronisation — only when ready

The current app does not require Cloudflare, a paid API key, a server or a database account. GitHub Pages serves the static app; IndexedDB stores records on the device. This keeps the current workflow free but does not synchronise records across devices.

Cloud sync is a separate phase requiring an authenticated backend, a shared database, access controls, migrations, conflict handling, backups and a secure deployment boundary. A possible future Cloudflare design is Pages (static frontend) + Workers (authenticated API) + D1 (relational records), subject to checking the then-current product limits and terms before implementation. No API token or secret belongs in this public repository. The local-first mode and export/restore must remain available as a fallback.

## Paid / external integrations — when commercially justified

### Official Google Places API

- Search and retrieve selected business fields from the official API.
- Server-side proxy: never expose a production secret key in a public static app.
- Field masks, rate limits, per-day quotas, billing budget alerts and spend monitoring.
- Correct attribution and retention rules; store only data that terms permit.
- Keep manual capture available as a fallback.

### Cloud sync and team collaboration

- Authentication and role-based permissions.
- Database backups and restore drills.
- Audit log for record changes, assignments and merges.
- Tenant isolation between workspaces.
- Conflict resolution and record ownership.

### Email, Calendar and WhatsApp

- Gmail draft/send workflow with user-authorised connection.
- Calendar events for meetings and follow-ups.
- WhatsApp Business integration only through an approved provider and in compliance with consent and messaging rules.
- Message outcome tracking and opt-out controls.

### Website intelligence and AI research

- User-triggered web audit job with mobile, performance, SSL, metadata and accessibility evidence.
- AI summaries that separate verified facts, observations, assumptions and recommendations.
- Source URLs and checked dates stored with each claim.
- Draft proposals and follow-ups from approved audit findings.
- Human approval before any outbound communication.

## Architecture rules for future contributors

- Keep the data model versioned and provide migrations when it changes.
- Keep integrations behind provider modules; do not make the core CRM depend on one vendor.
- Use a server-side boundary for secrets, paid APIs and privileged operations.
- Make data export available before adding a feature that stores new records.
- Preserve local-first use as a fallback where feasible.
- Never silently delete, overwrite or merge prospect records.
- Do not treat an empty website field or unverified search result as proof that a business has no website.
