# CrossCourt

A tournament organizer prototype built with Next.js, Prisma and MySQL. The useful starting point is the relationship between **events, tournaments and divisions**. One event can contain several competitions, each with its own divisions.

## Trace an event through the application

| Start here | What to look for |
| --- | --- |
| [Prisma schema](prisma/schema.prisma) | How events, tournaments and divisions belong together |
| [Event API](app/api/events/route.ts) | Listing and creating events |
| [Event editor](app/%28editor%29/evt-editor/%5BeventId%5D/page.tsx) | How a selected event reaches the editing interface |
| [Tournament editor](app/%28editor%29/evt-editor/%5BeventId%5D/tournament-editor/%5BtournamentId%5D/page.tsx) | How the editor keeps both the event and tournament in the route |

## Run locally

This is an older prototype. Start with the data model before configuring external integrations. Use a development database and test accounts only.

1. Install pnpm with support for the checked-in [lockfile](pnpm-lock.yaml). Run `pnpm install --frozen-lockfile` at the repository root.
2. Create a local `.env` using [the environment schema](env.mjs) as your checklist. The application expects authentication, mail and Stripe settings as well as the app URL. Prisma uses `DATABASE_URL` and a separate `SHADOW_DATABASE_URL` for development migrations.
3. Review the [migrations](prisma/migrations/) and apply them to an empty local MySQL database with `pnpm exec prisma migrate deploy`. Inspect the [sample data script](prisma/seed.mjs) before using `pnpm seed`.
4. Start `pnpm dev` and open [the local application](http://localhost:3000). Inspect your event in the editor before adding a tournament.

The committed screens and data model are the reference for current behavior. Treat automated scheduling, bracket generation and reporting as areas to verify before running a real tournament.

## License and credit

The project uses the [MIT License](LICENSE.md). The file retains the original shadcn copyright notice. Third-party assets and names remain subject to their respective terms.
