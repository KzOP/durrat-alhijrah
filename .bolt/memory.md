# Project memory

## Product intent & audience

- Real estate website "درة الهجرة للعقارات" (Arabic-language, RTL).
- Stack: React/TypeScript + TanStack Start (server routes, not Vercel `api/` folder despite Vercel deployment), Firebase backend.
- Internal staff workflow: employees add/edit property listings (apartments, villas, rentals, lands).
- Telegram auto-publishing: new listings are announced to dedicated Telegram channels per category (sale, rental, and now lands).

## Brand personality & voice

- Arabic business-professional tone; user-facing notifications in Arabic (e.g., "تم حفظ العقار بنجاح، وتم نشره في قناة الأراضي على تيليجرام").

## Visual design & UX direction

- Simple non-blocking feedback pattern for ancillary actions: Telegram failure never blocks Firebase save; console.log + a small user alert describing partial success.
- Success/failure alerts distinguish full success vs. save-succeeded-but-notification-failed.

## Decisions, constraints & rationale

- Server secrets (Telegram token, channel IDs) via `process.env` server-side only, never `VITE_`-prefixed.
- Telegram channels: existing sale/rental channels plus new lands channel (`TELEGRAM_LANDS_CHANNEL_ID`); bot needs posting rights.
- Lands feature: only fires on new land-type listings (not edits); land types include "أرض", "أرض خام", "أرض تجارية".
- Message format: listing number, land type (سكنية/تجارية), city/district, area, price, Google Maps link (from coordinates), listing link; uses `sendPhoto` with caption when a main image exists, falls back to `sendMessage`.
- Followed existing internal Telegram-notify pattern (helper functions in `src/durrat/server/telegram-notify.ts` — now exported for reuse) rather than Vercel `api/` folder, matching TanStack Start routes under `src/routes/api/`.
- Minimal-change discipline: user demands touching only files in feature scope; pre-existing type errors and one pre-existing failing test (reuse of `Response` object across calls in old Telegram tests) left untouched.
- User wants only changed-file paths + contents in responses, never a full project archive.

## Open questions & assumptions

- Verified env vars `TELEGRAM_BOT_TOKEN` / `TELEGRAM_LANDS_CHANNEL_ID` still need to be added in Vercel and redeployed (user to confirm done).
- Pre-existing type errors in `App.tsx` (~lines 634/653/700) and the failing Telegram test are unfixed by user choice — may resurface as issues later.