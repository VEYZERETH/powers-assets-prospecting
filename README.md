# Powers Assets — Prospecting Desk

A mobile-first, installable, offline-ready prospecting CRM for discovering businesses, researching their digital presence, managing outreach and moving opportunities through a sales pipeline.

**Version:** 1.1.0  
**Technology:** HTML, CSS and vanilla JavaScript; IndexedDB; Progressive Web App  
**Hosting:** GitHub Pages (free static hosting)  
**Paid APIs required:** None for the current workflow

## What is included

- **Business prospect CRM:** business identity, industry, address, public contacts, Maps links, website, social links, decision-maker, tags, service interests, research notes, priority and next action.
- **Website-status verification:** `Verified no website`, `Has website`, or `Not verified`. A missing website field in Google Maps is not treated as proof that no site exists.
- **Google Maps and Google Search builder:** generate targeted searches by business category and location, save reusable search presets, open them in Maps or Google Search, then capture listing links/details in the app.
- **Bulk CSV import and export:** import business rows using common column headings; export prospect records to CSV. A ready-to-fill header template is in `templates/prospect-import-template.csv`.
- **Duplicate detection:** compares full normalised phone numbers, website domains, Google Place IDs, and name/address similarity. It proposes matches; it never silently merges them. International country codes are preserved to reduce false matches.
- **Transparent prospect-fit score:** locally scores recorded opportunity signals, with the reasons shown on each record. It is a sorting aid, not an AI prediction or guarantee of conversion.
- **Industry audit templates:** hotel, real estate, restaurant, healthcare, education, construction, logistics, manufacturing, retail and professional services. Templates seed recommendations only; observed issues still require human verification.
- **Nurture scheduling and lost reasons:** require a reason when a prospect is marked Lost; a Nurture revisit date creates or updates a linked follow-up task.
- **Proposal version history:** preserves previous scope, status, amount, validity and notes when a proposal is updated.
- **Do-not-contact guard:** outreach drafts are blocked for records marked Do not contact.
- **Duplicate merge review:** choose the record to keep and consolidate missing fields, tags, services, notes, tasks, proposals and activity links.
- **Sales pipeline:** New → Researched → Qualified → Contacted → Responded → Meeting → Proposal → Negotiation → Won / Lost, plus Nurture. Desktop cards can be dragged between stages.
- **Website audit records:** structured scores for visual design, mobile, navigation, performance, SEO, content and enquiry conversion. Keeps observed issues separate from recommendations and evidence.
- **Free audit shortcuts:** open PageSpeed Insights, a Google indexed-page search, and the W3C HTML validator for the selected website.
- **Outreach drafting:** context-aware WhatsApp, email, LinkedIn, Instagram DM and phone opener drafts. Copy and log the outreach; the app does not send messages.
- **Follow-up tasks:** due dates, task types, related prospect, completion, overdue/today filters and calendar (`.ics`) export.
- **Proposals:** track the service, scope, fee, currency, status, sent date and validity date.
- **Reports:** pipeline stages, website status, industry mix, task completion, proposal and activity counts.
- **Local-first storage:** browser IndexedDB; PWA shell caching; no analytics, tracking pixels or third-party CRM account.
- **Backups and portability:** full JSON backup/restore, prospect CSV, report export and an archive option.
- **Keyboard shortcuts:** `/` focuses global search; `Ctrl/⌘ + N` adds a prospect; `Esc` closes a modal.

## Run it locally

1. Download and unzip this project.
2. Open the folder in a code editor, or serve it with a local static server.
3. For the simplest test, run `python -m http.server 8000` from the project folder and open `http://localhost:8000`.
4. Use the app to add a prospect. It saves to this browser's local IndexedDB.

Opening `index.html` directly with `file://` may work for basic testing, but service workers and installability require an HTTP(S) origin. Use GitHub Pages or a local server for the full PWA experience.

## Publish on GitHub Pages (free)

1. On GitHub, create a new **public** repository, for example `powers-assets-prospecting`.
2. Extract the ZIP on your phone or computer.
3. Upload the **contents** of this folder to the repository root. `index.html` must be at the root, not inside another nested project folder.
4. Commit the files to the `main` branch.
5. Open the repository's **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
7. Open the Pages URL GitHub provides. On Android Chrome, use the browser menu → **Install app** or **Add to Home screen**.

GitHub's menus can change slightly, but the repository root and Pages source must point to this project's `index.html`.

## First-time setup

1. Open **Settings & data** and confirm your workspace name, business name, contact details, currency and outreach signature.
2. Open **Maps research**. Choose an industry and an area, then open the Google Maps search.
3. Open a business listing in Maps and copy its share link. Return to the app and paste it into **Capture from Maps**.
4. Verify the business name, address and phone. Add the website link if one is publicly available.
5. Set website status accurately:
   - **Verified no website:** only after checking more than the empty Maps website field, such as Google Search, social profile bio, directory listings and business-owned pages. Add the checked date.
   - **Has website:** record the actual website URL.
   - **Not verified:** use this when you have not confirmed either way.
6. Save a research note, set a priority and create a next action or dated follow-up.
7. For businesses with websites, open the site and run a structured audit. Record only issues you observed and keep recommendations in their own field.
8. Use the outreach draft as a starting point, personalise it and log the contact. Respect the Do not contact flag.

## Google Maps: what this app can and cannot do

The free version does **not** read every Google Maps result automatically. It generates a search URL and lets you capture the listing link/details that you choose. This avoids fragile scraping and avoids treating search results as a source that can be bulk-copied into a private database without checking the applicable terms.

A future official Google Places integration can be added as a separate provider module. It should include a server-side API proxy, field masks, usage quotas, budget alerts, attribution, and Google Maps Platform storage/caching compliance. Google documents restrictions on caching or storing Maps content and identifies Place IDs as an exempt identifier. See the official links below.

## Data, privacy and backups

- Records live in IndexedDB for the browser profile and device where you use the app.
- GitHub Pages hosts the application files only. It does **not** host or sync your prospect records.
- Clearing browser site data, switching browser profiles/devices, or losing the phone can remove access to your local records.
- Export a JSON backup regularly. Store it in a secure location such as your private Google Drive. The app shows a reminder after more than 14 days since the last backup export.
- A JSON backup contains prospect names, business contact details, notes, activity history, follow-up tasks and proposal information. Protect it appropriately.
- Do not store passwords, payment card information, private personal data, or information you do not have a legitimate business reason to retain.
- No app data is sent to Powers Assets, GitHub, or an analytics provider by this code. External links open only when you choose them.

## Updating the app safely

1. Download a fresh backup from **Settings & data**.
2. Upload the updated project files to the same GitHub repository, replacing the old app files.
3. Keep your repository's `index.html` at the root.
4. Refresh the app. If an older version is still cached, fully close and reopen it or clear the website cache (do not clear site data unless you have a backup).
5. If needed, use **Restore / import backup** to restore your records.

The service worker caches the app shell only. It does not delete or overwrite IndexedDB records when the shell cache is updated.

## Future integrations (planned, not active)

The app is deliberately split between business logic, storage, and UI so integrations can be added without rebuilding the prospecting workflow:

1. Official Google Places provider with compliance and quota controls.
2. Secure cloud database and user authentication for multi-device sync / team members.
3. Gmail and Google Calendar integrations for approved email and meeting workflows.
4. WhatsApp Business provider integration where eligible and approved.
5. Website crawler / audit service with explicit user-triggered checks and rate limits.
6. AI research assistant that cites sources, labels uncertain inferences, suggests services and drafts outreach for human review.
7. Proposal PDF generation, e-signature and client project handoff.

Do not put paid API keys or secret credentials in `app.js`, `index.html`, or any public GitHub repository. A future integration requiring secrets must use a secure backend or serverless function with access controls.

## Official references

- [Google Maps Platform — Places API policies](https://developers.google.com/maps/documentation/places/web-service/policies)
- [Google Maps Platform — Places API usage and billing](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing)
- [Google Maps Platform — Pay-as-you-go pricing](https://developers.google.com/maps/billing-and-pricing/pay-as-you-go)
- [GitHub Pages documentation](https://docs.github.com/en/pages)

## Project structure

```text
powers-assets-prospecting/
├── index.html
├── styles.css
├── app.js
├── manifest.webmanifest
├── sw.js
├── assets/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── pa-mark.svg
├── docs/
│   ├── ROADMAP.md
│   ├── SECURITY-AND-DATA.md
│   ├── HOSTING-AND-CLOUD-SYNC.md
│   └── QA-CHECKLIST.md
├── .nojekyll
├── .gitignore
├── LICENSE
└── README.md
```
