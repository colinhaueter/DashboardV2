# DashboardV2
DashboardV2Code
[README.md](https://github.com/user-attachments/files/29168311/README.md)
# ApexWealth — Getting to Beta (step by step)

This guide takes you from these files to a live website where you can send people a
link, they sign in with their email, and each person gets their own private dashboard.

You'll use three free services. In plain terms:

- **GitHub** — stores your code online (a filing cabinet for the project).
- **Supabase** — handles logins and saves each person's data (the lock + the database).
- **Netlify** — turns the code into a live website at a real URL (the front door).

Take it one section at a time. Total time the first time through: about 60–90 minutes.

> **Important before real client data:** for the beta, use demo or your own data.
> Storing real client financials under logins triggers Prudential/LPL data-handling
> and supervision rules — clear that with your compliance team before inviting actual
> clients. Nothing here is a substitute for that review.

---

## Part 0 — One-time installs and accounts

1. **Install Node.js.** Go to https://nodejs.org and download the "LTS" version. Run the
   installer, click through the defaults. (This lets you test the app on your own computer.)
2. **Install GitHub Desktop.** Go to https://desktop.github.com and install it. This lets
   you put code online without typing any commands.
3. **Create free accounts** (use the same email for sanity):
   - GitHub: https://github.com/signup
   - Supabase: https://supabase.com → "Start your project"
   - Netlify: https://app.netlify.com/signup → choose "Sign up with GitHub" (links them).

---

## Part 1 — Put the project on your computer

1. Download the project zip I provided and **unzip it**. You'll get a folder named
   `apexwealth-app` containing `package.json`, `src/`, and so on.
2. Move that folder somewhere easy to find, like your Documents folder.

---

## Part 2 — Set up Supabase (logins + database)

1. In Supabase, click **New project**. Give it a name (e.g. "apexwealth"), set a database
   password (save it somewhere), pick the closest region, and create it. Wait ~2 minutes.
2. In the left sidebar, open **SQL Editor** → **New query**.
3. Open the file `supabase/schema.sql` from the project in any text editor, copy **all** of
   it, paste it into the query box, and click **Run**. You should see "Success."
   (This creates the table that stores each person's dashboard, with security so people can
   only ever see their own data, plus a private bucket for uploaded files.)
4. Go to **Project Settings** (gear icon) → **API**. You'll see two values you need next:
   - **Project URL** (looks like `https://abcd1234.supabase.co`)
   - **anon public** key (a long string). *Only the "anon public" one — never the "service" key.*
5. Go to **Authentication** → **Providers** and make sure **Email** is enabled
   (it is by default). No password setup needed — we use email sign-in links.

Leave Supabase open; you'll set one more thing (the website address) after Netlify in Part 6.

---

## Part 3 — Test it on your own computer (recommended)

1. In the project folder, find `.env.example`. Make a copy of it named exactly **`.env`**
   (just `.env`, no `.example`).
2. Open `.env` in a text editor and paste your two Supabase values:
   ```
   VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=your-long-anon-public-key
   ```
3. Open a terminal **in the project folder**:
   - Windows: open the folder, click the address bar, type `cmd`, press Enter.
   - Mac: right-click the folder → "New Terminal at Folder" (or open Terminal and
     `cd` into it).
4. Run these two commands (type the first, wait for it to finish, then the second):
   ```
   npm install
   npm run dev
   ```
5. It will print a local address like `http://localhost:5173`. Open that in your browser.
   You should see the ApexWealth sign-in screen. Enter your email, click the link Supabase
   sends you, and you should land in the dashboard. 🎉
6. When done testing, go back to the terminal and press `Ctrl + C` to stop it.

> For local sign-in to work, add `http://localhost:5173` to the Supabase redirect list
> (Authentication → URL Configuration → Redirect URLs). You'll add the live URL there too in Part 6.

---

## Part 4 — Put the code on GitHub

1. Open **GitHub Desktop** → **File → Add local repository** → choose your `apexwealth-app`
   folder. If it says it's not a repository, click **"create a repository"** and confirm.
2. You'll see a list of files as "changes." In the bottom-left, type a summary like
   "first version" and click **Commit to main**.
3. Click **Publish repository** (top right). Keep it **Private** (recommended). Publish.

Your code is now on GitHub. (The `.gitignore` file makes sure your secret `.env` is never
uploaded — good.)

---

## Part 5 — Deploy on Netlify (make it a live website)

1. In Netlify, click **Add new site → Import an existing project → Deploy with GitHub**.
   Authorize it to see your repositories, then pick **apexwealth-app**.
2. Netlify reads the included `netlify.toml`, so the build settings should auto-fill:
   - Build command: `npm run build`
   - Publish directory: `dist`
   Leave those as-is.
3. Before deploying, click **Add environment variables** (or do it after, under
   Site settings → Environment variables) and add the same two values from `.env`:
   - `VITE_SUPABASE_URL` = your project URL
   - `VITE_SUPABASE_ANON_KEY` = your anon public key
4. Click **Deploy**. Wait ~1–2 minutes. Netlify gives you a live URL like
   `https://your-site-name.netlify.app`. You can rename it under Site settings → Change site name.

---

## Part 6 — Connect the login to your live address

1. Copy your Netlify URL (e.g. `https://apexwealth.netlify.app`).
2. Back in Supabase → **Authentication → URL Configuration**:
   - Set **Site URL** to your Netlify URL.
   - Under **Redirect URLs**, add your Netlify URL (and keep `http://localhost:5173`
     if you want to keep testing locally). Save.
3. Open your Netlify URL in a fresh browser tab, sign in with your email, and confirm the
   dashboard loads and that changes you make (e.g. on "Your info") are still there after you
   sign out and back in. That confirms saving works end to end.

---

## Part 7 — Invite beta testers

Just send people your Netlify URL. They:
1. Open the link, enter their email, click **Send sign-in link**.
2. Open the email from Supabase, click the link, and they're in with their own blank/seeded
   dashboard that only they can see.

That's it — no passwords, no accounts to create manually.

> Supabase's built-in email has a modest daily limit and can land in spam for a few
> providers — fine for a small beta. For a larger rollout you'd connect your own email
> sender (Supabase → Authentication → Emails/SMTP). Not needed to start.

---

## If something goes wrong (common fixes)

- **Sign-in link doesn't arrive:** check spam; confirm Email provider is enabled; make sure
  your Netlify URL is in Supabase's Redirect URLs.
- **Clicking the link sends me to localhost / a blank page:** the Site URL or Redirect URLs
  in Supabase don't match your Netlify URL — fix Part 6.
- **Dashboard loads but nothing saves / console shows a Supabase error:** the environment
  variables in Netlify are missing or misspelled — re-check Part 5, then **redeploy**
  (Netlify → Deploys → Trigger deploy → Deploy site) since env changes need a rebuild.
- **"Supabase keys are missing" in the browser console:** same as above — env vars.
- **Build failed on Netlify:** open the deploy log; usually a typo in an env var name. They
  must be exactly `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

---

## What this beta is (and isn't) yet

- Each person who signs in gets **their own** private dashboard (one record each). This is the
  simplest model and perfect for beta feedback.
- It does **not** yet have the advisor-managed multi-client view (you logging in to see and
  pre-fill many clients). That's the next layer — see the note at the bottom of
  `supabase/schema.sql` for how the database would change. Easy to add once the beta proves
  the experience.
- File uploads of statements are wired conceptually (a private "statements" bucket exists),
  but the in-app uploader currently keeps files in the browser session. Persisting uploads to
  that bucket is a small follow-up when you want it.

When you're ready for the advisor multi-client model or persistent uploads, that's the next
build — but this gets you a real, shareable beta today.
