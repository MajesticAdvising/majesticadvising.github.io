# GotSOL.app Feature Tracker

Large-print, read-only tracker of GotSOL.app (GSapp) fixes and features, based on the GotSOL Feature Status workbook v1.1 (Dec 16, 2026).

## Files

- `index.html`: the tracker page. Loads `tracker-data.json`; if that cannot load (for example when opened as a local file), it uses an inline copy of the same data.
- `tracker-data.json`: the item data, snapshot counts and workflow steps.

## Contents

- 14 GotSOL.app items: 7 P0, 6 P1, 1 P2, ordered by priority. Status on Dec 17, 2026 evening live verification (7:23-7:36 PM CT, checked against bca94d2): 0 Verified & Closed, 7 Reported Done, 7 Open (2.6.9 Donation Links moved back to Open: invalid donation addresses such as /donate/abc still show a Donate SOL page and QR). Status on Dec 18, 2026 after the Guil 'Workbook - P0' live check (9:17-9:33 AM CT, checked against 9711c908, deploy dpl_2a1hLPgL): 0 Verified & Closed, 9 Reported Done, 5 Open. P0 2.5.6/2.6.13 (pay page fee wording) and P0 2.12.1 (public marketplace) moved from Open to Reported Done: the public side is verified live, but closing needs a live payment or the merchant sign-in. 2.6.9 stays Open: the invalid donation address bug is fixed live in d73c2afe, but a donation payment is still untested.
- Workflow: 1. Track (Chuck maintains the priority list and acceptance criteria). 2. Report (Guil reports completion with a commit, PR, or GitHub Issue reference). 3. Verify (team independently tests against the objective acceptance criteria). 4. Close (Chuck records verification proof and closes the item).
- Status values: Open, Reported Done, Verified & Closed.
- GotSOL.app snapshot from v1.1 (102 components): Works 10, Claim-ready 4, Partly works 24, Broken 6.

## Updating

Edit `tracker-data.json`, then copy the same JSON into the `<script type="application/json" id="tracker-fallback">` block in `index.html` so the local-file fallback stays in sync.

## Accessibility

Body text is at least 24px (18pt) and headings at least 32px (24pt), black on white.
