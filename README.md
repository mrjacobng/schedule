# YAC website: setup guide

This folder is ready for Vercel. Visitors see the public site. Only leaders signed in with an approved **Google account** can edit, and every edit is saved to your Supabase database so everyone sees it.

```
public/index.html    the website
api/                 small server functions (Google sign-in, schedule, contact form)
supabase/schema.sql  creates the database tables and locks them
vercel.json          security headers and folder settings
.env.example         the settings you will add in Vercel
```

How it stays safe: the browser never sees a database key. The tables are locked, so only the server functions can read or write them. A leader signs in with Google, the server confirms the sign-in with Google, then checks the email against your leader list on every edit. Remove someone from the list and they are locked out right away.

## Part 1. Supabase (about 5 minutes)

1. Go to supabase.com, sign in, and choose **New project**. Name it `yac` and save the database password in a password manager.
2. Open **SQL Editor**, choose **New query**, paste everything from `supabase/schema.sql`, and press **Run**. You should see "Success". (It is safe to run again later.)
3. Open **Project Settings, API** and copy:
   - the **Project URL**, like `https://abcd1234.supabase.co`
   - the **service_role** secret key (not the anon key). It only goes into Vercel, never into the website files or a chat.
4. Open **Table Editor**. `content`, `leaders` and `messages` should each show "RLS enabled" with no policies. That is correct.

## Part 2. Google sign-in (about 10 minutes)

1. Go to console.cloud.google.com and sign in with the Google account that will own this. Create a new project called `YAC website`.
2. Open **APIs & Services, OAuth consent screen** (it may be called **Google Auth Platform**). Choose **External**, set the app name to `YAC`, add your email as the support and developer contact, and save. You only need the basic permissions (email and profile). Under **Audience**, press **Publish app** so leaders do not need to be added as test users. Basic sign-in does not need Google review.
3. Open **Credentials, Create credentials, OAuth client ID**. Choose **Web application**, name it `YAC site`, and under **Authorized JavaScript origins** add:
   - your Vercel address, for example `https://yac-site.vercel.app`
   - your own domain later, for example `https://yacyouth.ca`
   Leave "Authorized redirect URIs" empty. Create it.
4. Copy the **Client ID** (it ends in `.apps.googleusercontent.com`). It is not secret. It goes into Vercel in Part 3. Ignore the client secret, this setup does not use it.

## Part 3. Put the code on GitHub and deploy on Vercel

1. Create a **private** repository on github.com, for example `yac-site`, and upload everything in this folder to it. Do not upload any file named `.env`.
2. Go to vercel.com, sign in with GitHub, and choose **Add New, Project**. Import `yac-site`. Leave the framework as **Other** and do not set a build command.
3. Open **Environment Variables** and add:

| Name | Value |
|---|---|
| `SUPABASE_URL` | the Project URL from Part 1 |
| `SUPABASE_SERVICE_ROLE_KEY` | the service_role key from Part 1 |
| `GOOGLE_CLIENT_ID` | the Client ID from Part 2 |
| `LEADER_EMAILS` | your own Google email, in lowercase. This makes you the first leader |
| `SESSION_SECRET` | a random 64 character string. Make one with `openssl rand -hex 32` or a password manager |
| `RESEND_API_KEY`, `CONTACT_TO`, `CONTACT_FROM` | optional. Emails each contact message to you. Messages are saved in Supabase either way |

4. Press **Deploy**. Then add the final Vercel address to the Google client's Authorized JavaScript origins if you have not already.

## Part 4. Add your other leaders

In Supabase, open **SQL Editor** and run one line per leader. Use the exact Google account email, in lowercase:

```sql
insert into public.leaders (email, name) values ('name@gmail.com', 'Name');
```

To remove a leader:

```sql
delete from public.leaders where email = 'name@gmail.com';
```

You can also use **Table Editor, leaders, Insert row**. Each saved edit records which leader made it (`content.updated_by`).

## Part 5. Check that it works

1. Send a test message from the contact form. It should appear in **Table Editor, messages**.
2. Open the menu (the logo, top left), choose **Turn on leader view**, and press **Sign in with Google**. A leader account should work. A Google account that is not on the list should be refused.
3. Edit a night, then open the site in a private window. The change should show there within about 30 seconds.
4. Remove a test leader from the table. Their next edit should be refused.

## Part 6. Finishing touches

- **Your own address:** Vercel, Settings, Domains. Add the domain to the Google client's Authorized JavaScript origins too.
- **Visitor numbers:** Vercel, your project, **Analytics**, then press Enable. The site already reports to it.
- **Sign everyone out at once:** change `SESSION_SECRET` in Vercel and redeploy.
- **Show a banner (for example a cancelled night):** use the example at the bottom of `schema.sql`. Delete the row to hide it.
- **Read contact messages:** Supabase, Table Editor, `messages`. Tick `handled` when you have replied.
- **Rate limit sign-in tries:** in Vercel, Firewall, add a rate limit on `/api/login`. The code has a basic limit already.
- **Backups:** Supabase, Database, Backups.

## Good to know

- Sign-in lasts 12 hours, then a leader signs in again.
- Keep photos modest. The site shrinks uploaded photos before saving, and each save has to stay under about 4 MB.
- The change log and the Memory and Idea banks stay on each leader's own device. The schedule, page text and photos are shared.
- Leaders are matched by Google email. If a leader changes their Google email, add the new one.
- Fonts and the Google sign-in button load from Google. Everything else comes from your own site.
