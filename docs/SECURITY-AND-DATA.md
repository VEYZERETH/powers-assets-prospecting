# Security, privacy and data handling

## Current deployment model

This version is a static web application. GitHub Pages serves the application files, while business records are stored locally in IndexedDB in the browser profile on the device. There is no account system, cloud database, team access, server-side API or automatic cross-device synchronisation in v1.0.0.

## What the application stores

- Business and contact details entered by the operator.
- Public website and social links supplied by the operator.
- Research notes, website audit findings and evidence notes.
- Outreach drafts and prospect activity history.
- Tasks, due dates, proposal scopes and fee records.
- Workspace preferences and backup timestamp.

Treat these records and backup files as confidential business information. Keep contact records relevant, accurate and up to date. Avoid collecting sensitive personal data or information without a legitimate business purpose.

## What the application does not do

- It does not scrape Google Maps or copy all visible search results.
- It does not send emails, WhatsApp messages or LinkedIn messages.
- It does not upload prospects to a remote server.
- It does not include analytics, advertising scripts or tracking pixels.
- It does not contain API keys or secrets.
- It does not guarantee automatic notifications while the browser is closed. Browser notifications are permission-based and should be treated as a convenience only.

## Important limitations

- Local browser storage is not a backup. Export JSON regularly.
- Incognito/private browsing may clear data when the session closes.
- Clearing website storage can remove the database.
- A public GitHub repository contains the code, not the browser's local IndexedDB records. Never commit a backup containing real prospects to a public repository.
- Anyone with access to the unlocked browser profile may be able to use the app and view records. This app does not provide account-level access control or encryption at rest.

## Before adding external APIs

- Keep API secrets on a controlled backend or serverless function, not in client-side JavaScript.
- Apply least-privilege API scopes and rotate credentials.
- Set quotas and billing alerts before enabling paid API calls.
- Store only data permitted by the relevant provider terms.
- Record the data source and checked date for imported business information.
- Add authentication, role-based access and audit logs before allowing multiple staff members.

## Google Maps / Places data

The current Maps workflow creates Google Maps search links and saves URLs and manually verified business details supplied by the operator. It does not automate scraping. If an official Places API is connected later, the implementation must comply with current Google Maps Platform terms on caching, storage, attribution and use of Place IDs. Recheck Google's current documentation at integration time because rules and pricing can change.
