# Claude Code Instructions — Golper Boi

Read `docs/PRODUCT_SPEC.md` completely before making changes. The product is **গল্পের বই (Golper Boi)**, a separate multilingual reading and writer-community website. Do not confuse it with Academia Studio or the old ExamPilot AI project.

## First task: inspect, then plan
1. Inspect the entire repository and the existing `index.html` prototype before changing anything.
2. Treat the current prototype as a visual/product reference; preserve its selected Demo 2 direction.
3. Inspect the actual Supabase schema, column names, RLS policies, storage policies, and current official Supabase docs before implementing queries or auth.
4. Write a short implementation plan and identify unknowns. Do not guess database columns or invent tables.
5. Then build in small, verifiable phases. Keep the app runnable after each phase.

## Architecture
- Use React + Vite + TypeScript for the production frontend unless the repository already contains a working alternative.
- Use a maintainable component structure, routing, typed data access, and responsive styling.
- Keep the existing static prototype available as a reference until the new UI is ready.
- Use `@supabase/supabase-js` with Vite env vars `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`.
- Project URL: `https://ttuxycyvsmyuzzlattzz.supabase.co`.
- Never ask for, print, or commit a service-role/secret key. Never put privileged credentials in browser code.
- Never disable RLS or loosen policies just to get a feature working. Use the existing access model and explain any required migration before applying it.
- Pin package versions and commit the package lockfile.

## Product requirements
- Free reading; Bangla, English, and other languages.
- Reader accounts, writer profiles, story and chapter publishing, categories/search, bookmarks, reviews, comments.
- Twitter/X-inspired community feed with follows, posts, likes, reposts, hashtags, polls, and notifications. No Discord-style server.
- Editorial workflow and writer-status applications. An account becomes eligible to apply only after 10 distinct stories have editorial reviews; approval is manual, not automatic.
- Audio stories using the private `story-audio` bucket and authorized access.
- Writing assistant must have cost limits and must not call paid AI APIs directly from the browser.
- Only public-domain, licensed, or permissioned content may be published.

## Existing backend inventory
See `docs/PRODUCT_SPEC.md`. Existing tables and buckets are already provisioned. Verify exact schema and policies before coding. Do not recreate the backend.

## Quality and safety
- Mobile-first, accessible, readable Bengali typography.
- Every interactive control must work or be visibly marked as unavailable/coming soon.
- Include loading, empty, success, and error states.
- Validate uploads by MIME type and size; never trust client validation alone.
- Protect editor/admin routes using server-verified role information and RLS.
- Do not trust editable user metadata for authorization.
- Do not claim something works until it has been tested.
- Run lint/typecheck/build/tests available in the repository and report exact results.
- Never deploy or modify production database policies without explicit user approval.

## Required handoff
Maintain a concise `README.md` with:
- prerequisites and install commands
- environment variable setup
- local development command
- production build command
- deployment instructions for Cloudflare Pages
- current implementation status and known limitations

At the end of each phase, report: files changed, features completed, commands/tests run, failures, and next concrete step. Keep explanations concise.
