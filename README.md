<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="DoIt icon"></p>

<div align="center">

# DoIt!

An events web app: publish events, find them, and get tickets.

[What it does](#what-it-does) · [How it works](#how-it-works) · [Run it](#run-it)

</div>

## What it does

- Browse events, search by title and filter by category.
- Create, edit and delete your own events, with image upload.
- Get free tickets or pay with Stripe Checkout.
- See your tickets and the events you organise on your profile.
- Organisers can view an event's orders and search them by buyer.

## How it works

1. Sign in with Clerk; a webhook mirrors the user into MongoDB.
2. Create an event, or open one and choose **Get Ticket** or **Buy Ticket**.
3. Stripe Checkout handles the order, and its webhook records it.

Built with Next.js 15, React 19, TypeScript, MongoDB (Mongoose), Clerk, Stripe, UploadThing, Tailwind CSS and shadcn/ui.

## Run it

Create `.env.local` with:

```
MONGODB_URI=
NEXT_PUBLIC_SERVER_URL=http://localhost:3000
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
WEBHOOK_SECRET=
UPLOADTHING_TOKEN=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
```

```bash
pnpm install
pnpm dev
```

Open <http://localhost:3000>. The Clerk and Stripe webhooks are at `/api/webhook/clerk` and `/api/webhook/stripe`.
