# PharmD Connect — Punjab Academic Network

A React + TypeScript frontend for a Pharm-D academic resource and announcements platform focused on Punjab, Pakistan.

## Included frontend areas
- Premium responsive homepage and navigation
- Study materials library with search and filters
- Announcement board with categories and detail views
- University and college directories
- Student login, registration and profile interface previews
- Separate `/admin` content-management workspace
- Admin material, announcement and institution record forms
- Local browser preview persistence for admin-created records
- Netlify SPA fallback configuration

## Important: backend intentionally deferred
No Supabase, Firebase, API, database or real authentication is connected. Admin records are saved only in the current browser's localStorage. The admin route is a visual/functionality prototype, not a secure admin system. Selecting a file records its name only; it does not upload or host the file. Sample content is demonstration content, not official academic information. Do not enter real passwords or use this prototype to publish official notices.

## Run locally
Requires Node.js 18+.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. Open `/admin` for the admin workspace.

## Production build

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`. Deploy the contents of `dist/` to Netlify. `public/_redirects` enables direct loading and refresh of `/admin`.

## Future backend phase
After the frontend is approved, connect the existing Supabase project. Review the current database schema and storage policies first; preserve existing data and never expose a service-role key in frontend code.
