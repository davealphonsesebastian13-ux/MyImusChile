# MyImus Mobile Web App

A mobile-first, installable Progressive Web App starter for MyImus, styled in pastel orange.

## Run locally
1. Extract the ZIP.
2. Serve this folder from a local web server (service workers do not work from `file://`).
3. Open the local URL on your phone or desktop browser.

Examples:
- VS Code: use the Live Server extension.
- Python: `python -m http.server 8080` then open `http://localhost:8080`.

## Connect Supabase
1. Create a Supabase project.
2. Open `supabase/schema.sql` in the Supabase SQL Editor and review/run it.
3. Open `app.js` and fill in `CONFIG.supabaseUrl` and `CONFIG.supabaseAnonKey` with your project URL and publishable/anon key.
4. Never put a service-role key in frontend code.
5. Configure Auth email confirmation and allowed redirect URLs in Supabase.

The starter runs in local demo mode if Supabase is not configured. Demo posts and chats are temporary and are not shared with other users. Supabase authentication and post insertion are wired as an initial integration; the other social features still use demo data and need their backend workflows completed.

## Install on a phone
Deploy over HTTPS, open the site in a supported browser, then use the browser's **Add to Home screen** or **Install app** option.

## Included
- Responsive mobile-first interface
- Home feed with demo posts and likes
- People discovery with demo connection requests
- Messages and demo chat composer
- Profile and theme setting
- Light/dark pastel-orange themes
- Supabase Auth integration
- Supabase post insertion starter
- PWA manifest and service worker
- Starter PostgreSQL schema and RLS policies

## Important production checklist
- Complete and test RLS policies for every workflow.
- Add server-side notification delivery and push notification registration.
- Implement real friend request acceptance and private conversation creation.
- Add image upload, post comments, profile editing and pagination.
- Add abuse reporting, blocking, rate limits, moderation and account deletion.
- Test with multiple accounts before public launch.
