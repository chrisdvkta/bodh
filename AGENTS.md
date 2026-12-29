# Bodh: notes for coding agents

A research network: members publish ideas, proposals and resources, discuss them, and run research projects. `README.md` covers features and local setup.

## Stack and layout

Next.js 16 (App Router, Cache Components), React 19, TypeScript, Tailwind 4, shadcn/ui on Base UI, Supabase (Postgres with row level security, Auth, Storage).

- `src/app/` routes: `(public)` for visitors, `(member)` for signed-in pages
- `src/modules/<feature>/` actions, queries and components per feature
- `src/proxy.ts` session refresh and members-only redirects
- `supabase/migrations/` schema and permission rules
- `supabase/tests/` permission tests

## Commands

`npm run db:start`, `db:reset`, `db:env`, `dev`. Before pushing: `npm run lint`, `npm run types`, `npm test`, `npm run build`. CI uses Node 22.

**Only run tests against the local database.** `npm test` reads `.env.local` and creates accounts with the secret key. If that file holds production values (for example after `vercel env pull`), tests write to the live site. Run `npm run db:env` first.

## Rules to keep

- Access control lives in the database (row level security). Test a change to it in `supabase/tests/`.
- The browser never holds the Supabase session: cookies are httpOnly and data goes through the server. Attachments upload straight to Storage with a signed URL.
- Add a new migration for schema changes. Never edit one that has been applied.
- Public pages are cached by tag. An action that changes public content must expire its tag.
- Keep the "Community feedback, not peer review" wording.

## Production

- Live at https://bodh-flame.vercel.app
- Vercel (Hobby), project `bodh`, functions in Mumbai (`bom1`, set in `vercel.json`).
- Supabase (free plan), added through the Vercel Marketplace, in Mumbai. Vercel holds the environment variables.
- **Pushing to GitHub does not deploy.** The Vercel project is not connected to the repository.
- The sample seed is not loaded in production. Never load it: its accounts share a public password.

### Deploy

From a clean clone, with access to the Vercel account that owns the project:

```sh
npx vercel login
npx vercel link --project bodh
npx vercel deploy --prod
```

Deploy from a clean clone because a command-line deploy uploads the folder, including files that are only ignored through `.git/info/exclude`.

### Database changes

Apply migrations before deploying code that needs them. The build reads public pages, so the database must be reachable.

```sh
npx vercel env pull .env.production.local --environment production
set -a; . ./.env.production.local; set +a
npx supabase db push --db-url "${POSTGRES_URL_NON_POOLING%%\?*}?sslmode=require"
rm .env.production.local
```

Do not pass `--include-seed`.

### Known limits

- No custom email sender, so email confirmation is turned off in production for now. Anyone can sign up with an address that is not theirs.
- No password reset, comment editing or task reordering.
- No backups and no security review. A free Supabase project pauses after a week without activity.

## Turning email confirmation back on

Supabase's built-in sender only reaches the project's own team, so connect a sender first. These steps are in the Supabase dashboard and have not been tried yet.

1. Pick a sender. Gmail with an app password needs no domain and suits a demo (use an account made just for this; it needs 2-Step Verification). A service such as Resend needs your own domain and suits real users.
2. **Authentication → Emails → SMTP Settings**: enter the sender. For Gmail: host `smtp.gmail.com`, port `465`, the full address as username, the app password as password.
3. **Authentication → Emails → Templates → Confirm signup**: point the link to
   `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email`
4. **Authentication → URL Configuration**: Site URL is `https://bodh-flame.vercel.app`.
5. Turn **Confirm email** on under **Authentication → Sign In / Providers**, then sign up with an address outside the Supabase team to test.

The account owner types the SMTP password into Supabase. Never put it in the repository.
