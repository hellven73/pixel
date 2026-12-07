# Migration verification · 7 December 2026

## Passing

- 70 PixelOS tests: workspace persistence, PixelID migration, app launching, arithmetic, phone gestures/layout, calendar/ICS handling, PWA/install behavior.
- 48 PixelID tests: schema and authorization/security behavior. Production build passed; existing Supabase project restored and its account function updated to allow the exact GitHub origin.
- 77 PixelStudy tests: existing generation/reading logic plus server access sessions. Production Worker version 20 deployed successfully.
- 18 preserved PixelAI tests: provider routing, rate limits, streaming, local prompt/context handling and images. Dedicated arcade production build passed.
- PixelMail syntax checks and Pages workflow passed. Live three-account test verified registration, login, profile isolation, delivery, reply and private inboxes. An actual 25 MiB attachment was uploaded, delivered, downloaded with matching SHA-256, denied to an unrelated account/public URL and removed. Test sessions signed out; all three generated test accounts were removed, restoring the original six accounts and twelve mailbox rows.
- Live PixelStudy: direct asset/API denial (401), incorrect password (401), correct unlock (200), protected asset access (200), available Gemini and Groq models, live Gemini Flash-Lite generation (200), logout (200) and revoked-session denial (401). Rate limiting, expiry, identity binding and missing configuration are covered by server tests.
- Live PixelID backend: anonymous private profiles/workspaces denied (401), missing session denied (401), untrusted origin denied (403). Supabase security check completed with no findings.
- Browser checked the live main OS desktop and its existing phone mode; app library, connected-app windows, actual PixelMail login UI and external fallback were present. PixelStudy retains its existing ChatGPT sign-in before the additional shared-password gate.
- Static asset check: 138 arcade HTML asset references and 5 OS entry references checked; no missing local assets found.
- Main OS, dedicated Arcade and PixelMail GitHub Actions deployments succeeded. Live OS title and scoped PWA worker were confirmed. The dedicated Arcade and PixelAI URLs and the existing gaming custom domain returned HTTP 200.

## Not fully verified / remaining setup

- `pixelos`, `pixelid` and `pixelstudy` CI tests/builds pass, but deployment stops at configure-pages because GitHub Pages is not enabled. Enable GitHub Actions as the Pages source and rerun the workflows.
- PixelID registration/recovery email delivery and hosted callback/password settings still require Supabase Auth administration. Existing password login/backups and authorization code are preserved; OAuth/passkey flags remain disabled.
- Real-device installation, every game/save format and cross-origin automatic migration cannot be guaranteed by these checks. Original browser data and databases were retained. Use existing export/import or cloud backup for data stored on a different origin.
- The custom domain still uses its existing hosting/backend bindings. No DNS changes, production database migrations or paid hosting were introduced.
