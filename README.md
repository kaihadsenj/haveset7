# HAVESET: All in One Platform (Phase 1)

Follow these steps in order. Allow about 30 minutes.

## 1. Install the tools (once)
1. **Node.js**: download the "LTS" version from https://nodejs.org and install it.
2. **VS Code** (free editor): https://code.visualstudio.com
3. Unzip `haveset-phase1.zip`. In VS Code choose **File > Open Folder** and pick the `haveset` folder.
4. Open a terminal in VS Code: **Terminal > New Terminal**.

Check Node (must be 20.9 or higher):

    node -v

## 2. Install the app's packages

    npm install

This creates `package-lock.json`, which records the exact versions. Keep that file.

## 3. Create the free Supabase project
Supabase is your database and login system.

1. Sign up at https://supabase.com and click **New project**.
2. Name it `haveset`, create a strong database password (save it privately), pick the region closest to your users.
3. Wait until the project is ready.

## 4. Create the database tables
1. In Supabase open **SQL Editor > New query**.
2. Open `supabase/migrations/0001_accounts_and_roles.sql`, copy ALL of it, paste, click **Run**.
3. You should see "Success". Run it only once.

What it does: creates `profiles` and `user_roles`, turns on Row Level Security (people can only read their own data), and stops anyone making themselves `admin` or `editor`.

## 5. Connect the app
1. Make a copy of the settings file:

       cp .env.example .env.local

   (Windows Command Prompt: `copy .env.example .env.local`)
2. In Supabase click **Connect** (top of the page) to get the **Project URL**, and go to **Project Settings > API Keys** for the **publishable** key.
3. Paste both into `.env.local` and save.

**Never** put the `secret` or `service_role` key in this app, in GitHub or in a chat. This app does not need it.

## 6. Settings for login emails
In Supabase:
1. **Authentication > URL Configuration**: set Site URL to `http://localhost:3000`, and add `http://localhost:3000/**` under Redirect URLs.
2. **Authentication > Sign In / Providers > Email**: for testing on your own computer, turn **Confirm email** OFF.

Why: Supabase's built-in email is for testing only. It sends **only to members of your Supabase team**, about **2 emails per hour**. Before real users join you must connect your own email sender ("custom SMTP") and turn Confirm email back ON. With it off, people can register with addresses they do not own. We will set this up before launch.

## 7. Run it

    npm run dev

Open http://localhost:3000. Stop it with `Ctrl + C`. Restart it after changing `.env.local`.

## 8. Test it
| # | Do this | You should see |
|---|---------|----------------|
| 1 | Open the home page, then narrow the window | Layout adapts; a bottom bar appears on phone width |
| 2 | Join with mismatched passwords | An error, nothing created |
| 3 | Join correctly and tick "Job seeker" | Your account page with Member and Job seeker |
| 4 | Supabase > Table Editor > `user_roles` | Two rows for you |
| 5 | Untick Job seeker, add Employer, Save roles | "Roles saved", cards update |
| 6 | Sign out, open http://localhost:3000/dashboard | You are sent to sign in |
| 7 | Sign in with a wrong password | An error message |
| 8 | Open http://localhost:3000/admin as a normal user | "Page not found" |
| 9 | Forgot password (use your Supabase account email, registered in the app) | Email arrives; open it in the same browser; set a new password |

## 9. Make yourself administrator
Register in the app first. Then in the Supabase SQL Editor (replace the email):

    insert into public.user_roles (user_id, role)
    select id, 'admin' from auth.users where email = 'you@example.com'
    on conflict do nothing;

Refresh your account page. For a journalist, use `'editor'` instead of `'admin'`.

## Using only a phone (GitHub Codespaces)
Follow the phone steps from the chat. Your app address is shown in the **Ports** tab and ends in `-3000.app.github.dev`. Use that address instead of `http://localhost:3000` in step 6. Keep the port **Private**.

## Troubleshooting
| Problem | Fix |
|---------|-----|
| "Setup needed" box | Check `.env.local`, then restart `npm run dev` |
| "Could not load your account" or "Database error saving new user" | Step 4 was not run successfully |
| "Email address not authorized" or "rate limit" | See step 6 |
| Email link "did not work here" | Open it in the browser where you requested it |
| "middleware is deprecated" warning | Expected, see below |
| Paused project | Free projects pause after a week of inactivity; restore it in the Supabase dashboard |

For any other error, copy the full terminal message (never your keys) and send it to me.

## Free tier limits (checked December 2026, https://supabase.com/pricing)
2 active projects, 500 MB database, 1 GB file storage (50 MB per file), 5 GB egress, 50,000 monthly active users. Video will use up storage and egress quickly.

## Technology choices
- Next.js 16, React 19, TypeScript, Tailwind 4, Supabase, as you asked.
- `middleware.ts` instead of the newer `proxy.ts`, because Cloudflare's support for `proxy.ts` is still experimental.
- Hosting (Phase 6): **Cloudflare Workers** with the OpenNext adapter rather than Cloudflare Pages. The free plan caps the compressed app at 3 MiB, which a large app can exceed; we will measure it.

## Files
| File | Purpose |
|------|---------|
| `app/layout.tsx`, `app/globals.css` | Page frame, theme |
| `app/page.tsx` | Home |
| `app/explore/` | Section overview and "not open yet" pages |
| `app/register`, `login`, `forgot-password`, `reset-password` | Account pages |
| `app/auth/callback/route.ts` | Handles email links |
| `app/actions.ts` | Register, sign in, sign out, password, roles |
| `app/dashboard/`, `app/admin/` | Protected dashboards |
| `app/loading.tsx`, `error.tsx`, `not-found.tsx` | Loading and error screens |
| `components/` | Header, mobile bar, logo, forms, cards |
| `lib/` | Roles, modules, validation, login helpers, Supabase connection |
| `middleware.ts` | Keeps you signed in |
| `supabase/migrations/` | Database and security rules |
| `public/logo-original.jpg` | Your logo, untouched |
| `public/logo-mark.png` | Same artwork with the black background removed |
| `package.json`, `tsconfig.json`, `next.config.ts`, `postcss.config.mjs`, `.env.example`, `.gitignore` | Project settings |

## Not finished yet
- All eight modules (Phases 3 to 5). Role dashboards only list what is planned.
- Profile editing, photos and file uploads (Phase 2).
- Admin tools beyond a member count (Phase 5).
- Privacy policy, terms, account deletion, custom email sender, bot protection: needed before public launch.
