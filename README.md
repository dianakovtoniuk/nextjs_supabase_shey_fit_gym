# Shey.Fit

A gym membership web app where users buy subscription plans and admins manage them.

## Features

**Users**
- Sign up and sign in with Clerk
- Browse plans with monthly, quarterly, half-yearly and yearly pricing
- Pay with Stripe
- View profile and subscription history

**Admins**
- Create, edit and delete plans, including image uploads
- View users, customers and subscriptions
- Dashboard with user statistics

## Tech Stack

- Next.js 15 (App Router, Server Actions), React 19, TypeScript
- Supabase (PostgreSQL, Storage)
- Clerk (authentication)
- Stripe (payments)
- Tailwind CSS, Radix UI, shadcn/ui
- Zustand, React Hook Form, Zod

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Set environment variables

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

SUPABASE_URL=
SUPABASE_API_KEY=

NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
```

### 3. Set up Supabase

Create the following:

- Tables: `user_profiles`, `plans`, `subscriptions`
- A public storage bucket named `default`
- A database function named `users_reports` for the admin dashboard

The expected fields are described in `src/interfaces/index.ts`. `user_profiles` also needs a boolean `is_customer` column.

To grant admin access, set `is_admin` to `true` for a user in `user_profiles`.

### 4. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).
