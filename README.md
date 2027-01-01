# গল্পের বই (Golper Boi)

Multilingual, free-to-read story library and writer community. Built with React, Vite, TypeScript, and Supabase.

## Implemented in this version
- Responsive Bengali-first Demo 2 literary/social design.
- Home, Library, Community, and Writer Studio sections.
- Live category and published-story discovery from Supabase.
- Story reader loads chapter content from Supabase.
- Supabase email/password sign-up and sign-in.
- Writers can save stories and the first chapter as a private draft.
- Community members can publish text posts and like/unlike posts.
- Drafts are visible to their owner; database RLS remains the access-control boundary.
- Original static demo preserved at `prototype/index.html`.

## Requirements
Node.js 20.19+ or 22.12+, and npm.

## Local setup
```bash
npm install
cp .env.example .env
npm run dev
```

Set the following in `.env`:
```env
VITE_SUPABASE_URL=https://ttuxycyvsmyuzzlattzz.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_publishable_key_here
```
Use only the Supabase publishable key. Never use a service-role or secret key in browser code or commit `.env`.

## Production build
```bash
npm run build
npm run preview
```

## Cloudflare Pages settings
Update the existing Pages project settings:
- Framework preset: **Vite**
- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: `/`
- Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` under Settings → Environment variables for Production (and Preview if used).
- Save, then create a new deployment. The `public/_redirects` and `public/_headers` files are copied into the build output.

## Backend
Supabase project ref: `ttuxycyvsmyuzzlattzz`. The frontend uses the existing schema and RLS. No schema or policy changes are made by this app.

## Not implemented yet
Editorial submission/review dashboard, writer verification application, bookmarks, story reviews, comments, follows, notifications, audio player, polls, admin moderation, password reset, and the cost-controlled AI writing assistant. These are planned next phases. No copyrighted books are preloaded; only public-domain, licensed, or permissioned works may be published.
