# Rice Football Analytics

Sprint 1 foundations: a reusable app shell, typed mock data and APIs, generic CSV/JSON preview tools, and isolated CFBD exploration scripts. Product workflows remain provisional.

## Football database

The football database (CFBD, Hudl IQ and PFF data, plus core `team`, `player`,
`game` and `event` tables) is an Amazon RDS PostgreSQL database updated daily by
GitHub Actions. Its code, schema documentation and query instructions are in
[rice-rsat/foot-etl](https://github.com/rice-rsat/foot-etl). Ask the analytics
lead for read-only analyst credentials; never commit them.

The app and the `riceFB` package do not read from it yet; they still use the
sample data described below.

## Local development

Use Node.js 22 or newer (`nvm use` reads `.nvmrc`).

```bash
npm ci
npm run dev
```

Open http://localhost:3000. Most of the app runs without credentials; the Staff Q&A pages need Supabase (below).

Development prototypes:

- `/dev/mock-api`: fetch and display shared mock teams.
- `/dev/csv-upload`: choose or drop a CSV; preview headers and up to 50 rows. Try the fixtures in `samples/csv/`.
- `/dev/json-upload`: choose a JSON object or an array of objects; validate structure and preview up to 20 records / 20,000 characters.

Both file prototypes read files locally in the browser, accept files up to 5 MB, and do not persist data. JSON field schemas can be checked separately with `validateJson`; the generic upload page does not impose a vendor schema.

## Integration checks

```bash
npm run lint
npm run build
npx tsc --noEmit
```

With `npm run dev` running, visit `/` and all three `/dev/` pages. On the upload pages, try valid input, empty files, wrong extensions, malformed syntax, and invalid structures. CSV issues should preserve usable rows; JSON expects an object or an array of objects.

The following endpoints return arrays imported from `src/data/mock/`:

- `GET /api/mock/teams` — 7 teams
- `GET /api/mock/players` — 25 players
- `GET /api/mock/games` — 4 games
- `GET /api/mock/plays` — 49 plays

## Staff Q&A (Supabase)

`/questions` (staff) and `/analyst/questions` (analysts) read and write questions through `/api/questions`, backed by a Supabase table. They need `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SECRET_KEY` in `.env.local` for read and write permissions. See [Supabase setup](docs/supabase.md). Note that nothing on the frontend currently links to these URLs, so for now until authentication is implemented they will need to be manually typed in.

## Login (Supabase Auth)

`/login` and `/account` use Supabase Auth with shared accounts created by the lead. They need `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`. Logging in doesn't protect any other page yet. See [Authentication](docs/auth.md).

## CFBD exploration

CFBD is independent of application startup and builds. To run a script, copy `.env.example` to `.env.local`, set `CFBD_API_KEY` locally, then run:

```bash
npx tsx --env-file=.env.local scripts/cfbd/fetchTeams.ts
npx tsx --env-file=.env.local scripts/cfbd/fetchGames.ts
npx tsx --env-file=.env.local scripts/cfbd/fetchPlays.ts
```

Scripts make real API requests and overwrite the corresponding sample files with up to 25 records. Never commit credentials or populated `.env` files. See [CFBD notes](samples/cfbd/README.md) for sample queries and field details.

To import Rice's schedule and a conference's standings into Supabase, see [CFBD import](docs/cfbd.md).
