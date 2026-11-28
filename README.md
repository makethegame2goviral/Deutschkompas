# DeutschKompass – Deutsch lernen A1 bis B2

A responsive German-learning app with username/password sign-in, a personalized study plan, practice tests, vocabulary and progress tracking.

## Media uploads
- Open **Meine Medien** after signing in.
- Upload photos or videos (up to 50 MB each).
- Your files are stored in a private Supabase Storage bucket. Other users cannot browse them.
- Use **Link kopieren** to create a private, time-limited link (valid for one hour). Paste that link into ChatGPT, or attach the original file directly in this chat, so the assistant can inspect it.
- Large uploads can be less reliable on a weak connection; choose a smaller clip if an upload fails.

## Supabase setup
The app uses the existing NEXYRON Supabase project and its public publishable key. Never put a service-role key in browser code.

1. In Supabase Authentication → Providers → Email, turn **Confirm email** off if you want username/password sign-in without email entry.
2. Run the complete `supabase/schema.sql` in the Supabase SQL Editor. This creates the app tables, RLS rules, private media bucket, and storage policies.
3. Ensure the app's public tables are exposed to the Data API.
4. Enable GitHub Pages for the `main` branch and root folder.

Private upload links expire after one hour. The assistant cannot automatically watch the site's storage; share a copied link or attach the file in this chat when you want feedback.
