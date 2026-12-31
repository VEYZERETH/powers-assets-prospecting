# Powers Assets Prospecting Desk — Product Roadmap

This roadmap is a guide, not a promise that every integration is available now. The guiding rule is to keep the current workflow useful without paid services, then add infrastructure only when volume or revenue justifies it.

## Current foundation — v1.0.0

- Mobile-first dashboard and prospect directory.
- Local IndexedDB records and offline-ready PWA shell.
- Google Maps search URL builder and manual listing-link capture.
- Website presence verification states.
- CSV import/export and full JSON backup/restore.
- Duplicate suggestions, dismissal and user-approved merge.
- Lead qualification, priorities, tags, pipeline and archive.
- Website audit notes, scorecards and free audit shortcuts.
- Outreach drafts, do-not-contact handling and activity timeline.
- Follow-up tasks, due dates, ICS export and basic reminders.
- Proposal tracking, reports and workspace settings.

## Next improvements — no paid API required

1. Add a richer prospect scoring model with configurable weights and transparent reasons.
2. Add customizable industries, service catalogues, outreach templates and custom fields.
3. Add saved Maps search presets by location, category and refinement.
4. Add a dedicated import mapping screen for unfamiliar CSV formats and duplicate-resolution preview.
5. Add a reusable audit template per industry (hotel, real estate, restaurant, clinic, school, etc.).
6. Add lost reasons, nurture dates, proposal version history and client handoff checklist.
7. Add a backup history screen and optional user-triggered local backup reminder cadence.
8. Add accessibility checks and automated regression tests.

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
