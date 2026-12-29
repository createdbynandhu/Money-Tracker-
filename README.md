# ND Money — Prototype v0.1

Mobile-first, ad-free money tracker. Upload `index.html`, `sw.js`, `manifest.webmanifest`, and `icon.svg` to the root of a GitHub repo. In Render choose **Static Site**, connect the repo, leave Build Command blank (or `echo Ready` if required), and set Publish Directory to `.`. No server or package installation needed. After the first successful HTTPS load and service-worker cache completion, the app shell is intended to work offline. Test on your actual device before relying on this.

Start empty, or choose Explore sample data on Home. All data is stored in the current browser's local storage. JSON backups are unencrypted, so store them privately. Clearing browser data or changing URL/device can lose access to the records. Export a backup first. CSV export is for reporting; JSON is for full restore.

Included: manual income/expense entry, edit/delete, category charts, date filters, search, accounts, net worth, monthly budget, multiple separate local cashbooks, dark mode, export, backup/restore. No real sign-in, cloud sync, payment or bank integration, shared books, split settlement, or automated transaction capture. This is a prototype, not a production-ready financial service. Not tested on a real Android handset.
