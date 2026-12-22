# AEGIS — Minecraft server website

A multi-page, animated React website template with a Supabase-backed CMS.

## Included

- `/` — cinematic homepage, editable intro/about copy, news preview and latest episode embed
- `/apply` — database-backed whitelist application form
- `/news` and `/news/:slug` — news index and individual Markdown articles
- `/discord` — Discord landing page
- `/our-socials` — social links
- `/admin` — Discord OAuth admin login and CMS
- Admin tools for homepage/social editing, Markdown news, application review/statuses and application question editing

## 1. Install

```bash
npm install
cp .env.example .env
npm run dev
```

Fill in `.env` with your Supabase project URL and anon/public key.

## 2. Configure Supabase

1. Create a Supabase project.
2. Open **SQL Editor** and run `supabase/schema.sql`.
3. In **Authentication → Providers**, enable Discord.
4. Create a Discord application in the Discord Developer Portal.
5. Configure its OAuth redirect URL to the Supabase callback URL shown in Supabase's Discord provider settings.
6. In Supabase **Authentication → URL Configuration**, add your local URL (`http://localhost:5173/admin`) and production site URL to the allowed redirect URLs.
7. Add your Discord invite and social links to `.env`.

## 3. Authorise administrators

1. Start the website and visit `/admin`.
2. Sign in with Discord once.
3. In Supabase → Authentication → Users, find your user UUID.
4. Run this in SQL Editor, replacing the UUID:

```sql
insert into public.admins (user_id)
values ('YOUR-AUTH-USER-UUID');
```

Only UUIDs in `public.admins` can read applications or edit site content. Do not expose a Supabase service-role key in the frontend.

## 4. Deploy

Build with `npm run build`. Deploy the generated `dist` directory to Vercel, Netlify or Cloudflare Pages. Add the same `VITE_` environment variables in the hosting dashboard. Configure SPA fallback/rewrite so routes such as `/apply` and `/admin` load `index.html`.

## Notes / next production steps

- The application form editor currently supports short text, long text and dropdown question types. Add dropdown `options` through the form data if needed.
- The template includes a Markdown article editor and basic preview. Article rendering uses a small fallback renderer; install/use a sanitising Markdown renderer such as `marked` plus DOMPurify before accepting rich Markdown from untrusted editors.
- Configure Supabase email/rate limits or add CAPTCHA / Turnstile to reduce automated application spam.
- The admin panel currently uses Discord OAuth for sign-in and Supabase RLS for authorisation. Add your trusted Discord account UUIDs to the `admins` table manually.
- The episode URL must be a YouTube embed URL, e.g. `https://www.youtube.com/embed/VIDEO_ID`.
- The hero background is a remote atmospheric placeholder image. Replace it with an image you have permission to use, ideally an AEGIS world screenshot.
- This is a strong starter template, not a security audit. Review policies and test with a non-admin account before launch.
