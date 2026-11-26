# R&B Serviços · Service Orders

A simple app (mobile and desktop) for an **R&B Serviços** consultant to log the field services performed for
**Localiza** and close each month with a PDF report to reconcile against the invoice.

## Features

- **Schedule** — the month's service orders grouped by day: vehicle, plate, service type, city, mileage, amount and
  status (Scheduled → Completed with one tap). Search by plate, vehicle or city.
- **Automatic pricing** — Removal R$ 40.00, Assistance R$ 80.00, Installation priced per order.
  Outside Pelotas: **R$ 2.00 per km driven** (round trip). When a previously visited city is chosen
  (e.g. Rio Grande), the mileage of the last trip is filled in automatically.
- **Monthly closing** — total receivable for the month (completed orders only), summary by service + travel, and a
  **branded PDF** (sample in `docs/exemplo-fechamento.pdf`).
- **Spreadsheet import** — accepts .xlsx or .csv with different columns and sheets: the app detects date, plate,
  vehicle, type, mileage, city, amount and order number on its own (adjustable by hand), shows a preview with the
  issues found in each row and never duplicates existing orders (same date, plate and service).
- **Settings** — price table, price per km, company data on the PDF (tax ID, phone, PIX key) and password change.
  Changing a price does not affect orders already registered.
- Installable as an app on the phone (Android: "Add to Home screen"; iPhone: Share → Add to Home Screen).

## Tech

`React` · `TypeScript` · `Vite` · `Node.js / Express` · `libSQL (SQLite / Turso)` · `jsPDF` · `Vitest` · `Render`

## Running locally

Requirement: Node.js 22 or later.

```bash
npm install
npm run dev
```

Open <http://localhost:3000>. On first access the app asks you to **create the login** (name, email and password).
With no configuration, data is stored in the `data/rb-servicos.db` file.

| Command | What it does |
|---|---|
| `npm run dev` | Server + UI with hot reload |
| `npm run build` / `npm start` | Production build |
| `npm test` | Tests for the pricing calculations |
| `npm run check` | Type checking |

## Deploying for free — Render + Turso

Render runs the app and Turso stores the database (Render's disk is wiped on every restart).

1. **GitHub**: push this folder to a repository (e.g. `rb-servicos`).
2. **Turso** (<https://app.turso.tech>, sign in with GitHub) → *Create Database* `rb-servicos`,
   region **AWS US East (Virginia)**. Copy the **URL** (`libsql://...`) and create a **non-expiring token**.
3. **Render** (<https://dashboard.render.com>) → **New + → Blueprint** → pick the repository.
   Render reads `render.yaml` and asks for `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`. **Apply**.
4. In about 5 minutes the app is live at `https://rb-servicos.onrender.com` (or a similar name). Open it and create
   the consultant's login.
5. Optional: on the free plan Render "sleeps" after 15 minutes without traffic (about 1 minute to wake up).
   To avoid it, create a monitor at <https://uptimerobot.com> for `https://YOUR-ADDRESS/api/health` every 5 minutes.

## Project structure

```
shared/   business rules and calculations (amounts in cents, total = service + km × price per km)
server/   Express + libSQL database (local file or Turso): login and API
src/      React UI + PDF (jsPDF)
public/   logo (logo.svg), PDF logo and app icons
scripts/  logo generator (optional)
```

## Logo

The logo was redrawn as a vector from the embroidered original (car in a red stroke + "R&B Serviços").
The `scripts/make-logo.mjs` script generates `public/logo.svg`, `public/logo-pdf.png` and the icons; to run it again:

```bash
cd scripts
npm install opentype.js@1.3.4 sharp@0.34.3 @fontsource/kaushan-script@5.2.5
node make-logo.mjs ../public
```
