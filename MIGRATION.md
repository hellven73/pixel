# Pixel ecosystem migration · 7 December 2026

## Deployments and source

- `pixelos` is the canonical recovered PixelOS source. Desktop, phone gestures, apps, ICS imports, PWA, wallpapers and backups are retained.
- `pixel` builds that same repository on push, manual dispatch and a 15-minute schedule. GitHub may delay scheduled jobs. No separate OS implementation exists.
- `pixel-arcade` builds the existing verified Pixel Portal release and preserved PixelAI. The custom-domain backend/database remains in place. The Pages URL is `/pixel-arcade/`, with the hyphen.
- `pixelid` contains the existing account portal and connects to the restored existing shared Supabase project. No new identity database or duplicate accounts were created.
- `pixelstudy` is public source plus a static gateway. Its protected app stays on the existing Sites Worker and D1 database, preserving provider secrets and account access.
- `pixelmail` keeps its original Supabase accounts/mailboxes/attachments; only unread-count metadata is sent to a trusted embedding OS window. External email is not supported by the original app.
- PixelFlow is excluded from the application registry. Its existing shared-project data was left untouched.

## Data preservation

GitHub project sites share `https://hellven73.github.io` origin: existing localStorage and IndexedDB keys are retained when Arcade moves between project paths. The arcade account API and database remain unchanged. OS workspace storage keys are retained, so both OS project paths share the same local workspace and PixelID session on that origin.

The original Sites origin and `pixelarcade.com.au` have different browser storage from GitHub. Browsers prohibit automatic reading across these origins. Use existing PixelOS Settings backup/export and import or explicit owner-only cloud save/restore to move a workspace. Use each application's existing export/cloud features for other origins. Game-specific offline caches or path-based saves may need game-specific export; they were not deleted. Do not clear old-origin storage until migration is checked.

## Security

PixelStudy requires `PIXELSTUDY_ACCESS_PASSWORD` server-side, persistent hashed opaque sessions, HttpOnly/Secure/SameSite cookies, seven-day expiry, same-origin mutation checks, five login attempts per IP per 15-minute bucket, and logout revocation. All protected frontend assets and API routes require access. Existing platform account authentication remains in force. Public source cannot keep its own contents secret; protected runtime data and APIs are served only by the backend.

PixelID and OS share the existing publishable project configuration and same-origin storage key. No tokens are put in URLs or copied into games. Existing separate Arcade and Mail account systems are preserved; cross-provider SSO/account merging is not enabled.

## Required manual configuration

The available GitHub connection cannot manage Pages settings and the browser has no signed-in GitHub session. Enable **Settings → Pages → Source: GitHub Actions** for `pixelos`, `pixelid` and `pixelstudy`, then rerun their deployment workflows. `pixel` and `pixel-arcade` already have Pages enabled.

PixelID hosted Auth settings still need its GitHub callback URL `https://hellven73.github.io/pixelid/?callback=1`, seven-character server minimum, secure email change/recovery and email delivery checked in Supabase Auth settings. Existing source config contains the intended seven-character minimum. OAuth/passkey flags remain disabled until their provider/server settings are configured.

No DNS changes are needed for the preserved gaming domain. Do not point it at static Pages while it serves the existing account APIs. Moving the custom-domain production provider to the new repository requires its hosting administration access and preserving its existing data, environment and API routes. No new paid resources or billing have been enabled.

## Environment

Already configured on the existing Study backend: `PIXELSTUDY_ACCESS_PASSWORD`, `GEMINI_API_KEY`, `GROQ_API_KEY`, existing admin secrets and `DB`. Never put them in public VITE variables or GitHub source. PixelID/OS use only the existing public Supabase URL and publishable key. Optional VITE overrides remain documented in their source.

## Rollback

Original GitHub `pixel`, `pixel-arcade`, `pixel-portal` and `pixelmail` heads are preserved at `backup/pre-ecosystem-2026-12-07`. The recovered source checkouts also have local backup branches, and original Sites versions remain available. No original database or user rows were removed.
