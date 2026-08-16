# SaaS Subscription Management Platform

Production-ready starter SaaS platform using Next.js, Node.js, PostgreSQL and Stripe.

## Included
- JWT authentication
- Admin/user RBAC
- Subscription plans
- Stripe Checkout + Billing Portal
- Stripe webhook handling
- Invoice history
- Usage analytics
- Admin plan management
- PostgreSQL + Prisma
- Docker Compose
- GitHub-ready monorepo

## Quick start

1. Copy environment files:
```bash
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env.local
```

2. Start PostgreSQL:
```bash
docker compose up -d postgres
```

3. Install:
```bash
npm install
```

4. Generate Prisma client and migrate:
```bash
npm run db:generate
npm run db:migrate
npm run db:seed
```

5. Run:
```bash
npm run dev
```

Web: http://localhost:3000
API: http://localhost:4000

## Stripe
Create Stripe Products/Prices and set their IDs in the database or seed file. For local webhooks:
```bash
stripe listen --forward-to localhost:4000/api/stripe/webhook
```

Set `STRIPE_WEBHOOK_SECRET` from Stripe CLI.

## Demo admin
After seeding:
- Email: admin@example.com
- Password: Admin123!

Change this immediately outside development.
