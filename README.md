# Budget Tracker

A mobile-friendly monthly budget tracker — a single-page PWA with no build step and no dependencies.

**Features**

- Checklist budget: tick items as payments are made; items with subtasks (e.g. Fees → school, Qari Sahib, Sipara) complete automatically when every subtask is checked
- Record **every payment** against an item or subtask — part payments add up, the item ticks itself once the budget is covered, and over/under budget is tracked per item and in the totals
- Header shows what **should still be in the account** (budget less everything actually paid and all extras), split into still-to-pay and saved
- Quick expense entry: amount + reason straight into an unfiled **Extra expenses** list, then drag an expense by its handle onto any budget item to file it there (tap-to-file fallback for non-drag use)
- Extra-expense logging against any category, with a running "extra spent" total
- Report view: budget vs paid vs difference per item, extras breakdown and out-of-pocket total — for the current month and any saved month
- Month archiving: starting a new month saves the finished month exactly as it was — checkmarks, extras and totals — browsable any time in a view-only history
- Edit any item or subtask (name, amount, note) and reorder items with move up / down
- Light / dark blue theme with a one-tap toggle (follows system preference by default)
- Installable on the home screen (web app manifest + icons) and works offline after first load (service worker)

- Backup and restore via a JSON file — also the way to move data between devices

**Privacy:** all data is stored in the browser's localStorage on the user's own device. Nothing is sent anywhere.

**Hosting:** plain static files — deploy the repo root on Vercel, Netlify or GitHub Pages with zero configuration.

| File | Purpose |
|---|---|
| `index.html` | The entire app (markup, styles, logic) |
| `sw.js` | Service worker — offline caching |
| `manifest.json`, `icon-*.png` | Install metadata and app icons |
