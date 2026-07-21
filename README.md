# Campus Hub — deployment guide

A Slack-style workspace for your college: channels, direct messages, and per-teacher
classes/attendance/gradebook/schedule/tasks. Backed by Supabase (Postgres + Auth +
realtime), deployable to Vercel or Netlify.

## Quick start (recommended)

Once you've created a Supabase project and run `supabase/schema.sql` in its SQL
Editor (step 1 below), you can skip most of the manual work:

```bash
bash setup.sh
```

It walks you through entering your Supabase URL/key, installs dependencies, offers
to run the dev server, commits and pushes to a GitHub repo you point it at, and can
deploy via the Vercel CLI — all with prompts, nothing silent. Safe to re-run any time.

---

## 1. Create the Supabase project

1. Go to https://supabase.com, sign up free, and create a new project.
2. Open **SQL Editor** → **New query**, paste the contents of `supabase/schema.sql`,
   and click **Run**. This creates all tables, the sign-up trigger, RLS policies, and
   turns on realtime for chat. There's no email-domain restriction — anyone with any
   email address (Gmail included) can create an account.
3. Go to **Project Settings → API**. Copy the **Project URL** and the **anon public**
   key for the next step.

## 2. Configure Supabase Auth settings

In the dashboard, under **Authentication**:

- **Providers → Email**: make sure Email is enabled. "Confirm email" is on by default —
  leave it on so people can't sign up with an email they don't control.
- **URL Configuration**: set **Site URL** to your deployed app's URL (you'll get this in
  step 5; for now you can put `http://localhost:5173` and come back to update it after
  deploying). Add the same URL under **Redirect URLs**. This is what the confirmation
  email link sends people back to.

## 3. Configure environment variables

```bash
cp .env.example .env
```

Fill in `.env`:

```
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-public-key
```

## 4. Install and run locally

```bash
npm install
npm run dev
```

Open the printed URL (usually http://localhost:5173). Create an account with a
college email address, check that inbox for the confirmation link, click it, then sign
in. Try two different accounts in two browser windows to see chat sync live.

## 5. Deploy

**Vercel**
1. Push this folder to a GitHub repo.
2. https://vercel.com → New Project → import the repo.
3. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as Environment Variables.
4. Deploy — you'll get a `your-project.vercel.app` URL.
5. Go back to Supabase → Authentication → URL Configuration and update **Site URL** /
   **Redirect URLs** to that real URL (confirmation links won't work until you do this).

**Netlify**
1. Push to GitHub → https://netlify.com → Add new site → Import an existing project.
2. Build command: `npm run build`, publish directory: `dist`.
3. Add the same two environment variables.
4. Deploy, then update Supabase's Site URL / Redirect URLs as above.

You can later point a custom domain (e.g. `hub.yourcollege.edu`) at the deployment from
that platform's domain settings — and update Supabase's URL settings again to match.

## How access control works now

- Sign-up requires a real email address (any provider — Gmail is fine) plus email
  confirmation, enforced by Supabase Auth — no more "type any name."
- Each teacher's classes/attendance/gradebook/tasks are private: row-level security
  only lets a user read or write their own `teacher_data` row.
- Channels and messages require a signed-in, confirmed account to read or post at all —
  anonymous visitors see nothing.
- A user can only ever post a message as themselves (`auth.uid() = author_id` is
  enforced in the database, not just the app), so no one can impersonate a colleague.

**One known gap**, noted in `schema.sql`: any signed-in teacher can technically query
any DM's `channel_key` if they somehow know both participants' user IDs — the current
policy allows all authenticated reads of the `messages` table for simplicity. If you
want DMs cryptographically locked to just the two participants at the database level,
say the word and I'll tighten that policy to parse and check the key.

## Local troubleshooting

- **Confirmation link goes to a broken page**: Site URL / Redirect URLs in Supabase
  don't match where the app is actually running. Update them to match exactly.
- **New sign-up has no profile / app hangs after confirming**: check the SQL Editor's
  **Logs** for errors from the `handle_new_user` trigger — usually means the schema
  script didn't fully run.

## Settings, channel management, and admin roles

Click the gear icon at the top of the sidebar to open Settings:
- **Profile tab** (everyone) — update your own display name and department.
- **Channels tab** (admins only) — create, rename, edit the topic of, or delete any
  channel. Deleting a channel also clears its message history.
- **Members tab** (admins only) — see every teacher who's signed up and promote or
  demote them as an admin.

**Who's an admin?** The very first person to ever sign up is made an admin
automatically (see the trigger in `schema.sql`), so there's always at least one.
Everyone after that starts as a regular member. Admins can promote others from the
Members tab. If you need to make someone admin by hand (e.g. you already had teachers
signed up before adding this), run in the Supabase SQL Editor:

```sql
update profiles set is_admin = true where name = 'Their Name';
```

This is enforced at the database level, not just hidden in the UI — the RLS policies
in `schema.sql` require `is_admin = true` for creating, renaming, or deleting a
channel, so it can't be bypassed by calling the API directly.
