
# Electronics Marketplace (MVP)

Online-only, electronics-only marketplace scaffold (Next.js 14 + TypeScript + Tailwind + Prisma + PostgreSQL).

## Features
- Home, Search (faceted), PDP
- API routes for products & search
- Prisma data models for Users/Brands/Products/SKUs/Orders
- Seed script with a few brands and SKUs
- Clean, modern UI

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Set env:
```
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DB?schema=public"
```
Create a `.env` file in project root with the `DATABASE_URL`.

3. DB setup:
```bash
npm run db:push
npm run seed
```

4. Dev:
```bash
npm run dev
```

Open http://localhost:3000

## Notes
- This is an MVP scaffold. Extend with Cart, Checkout, Auth, Admin, and RMA flows next.
- Images use a placeholder. Replace with real assets in `/public`.
