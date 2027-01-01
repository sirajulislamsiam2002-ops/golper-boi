# গল্পের বই (Golper Boi)

Multilingual, free-to-read story library and writer community.

## Project brief
Read [`docs/PRODUCT_SPEC.md`](docs/PRODUCT_SPEC.md) for the full product requirements and [`CLAUDE.md`](CLAUDE.md) for Claude Code instructions.

## Current repository status
This repository currently contains the static HTML prototype and Cloudflare Pages configuration. The Supabase backend exists separately, but the frontend is **not yet connected**. Do not treat the prototype as a production application.

## Supabase configuration
Project ref: `ttuxycyvsmyuzzlattzz`

Create a local `.env` file using the variable names below. Obtain the publishable key from the Supabase dashboard; do not use a service-role or secret key in the frontend.

```env
VITE_SUPABASE_URL=https://ttuxycyvsmyuzzlattzz.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_publishable_key_here
```

Never commit `.env`. Keep `.env.example` with placeholder values only.

## Next development milestone
Convert the static prototype into a React + Vite + TypeScript application, preserving the Demo 2 design, then integrate Supabase Auth and public story discovery after verifying the actual database schema and RLS policies.

## Deployment
Cloudflare Pages should use the production build output directory `dist` for a Vite app. The current static prototype uses the repository root; update Cloudflare build settings only after the Vite migration has been committed and verified.
