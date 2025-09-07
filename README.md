### Chordly

A music library app built with Next.js, Supabase, Tailwind CSS, and Stripe. Chordly provides authentication, a personal library, and sleek UI to explore and manage song tracks.

## Tech Stack
- **Framework**: Next.js 15 (App Router)
- **UI**: React 19, Tailwind CSS 4, Radix UI Dialog
- **Auth & Data**: Supabase (+ auth helpers)
- **State**: Zustand
- **Payments**: Stripe
- **Tooling**: TypeScript, ESLint

## Getting Started

### Prerequisites
- Node.js 18.17+ (recommended: 20+)
- npm (comes with Node)
- Supabase project (URL + anon/public key)
- Stripe account (for payments, optional during local dev)

### 1) Install dependencies
```bash
npm install
```

### 2) Configure environment variables
Create a `.env.local` file in the project root with:
```bash
# Supabase (required)
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Stripe (optional locally; required for payments)
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
```

Notes:
- Keys should correspond to your Supabase project.
- If not using payments yet, you can omit the Stripe variables locally.

### 3) Run the app
```bash
npm run dev
```
Visit `http://localhost:3000`.

## Available Scripts
- `npm run dev`: Start the development server
- `npm run build`: Create a production build
- `npm run start`: Run the production server
- `npm run lint`: Run ESLint

## Project Structure
```text
app/
  (site)/
    page.tsx           # Landing/home
  layout.tsx          # Root layout
  globals.css         # Global styles
components/           # Reusable UI components (Header, Sidebar, Modals, etc.)
hooks/                # Custom React hooks (auth modal, user)
providers/            # Context and provider setup (Supabase, Modal, Toaster, User)
public/               # Static assets
types.ts, database.types.ts
```

Key components and providers:
- `providers/SupabaseProvider.tsx`: Supabase client and session context
- `providers/UserProvider.tsx`: User/session hydration
- `providers/ModalProvider.tsx`: Centralized modal handling (e.g., `AuthModal`)
- `components/AuthModal.tsx`: Sign in/sign up via Supabase
- `components/Sidebar.tsx`, `components/Header.tsx`: App chrome

## Supabase Setup (Quick Guide)
1. Create a project at `https://supabase.com`.
2. Copy your Project URL and anon key into `.env.local`.
3. Enable Email/Password auth (or providers you want) in Authentication settings.
4. If you have tables or RLS policies, apply them via the Supabase SQL editor as needed.

## Stripe Setup (Optional)
1. Create a Stripe account and get test keys.
2. Put keys in `.env.local`.
3. If you later add webhooks, configure a webhook endpoint and run the Stripe CLI in dev.

## Styling
- Tailwind CSS v4 is used for utility-first styling.
- Global styles live in `app/globals.css`.

## Linting & Type Safety
- ESLint is configured via `eslint.config.mjs`.
- TypeScript types live alongside code; shared types in `types.ts` and `database.types.ts`.

## Deployment
- Recommended: Vercel.
  - Set the same environment variables in your Vercel project settings.
  - After deploying, verify Supabase auth callbacks and any Stripe webhooks if used.