# Excos Manager

An admin dashboard for managing an organisation's executives ("excos") across states, LGAs and wards, with separate roles for admins, moderators and members. Built with Next.js 14 (App Router, Server Actions) and Supabase (Auth + Postgres).

**Live:** [excos-manager.vercel.app](https://excos-manager.vercel.app)

<!-- Screenshot: add an image of the dashboard here -->

## Features

- **Email and password sign-in** with Supabase Auth; sessions are kept in cookies and refreshed by Next.js middleware.
- **Role-based access**: `admin`, `moderator` and `user` roles decide which pages, actions and navigation items each person sees.
- **Executives**: add, list, search and delete executives with their position, type, state, LGA and ward. Each entry records the moderator who created it.
- **Moderators and members**: admins create accounts directly (no sign-up flow) and set each person's role and status (`active` / `resigned`).
- **Data tables** with search, built on TanStack Table and shadcn/ui.
- **Forms** validated with React Hook Form and Zod.
- Light and dark themes, responsive layout with a mobile side navigation.

## Architecture

```mermaid
flowchart LR
    U["Browser"] --> MW["Next.js middleware<br/>refreshes Supabase session"]
    MW --> RSC["Server Components<br/>dashboard pages"]
    RSC --> SA["Server Actions<br/>excos, moderators, members"]
    SA -- "anon key + user cookies" --> SB[("Supabase<br/>Auth + Postgres")]
    SA -- "service-role key<br/>(admins only, server-side)" --> SB
```

- **Server Components** read the session and permissions before rendering, and redirect to `/auth` if the session is missing or expired.
- **Server Actions** do all reads and writes, so the browser never talks to the database directly.
- **Two Supabase clients**: a cookie-based client that acts as the signed-in user, and an admin client (service-role key) used only inside server actions, and only after the action checks the caller is an admin. It is needed for `auth.admin.createUser`, which can't run with the anon key.
- **Zustand stores** hold the current user and their permissions on the client for UI decisions such as showing admin-only navigation.

### Data model

| Table | Purpose |
| --- | --- |
| `executive` | Executives: name, gender, phone, position, type, state, LGA, ward, `moderator_id` |
| `moderators` | Moderator profiles (name, state) |
| `member` | Member profiles |
| `permissions` | Role and status for members |
| `permissions_mod` | Role and status for moderators |

## Design decisions & trade-offs

- **Admin-created accounts instead of open sign-up.** Every account is created by an admin through the Supabase admin API with the email pre-confirmed, so nobody can register themselves. The cost is that onboarding always goes through an admin.
- **Service-role key kept server-side.** It is read only in server actions (no `NEXT_PUBLIC_` prefix) and every admin action checks the caller's role first.
- **Role checks in the UI and in actions.** Hiding a button isn't security, so admin-only actions check the role again on the server.
- **Supabase over a custom backend.** Auth, Postgres and an admin API out of the box let one developer ship the whole product quickly; the trade-off is coupling to Supabase's client libraries and auth model.

### Known limitations

- **Roles live in `user_metadata`.** Supabase lets signed-in users edit their own `user_metadata`, so a determined user could change their role. The fix is to move roles to `app_metadata` (writable only with the service-role key) or a database table, and enforce them with Row Level Security policies.
- Editing an existing executive isn't implemented yet (the update action is a stub).
- No automated tests yet.

## Getting started

Prerequisites: Node.js 18+ and a Supabase project with the tables above.

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create `.env.local` with your Supabase project's values (Supabase → Project Settings → API). Never commit this file:

   ```dotenv
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SERVICE_ROLE_KEY=
   ```

3. In Supabase Auth, create your first user and set `{"role": "admin"}` in their user metadata.

4. Start the dev server and sign in at [http://localhost:3000/auth](http://localhost:3000/auth):

   ```bash
   npm run dev
   ```

## Tech stack

Next.js 14 (App Router, Server Actions) · TypeScript · Supabase (Auth, Postgres, `@supabase/ssr`) · Tailwind CSS · shadcn/ui · TanStack Table · React Hook Form · Zod · Zustand · Vercel
