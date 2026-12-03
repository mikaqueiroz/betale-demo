# Betale — B2B collections management (demo)

A single-file web app for managing overdue B2B invoices: dashboards, a collections ladder by days overdue, a **Kanban board** for the collections team, message templates, losses tracking and monthly snapshots. Plain **HTML, CSS and JavaScript**, no framework and no build step.

> **This is a demo version.** All companies, tax IDs, invoices and amounts are **synthetic**, generated for this repository. The backend was replaced by an in-browser database, so the app runs without a server or login.

## Features

- **Dashboard:** total overdue, active and suspended clients, overdue ranges (1–30, 31–60, 61–90, 90+ days) and monthly targets.
- **By invoice and by client:** filterable tables, client detail with contract history and payment behavior.
- **Collections ladder:** each overdue invoice gets a stage and a suggested action according to days overdue (friendly reminder → notary protest → negotiation → suspension → retention → collection agency → provision → legal → write-off).
- **Collections Kanban:** 11 stages. A card's stage is decided by a status tag, never by moving it by hand; without a tag, the app suggests a stage from existing signals (legal status, churn risk, collection agency, payment promises) and falls back to days overdue. Drag and drop is a shortcut for the same tag.
- **SLA alerts:** clients without contact for more than 7 days get highlighted.
- **Message templates:** one per stage, with placeholders (`{{cliente}}`, `{{valor}}`, `{{dias}}`, `{{vencimento}}`) and an editable preview.
- **Losses and churn risk:** write-off tracking and churn signals per client.
- **Spreadsheet import and Excel export:** reads every sheet of an `.xlsx` file and picks the right one for each data type.
- **Built-in smoke tests:** a "Run tests" button checks that every screen renders and that the Kanban flow works (14 checks).
- **Responsive:** usable on mobile, with a swipeable Kanban.

## Running

Open `index.html` in a browser. That's it.

Data is stored in this browser's `localStorage`. **Restaurar Exemplo** resets the demo data.

## How the demo database works

In production the app talks to **Supabase (Postgres)**. For this demo, `createDemoClient()` implements the same small subset of the Supabase client the app uses (`from().select / insert / upsert / update / delete` with `eq`, `in`, `match`, `not`, `order`, `limit`, plus `auth`) on top of an in-memory store saved to `localStorage`. Swapping it back for `supabase.createClient(url, key)` restores a real backend without touching the rest of the code.

## Tech

| | |
|---|---|
| Front end | Vanilla HTML, CSS and JavaScript in a single file |
| Spreadsheets | SheetJS (`xlsx`) |
| Data | Supabase in production; in-browser demo store here |
| Hosting | Firebase Hosting (static) |

## Author

Built by [Mika Queiroz](https://github.com/mikaqueiroz).
