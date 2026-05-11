# Economy and Trade Services QA Dashboard

Minimal Next.js App Router QA/editing dashboard for the Economy and Trade services dataset.

This clean project includes:

- `data/Economy and trade.xlsx`
- `data/economy_and_trade_services.json`
- 87 cleaned service records
- Services with `cancelled` in the filename removed
- Postgres persistence through `DATABASE_URL`
- Autosave edits
- Save button for validation
- Export corrected JSON button

## Run locally

```bash
npm install
cp .env.example .env.local
```

Add your Neon/Postgres URL to `.env.local`:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST/DATABASE?sslmode=require"
```

Run:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

API test:

```text
http://localhost:3000/api/database
```

## Convert Excel seed again

Only needed if you replace the Excel file:

```bash
npm run convert:excel
```

## Deploy

1. Push this project to GitHub.
2. Import the GitHub repo into Vercel.
3. Create/connect Neon Postgres.
4. Add `DATABASE_URL` in Vercel Environment Variables.
5. Redeploy.
6. Test `/api/database`.
