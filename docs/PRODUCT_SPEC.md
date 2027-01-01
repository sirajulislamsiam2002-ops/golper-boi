# Golper Boi — Product & Build Specification

## Product
Build a multilingual, free-to-read story and writer community website named **গল্পের বই (Golper Boi)**. This is a separate product from Academia Studio.

## Product goals
- Readers can discover and read stories for free.
- Writers can publish original stories and build an audience.
- Community experience is inspired by Twitter/X: short posts, follows, likes, reposts, comments, hashtags, and notifications. Do not build a Discord-style server/chat community.
- Support Bangla, English, and other languages.
- Include reader reviews, bookmarks, audio stories, and a writing assistant with strict cost controls.
- Help writers improve through editorial feedback. A writer may apply for recognized writer status after at least 10 distinct stories have received editorial reviews. Meeting the threshold only enables an application; it does not automatically verify the writer.

## Copyright and content rules
- Only publish public-domain, properly licensed, or explicitly permissioned content.
- Free reading does not mean permission to republish copyrighted books.
- Provide reporting/moderation flows for copyright and harmful content.
- Do not scrape or import copyrighted books without permission.

## Design direction
- The user selected Demo 2: modern social reading design.
- Premium, warm, literary visual style; mobile-first and responsive on desktop/tablet/mobile.
- Clear typography with strong Bengali font support; accessible contrast and readable line lengths.
- Avoid clutter and unnecessary decorative icons.
- Provide loading, empty, success, and error states for every data-driven screen.

## Core user journeys
1. Visitor browses published stories and reads public chapters.
2. Reader signs up/signs in, follows writers, likes/reposts/comments, reviews, and bookmarks.
3. Writer creates a story, manages chapters, uploads a cover, submits for editorial review, and publishes according to moderation rules.
4. Writer tracks editorial reviews and, after 10 distinct reviewed stories, applies for recognized writer status.
5. Users publish short community posts and interact with other writers/readers.
6. Users listen to authorized audio tracks.
7. Users can optionally use a writing assistant; enforce usage limits and never call a paid AI API from the browser directly.

## Existing Supabase backend
- Project ref: `ttuxycyvsmyuzzlattzz`
- Region: Mumbai (`ap-south-1`)
- Dashboard: https://supabase.com/dashboard/project/ttuxycyvsmyuzzlattzz
- Existing public tables:
  `profiles`, `user_roles`, `categories`, `stories`, `chapters`, `story_submissions`, `editorial_reviews`, `comments`, `post_likes`, `post_reposts`, `follows`, `bookmarks`, `story_reviews`, `audio_tracks`, `notifications`, `posts`, `hashtags`, `post_hashtags`, `polls`, `poll_options`, `poll_votes`, `direct_messages`, `writer_applications`, `writer_application_reviews`.
- RLS is enabled on all 24 public tables.
- Storage buckets: `story-covers` (public; images up to 5 MB) and `story-audio` (private; audio up to 50 MB).
- Realtime enabled for `comments`, `direct_messages`, `notifications`, `post_likes`, and `posts`.
- An auth trigger creates a profile for new users.
- Do not assume policies or column names beyond verified schema. Inspect the actual schema before writing queries or types.

## Environment variables
Use Vite client-side environment variables:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_PUBLISHABLE_KEY`

The Supabase project URL is `https://ttuxycyvsmyuzzlattzz.supabase.co`.
The publishable key must be supplied through local environment configuration. Never commit secrets.
Never put a Supabase `service_role` key or secret key in browser code, repository files, build variables exposed to the client, or documentation.

## Required implementation approach
- Preferred frontend: React + Vite + TypeScript.
- Use a maintainable component-based architecture and responsive routing.
- Use the current Supabase JavaScript client and verify its current official docs before implementing auth, storage, realtime, or database features.
- Pin dependencies and commit the lockfile.
- Keep public browsing separate from authenticated actions.
- Use Supabase Auth for identity; enforce permissions through existing RLS, not frontend-only checks.
- Never weaken or disable RLS to make the UI work.
- Do not create new tables/policies or change schema without reviewing the existing schema and explaining the migration.
- Do not expose privileged keys. If privileged operations are needed, implement them server-side with proper authorization.
- Add accessible forms, validation, error handling, and safe file upload constraints.
- Avoid placeholder buttons: every visible control must work or be clearly marked as coming soon.
- Do not claim deployment or integration success without testing it.

## Suggested page structure
- Home / discovery
- Story detail and chapter reader
- Category and search results
- Sign up / sign in / profile
- Writer dashboard
- Story and chapter editor
- Editorial review status
- Writer verification application
- Community feed and post detail
- Notifications
- Bookmarks and reading history
- Audio player
- Admin/editor moderation area (role-gated)

## Acceptance criteria
- Runs locally using documented commands.
- Builds successfully with no TypeScript errors.
- Public visitors can browse published content without signing in.
- Authenticated actions respect RLS and show helpful errors.
- Responsive layout works at mobile, tablet, and desktop widths.
- No secrets are committed.
- README explains setup, environment variables, development, build, and deployment.
- Tests cover important auth and content flows where practical.
