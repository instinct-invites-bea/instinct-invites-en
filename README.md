# Instinct Invites (English) — Neo-Brutalism Edition

Take one, leave one: a free Instinct invite exchange with a community
leaderboard. Neo-brutalist design (thick borders, hard shadows, bold colors).

## Storage

Pool and leaderboard live in one row of a free Supabase table (`store`, id 1,
column `data` = `{ "pool": [...], "leaderboard": [...] }`). The public
publishable key in `index.html` can only read and update that row (RLS).
jsonblob.com no longer allows anonymous writes, so it is not used.

## Hosting

GitHub Pages from the `main` branch root (static, no build).

## How it works

- **Get My Invite**: shows a link from the shared pool. The link stays in the
  pool until a visitor reports it with "Link doesn't work anymore".
- **Submit Invite**: anyone can paste their own invite link + name.
  The link goes into the shared pool, the name enters the leaderboard.
- **Leaderboard**: ranked by contributions (Community Contributors).

## Known limits (fine for a community side project)

- No link validation yet — submitted links are trusted. Add a check later.
- Rare race conditions possible if two people act at the exact same moment.
- If the pool grows big, consider a bigger plan or a real backend.
