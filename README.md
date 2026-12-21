# Lotbind

Lotbind helps financial advisors track equity and debt investments, monitor systematic investment plans (SIPs) and prepare PDF statements for clients. It records transactions for reporting. It cannot place orders or initiate bank debits.

## What advisors can do

- Search clients, review their holdings and record purchases, SIP contributions and redemptions.
- Track upcoming instalments, pause or resume plans and mark reminders as read.
- Review net invested capital, current value, gains, asset allocation and historical snapshots.
- Compare absolute returns, XIRR and CAGR. XIRR accounts for dated cash flows. CAGR applies to single-date investments without redemptions.
- Download a client statement in INR. The reporting period filters transactions while the valuation covers the full portfolio.

## Project structure

- [Client](client/src) contains the React and Vite app, Tailwind styles, Recharts charts and English and Hindi interface text.
- [Server](server/src) contains the Express API, advisor authentication, portfolio calculations, scheduled reminders and [PDF renderer](server/src/reports).
- [Prisma](server/prisma) contains the PostgreSQL schema, migrations and sample data.
- [Tests](server/tests) cover calculations, API access and reports.

## Local setup

Use Node.js 24, npm and a dedicated local PostgreSQL database. Run the following commands from the repository root on a fresh checkout.

```sh
cp server/.env.example server/.env
cp client/.env.example client/.env
npm ci --prefix server
npm ci --prefix client
```

Set `DATABASE_URL` and a private `JWT_SECRET` in `server/.env`. The [server example](server/.env.example) and [client example](client/.env.example) list the remaining settings.

For a new development database, apply the current schema from the server directory. The checked-in migrations alone do not yet include the plan type and trail commission fields.

```sh
cd server
npx prisma db push
```

**Optional sample data** — `npm run prisma:seed` in `server/` clears existing records before inserting the sample dataset. Use it only with a disposable database.

Start each process in a separate terminal from the repository root.

```sh
npm run dev --prefix server
npm run dev --prefix client
```

Open [Lotbind](http://localhost:5173) and check [API health](http://localhost:5000/api/health). The server also runs the daily SIP reminder job.

## Checks

```sh
npm run lint --prefix client
npm run build --prefix client
npm test --prefix server
```

The integration tests use a seeded test database. PDF tests require Poppler's `pdftotext` on the system path.

## Interface and data conventions

- Keep client contact details off shared dashboard views. Scope portfolio data to the signed-in advisor.
- Use [the shared theme](client/src/index.css) and [Lotbind assets](client/public/lotbind). Align financial figures to the right with tabular digits. Keep long investment names readable.
- Check keyboard navigation, visible focus, chart alternatives and WCAG AA contrast in both themes. Verify layout in English and Hindi on desktop and mobile.
- Use UTC for dates and Indian digit grouping for rupees. Keep the original precision for units and prices. Flag missing prices and show only recorded snapshots.

## Deployment

The frontend runs on Vercel and the API runs on Railway. Keep database credentials and JWT secrets on the server.

| Service | Configuration |
| --- | --- |
| Railway | Use `server` as the root, `npm start` to run the API and `/api/health` for health checks. Configure PostgreSQL, `JWT_SECRET`, `NODE_ENV=production` and `CLIENT_URL` with the allowed frontend origin. |
| Vercel | Use `client` as the root, `npm run build` as the build command and `dist` as the output directory. Set `VITE_API_BASE_URL` to the public API address including `/api`. [Routing rules](client/vercel.json) handle direct page visits. |

[render.yaml](render.yaml) provides an alternative deployment blueprint for Render.

## Database Schema Overview

The [Prisma schema](server/prisma/schema.prisma) uses PostgreSQL decimals with two places for currency amounts, six for units and four for NAV and prices.

| Model | Table | Key Relationships & Notes |
| --- | --- | --- |
| `User` | `users` | Financial advisor account (`email` unique, `passwordHash` bcrypt) |
| `Client` | `clients` | Belongs to `User` (`advisorId`), unique `(advisorId, email)` |
| `Asset` | `assets` | Master asset metadata (`EQUITY` \| `DEBT`, `assetType`) |
| `Investment` | `investments` | Belongs to `Client` and `Asset`, optional folio number, plan type and trail commission rate |
| `Transaction` | `transactions` | Immutable append-only `PURCHASE` / `SIP` / `REDEMPTION` ledger |
| `SIPPlan` | `sip_plans` | Belongs to `Client` & `Investment` (`WEEKLY` / `MONTHLY` / `QUARTERLY`) |
| `AssetPrice` | `asset_prices` | Historical/latest NAV per `Asset` (`unique(assetId, priceDate)`) |
| `PortfolioSnapshot` | `portfolio_snapshots` | Historical portfolio valuations per `Client` (`unique(clientId, snapshotDate)`) |
| `SIPReminder` | `sip_reminders` | Scheduled advisor reminders (`unique(sipPlanId, dueDate)`) |

## API Overview

| Method & Path | Auth | Description |
| --- | --- | --- |
| `GET /api/health` | Public | API & PostgreSQL connectivity check |
| `POST /api/auth/register` | Public | Register new advisor account |
| `POST /api/auth/login` | Public | Authenticate advisor and issue JWT |
| `POST /api/auth/logout` | JWT | Advisor logout confirmation |
| `GET /api/auth/me` | JWT | Current advisor profile |
| `GET /api/dashboard` | JWT | Advisor dashboard KPIs, charts, reminders & recent activity |
| `GET /api/clients` | JWT | List/search advisor's clients (`?search=`) |
| `POST /api/clients` | JWT | Create client |
| `GET /api/clients/:id` | JWT | Client details, holdings & transaction history |
| `PUT /api/clients/:id` | JWT | Update client details |
| `DELETE /api/clients/:id` | JWT | Delete client |
| `GET /api/clients/:id/performance` | JWT | Net invested, value, absolute return, CAGR, XIRR & allocation |
| `GET /api/clients/:id/allocation` | JWT | Client-specific Equity vs Debt allocation |
| `GET /api/clients/:id/report` | JWT | Downloadable PDF performance report (`application/pdf`) |
| `GET /api/investments` | JWT | List/search/filter/sort advisor investments |
| `POST /api/investments` | JWT | Create investment holding |
| `GET /api/investments/:id` | JWT | Individual investment details & ledger |
| `PUT /api/investments/:id` | JWT | Update investment metadata (preserves transactions) |
| `DELETE /api/investments/:id` | JWT | Delete a holding |
| `GET /api/investments/:id/transactions` | JWT | List transactions for one holding |
| `POST /api/investments/:id/transactions` | JWT | Record a transaction for one holding |
| `GET /api/transactions` | JWT | List/search/filter/sort advisor transactions |
| `POST /api/transactions` | JWT | Record `PURCHASE`, `SIP`, or `REDEMPTION` |
| `GET /api/sips` | JWT | SIP dashboard, plans list, upcoming dates & reminders |
| `POST /api/sips` | JWT | Create SIP plan |
| `GET /api/sips/:id` | JWT | SIP plan details, schedule & SIP transaction history |
| `PUT /api/sips/:id` | JWT | Update SIP plan |
| `PATCH /api/sips/:id/status` | JWT | Pause, resume, or complete SIP plan |
| `DELETE /api/sips/:id` | JWT | Delete a SIP plan |
| `GET /api/sips/reminders` | JWT | List advisor's persisted SIP reminders |
| `POST /api/sips/reminders/check` | JWT | Trigger deduplicated due-SIP reminder check |
| `PATCH /api/sips/reminders/read-all` | JWT | Mark all reminders as read |
| `PATCH /api/sips/reminders/:id/read` | JWT | Mark reminder as read |
| `GET /api/allocation` | JWT | Advisor or client-filtered asset allocation (`?clientId=`) |
| `GET /api/performance` | JWT | Timeframe-filtered (`1M`, `3M`, `6M`, `1Y`, `ALL`) analytics |
