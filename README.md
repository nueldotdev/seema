# Seema

A quiet place for curious minds: save a thought in a few seconds, then get a researched digest by email the next morning.

## Architecture

- **Vercel** hosts the Vite PWA and Node.js API functions in `api/`.
- **Supabase** provides Postgres, Auth, and row-level security. No Supabase Edge Functions are required by the current app.
- **Tavily Search** supplies research sources, **Gemini** writes explanations, and Gmail SMTP sends authentication emails, digests, and reminders.
- Signed-out visitors see a public landing page; sign-in and account creation use the same passwordless email link flow.

## Local development

1. Install Node.js 20.19+ and run `npm install`.
2. Copy `.env.example` to `.env.local`; fill in the client variables and server-only variables described below.
3. Run `npx vercel login` and `npx vercel link` once, then use `npm run dev:vercel` to run the PWA and Vercel API functions together locally. `npm run dev` starts only Vite, so `/api/*` backend routes will not be available in that mode.
4. In Supabase **Authentication → URL Configuration**, allow your local Vercel dev URL (usually `http://localhost:3000`) and the deployed app URL.

The browser only receives `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. Never use a `VITE_` prefix for the Supabase secret key or any provider credentials.

### Local demo without sign-in

For a UI demo without Supabase credentials, set `VITE_LOCAL_DEMO=true` in `.env.local` and run `npm run dev` (Vite). Open `/` for the public landing page and choose **Explore local demo** to enter the capture flow. This works only on `localhost`/`127.0.0.1` in development mode; it is disabled in production builds and on deployed hosts. Demo captures, settings, and sample digests are stored only in that browser's local storage. Research previews are illustrative and do not call AI providers or send emails. Remove the setting or set it to `false` to return to normal sign-in.

## Supabase setup

Apply the migrations in order. If the initial schema was already run in the Dashboard, make sure the CLI migration history is repaired before pushing new migrations:

```sh
npx supabase link --project-ref <project-ref>
npx supabase migration list --remote
# Only if the initial schema was already run in SQL Editor but is missing from remote history:
npx supabase migration repair --status applied 20261114000000 --remote
npx supabase db push
```

`20261115090000_disable_supabase_cron.sql` disables the old Supabase `pg_cron` dispatcher, so it does not continue calling the retired Edge Functions. Apply this migration **before enabling the replacement external schedule** to avoid duplicate digest emails. The existing schema migration creates the tables and owner-scoped RLS policies.

`20261117103000_email_preferences_and_suggestions.sql` adds the per-user email opt-out and the RLS-protected suggestions table. `20261119180000_digest_followups_and_history_delete.sql` and `20261119220000_followups_per_capture.sql` add per-capture discussions, a database-enforced limit of 10 questions per capture, and owner-only delete policies for history and discussion turns. Apply all migrations to the linked remote project before deploying code that uses these features. Suggestions can be reviewed from the Supabase Dashboard; users can submit only their own and cannot read other submissions.

Create a Supabase **secret API key** in Project Settings → API Keys. It is a backend credential, not a browser key.

### Authentication email delivery

Supabase Auth continues to create and verify sign-in links. Its Send Email Hook sends authentication emails through Gmail SMTP, the same transport used for digests and reminders.

1. Use a Gmail account with 2-Step Verification enabled and create an App Password in the Google Account security settings. For Google Workspace accounts, the administrator must allow App Passwords.
2. Set `GMAIL_SMTP_USER` to that account's full email address and `GMAIL_SMTP_APP_PASSWORD` to its App Password in Vercel and local `.env.local`.
3. In Supabase **Authentication → Hooks**, create a **Send Email** hook and configure its URL as `https://YOUR_APP_URL/api/auth/send-email`.
4. Copy the generated hook secret (the complete `v1,whsec_...` value) into Vercel as `SEND_EMAIL_HOOK_SECRET`, then redeploy.
5. Enable the hook in Supabase. Keep the Email provider enabled, and use the hook rather than Supabase’s built-in email sender.
6. Test a new sign-in and confirm the email arrives from the Gmail account configured for Seema.

The endpoint verifies Supabase’s signed webhook request before sending. Supabase still enforces per-address and IP-based auth protections; this changes the email-delivery limit, not those protections. Gmail also enforces its own SMTP sending limits. Remove the old Google OAuth client and refresh-token variables from Vercel; email delivery no longer uses them.

## Vercel environment variables

Add these in **Vercel → Project → Settings → Environment Variables**. For local `vercel dev`, put them in the ignored `.env.local` file.

| Variable | Purpose |
| --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL used by the PWA |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase publishable key used by the PWA |
| `SUPABASE_URL` | Same project URL, for server API functions |
| `SUPABASE_SECRET_KEY` | Supabase secret API key; server-only. `SUPABASE_SERVICE_ROLE_KEY` is accepted as a legacy alternative |
| `TAVILY_API_KEY` | Tavily web search |
| `GEMINI_API_KEY` | Gemini text generation |
| `GEMINI_MODEL` | Model identifier, e.g. `gemini-2.5-flash` |
| `GMAIL_SMTP_USER` | Full Gmail address used for SMTP authentication and the sender |
| `GMAIL_SMTP_APP_PASSWORD` | Google App Password for SMTP; server-only |
| `SEND_EMAIL_HOOK_SECRET` | Supabase Send Email Hook signing secret; server-only |
| `CRON_SECRET` | Random bearer secret protecting the scheduled endpoint |
| `MARK_READ_SECRET` | Separate random HMAC key for signed read links |
| `APP_URL` | Public app origin, e.g. `https://your-project.vercel.app`, without a trailing slash |

Generate separate values for `CRON_SECRET` and `MARK_READ_SECRET`:

```powershell
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Set `APP_URL` to the Vercel deployment origin and add that origin to Supabase Auth's allowed redirect URLs. Gmail SMTP uses implicit TLS on port 465. The SMTP password should be an App Password, not the account's regular password.

## Deploy and schedule

Connect the repository to Vercel and deploy. Vercel builds the Vite app and automatically deploys the Node API functions from `api/`. Deploy again after changing environment variables.

Vercel's Hobby plan only allows a cron to run once per day, but Seema checks individual time zones and delivery times every 15 minutes. Configure an external scheduler (for example cron-job.org) to call:

```text
GET https://YOUR_APP_URL/api/cron/run-daily
```

Set its `Authorization` header to `Bearer <the same CRON_SECRET from Vercel>` and run every 15 minutes. The endpoint processes due digests and reminders; requests without the matching secret are rejected. An eligible digest sends an actual email.

## Product notes

- The PWA shell is cached for quick opens. Signed-in users can save captures offline; they are stored in that browser under the signed-in user and sync to Supabase when a connection returns. Keep the app's local browser storage to preserve any captures that have not synced yet.
- Android Share Target prefills the capture field.
- The History page lists researched topics in pages of 25, supports searching and deleting saved topics, and includes standalone results as well as digest entries. `/topics` redirects to `/history`.
- A light/dark appearance preference is available in Settings and saved in the current browser.
- The Queue page keeps pending thoughts available across visits and lets each thought be researched independently through the authenticated `/api/research-capture` endpoint. Standalone results appear in History.
- Digests are the email-oriented daily bundle. They are paginated 20 at a time and are hidden from users who opt out of email; those users can research captures into History directly. Existing digest data is retained.
- At the configured local time, the scheduler researches only that local day's pending captures saved before the cutoff. Email-enabled users receive a dated digest; users who opted out get standalone History entries instead. Captures saved afterward are handled the next day, while older pending captures remain in Queue for individual research. The scheduler retries older ready digests that have not been emailed, sending their saved content rather than rebuilding them from newer captures. The external scheduler must call `/api/cron/run-daily` every 15 minutes.
- “Research … now” researches today's pending captures and opens the results immediately. Email-enabled users see a digest; users who opted out see their individual results in History.
- Each researched capture can be discussed on its own page, linked from History, capture results, and digest topics. Suggested or custom questions are answered using only that capture's saved explanation and sources (no new search or open-ended context); each capture allows at most 10 questions. Discussion turns can be deleted without resetting the question limit.
- Research is limited to three captures at a time to avoid exhausting provider quotas and function resources.
- Tavily supplies search results; Gemini uses their snippets to write explanations. Resource links are always mapped to Tavily-returned URLs.
- The scheduled function researches the current local day's eligible captures, sends one email digest, and reminds unopened digests after 24 hours.
- Users can disable scheduled digest and reminder emails in Settings; research and in-app results continue. The suggestion form stores submissions in `public.user_suggestions`, protected by row-level security.
- The `/api/research-now` route validates the signed-in Supabase user before accessing their data. `/api/mark-read` validates its HMAC link before marking the digest opened.

## Checks

Run `npm run typecheck` and `npm run build`.
