# Fresh Home — Chores & Pantry Tracker

A single-file, static HTML app (Frutiger Aero style, mobile friendly) that tracks:

- **Chores** — how often each needs doing, when it was last done, what's overdue.
- **Pantry & supplies** — purchase history per item, last bought, usual restock interval.

Data is stored in an Excel workbook in OneDrive (sheets: `Chores`, `ChoreLog`, `Items`, `Purchases`) via Microsoft Graph. Without sign-in it runs locally in the browser, with `.xlsx` import/export in Settings.

## Setup
1. Serve `index.html` over `https://` or `http://localhost` (e.g. GitHub Pages).
2. In Entra, add the page URL as a redirect URI under the **Single-page application** platform. Delegated permissions: `Files.ReadWrite`, `User.Read`.
3. Open the app, go to ⚙ Settings, and enter the client ID and the workbook path in OneDrive.
