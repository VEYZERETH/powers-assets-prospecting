# Quality assurance checklist

Use this checklist after each release and after changing browser/storage logic. Test with disposable sample records, not live prospect data.

## Core workflow

- [ ] App loads on the GitHub Pages URL and on a narrow Android screen.
- [ ] Add, edit, open, archive and restore a prospect.
- [ ] Verify that a blank website field remains **Not verified**.
- [ ] Mark **Verified no website** only after entering evidence; confirm the form rejects missing evidence.
- [ ] Add a website URL and confirm the status becomes **Has website**.
- [ ] Search and filter by name, industry, stage, website status and priority.
- [ ] Open Google Maps and Google Search links from the Maps research screen.
- [ ] Capture a Maps share URL and confirm the listing URL is retained.

## Duplicate safety

- [ ] Add the same business twice with the same phone and confirm a possible duplicate is flagged.
- [ ] Confirm different country-code phone numbers are not treated as identical merely because their last ten digits match.
- [ ] Review a suggested duplicate and choose **Not a duplicate**; confirm the dismissal is respected.
- [ ] Merge two sample records and confirm tasks, proposals and activity references are reassigned.
- [ ] Confirm website verification evidence and its checked date survive a merge.
- [ ] Export a JSON backup before testing merge or deletion behaviour.

- [ ] Compare fit scores against the visible reasons; confirm do-not-contact, Won, Lost and archived records score zero.
- [ ] Confirm the Fit score highest sort follows the calculated local score.
- [ ] Confirm audit templates default from industry and never create observed findings automatically.
- [ ] Confirm a Do not contact record produces a blocked outreach message.

## Sales workflow

- [ ] Create and complete a follow-up task.
- [ ] Mark a prospect Lost and confirm a reason is required and retained after export/import.
- [ ] Mark a prospect Nurture with a revisit date and confirm one linked Nurture review task is created or updated.
- [ ] Update a proposal twice and confirm earlier commercial versions remain visible.
- [ ] Draft outreach and confirm it does not send automatically.
- [ ] Create a proposal and move it through statuses.
- [ ] Check pipeline and reports against the sample records.
- [ ] Confirm Do not contact is visible and respected by outreach drafting workflows.

## Data resilience and privacy

- [ ] Export a JSON backup, then restore it into a disposable browser profile.
- [ ] Export and re-import a CSV with commas, quotes and line breaks in fields.
- [ ] Confirm records remain after refreshing and after the app shell updates.
- [ ] Confirm no real prospect backup or contact data is committed to the public repository.
- [ ] Test offline app-shell loading after the first successful online visit.
- [ ] Keep a second backup outside the device before clearing browser site data.

## Release checks

- [ ] Run `node --check app.js`.
- [ ] Confirm `index.html`, `styles.css`, `app.js`, `manifest.webmanifest` and `sw.js` are at the repository root.
- [ ] Confirm the service worker cache version changes when a release needs to invalidate stale cached assets.
- [ ] Update `CHANGELOG.md` and `docs/ROADMAP.md` for material changes.
