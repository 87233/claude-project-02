# mediateka-api

REST API for a personal media list (Express 5, Prisma 7 with SQLite, Zod 4). Setup and scripts: `README.md`.

## Docs

- `PRD.md`: product, features and business rules. Read it before you change API behavior, validation or data rules, and before you add a feature.
- `ROADMAP.md`: planned tasks in priority order. Read it when you choose the next task or when a task touches a planned feature.

## Reuse before you write

Each feature lives in `src/<feature>/` as `*.router.ts` → `*.controller.ts` → `*.service.ts`, with Zod schemas in `*.schema.ts`. Extend these files and helpers.

- Validate body, query, params: `validate({ body, query, params })` in `src/middleware/validate.ts`.
- Require a logged-in user: `authenticate` as router middleware, then `getAuthUser(res)`, both in `src/middleware/authenticate.ts`.
- Session cookie: `readSessionToken`, `setSessionCookie`, `clearSessionCookie` in `src/middleware/authenticate.ts`.
- Hash a session token: `hashToken` in `src/helpers/hash-token.ts`.
- Status, rating and `completedAt`: `applyCompletionRule` in `src/media/completion-rule.ts`.
- Media response shape: `mediaSelect` and `MediaItem` in `src/media/media.service.ts`.
- Media fields: `mediaTypeSchema`, `mediaStatusSchema`, `ratingSchema`, `mediaIdParamsSchema` in `src/media/media.schema.ts`.
- Media bodies and list query: `createMediaSchema`, `updateMediaSchema`, `listMediaQuerySchema` in `src/media/media.schema.ts`.
- Auth bodies: `registerSchema`, `loginSchema` in `src/auth/auth.schema.ts`.
- HTTP errors: `createError(status, message)` from `http-errors`; `errorHandler` formats them.
- Environment variables: `env` in `src/config/env.ts`. Add a new variable to its schema and to `.env.example`.

## Checks

Run all three after a change; each must exit 0:

```sh
npm run typecheck
npm run lint
npm run format:check
```

## Pitfalls

- **Validated input**: read query and params from `res.locals.query` and `res.locals.params`; `req.query` is a read-only getter in Express 5. The parsed body replaces `req.body`.
- **Field errors**: throw a `ZodError` with a `path` for a field-level 400, as `applyCompletionRule` does. The error handler reports every `createError(400, …)` under `errors.body`.
- **Async handlers**: Express 5 forwards rejected promises to `errorHandler`. Throw from async handlers directly.
- **Ownership**: scope every `MediaItem` query by `userId` and answer 404 for another user's item. Return items through `mediaSelect`, which leaves out `userId`.
- **Enums**: SQLite stores `type` and `status` as plain TEXT with no CHECK constraint. The Zod schemas built from `generated/prisma/enums.ts` are the only guard.
- **Prisma client**: it is generated into `generated/` (gitignored). Import it from `generated/prisma/*.ts` and run `npx prisma generate` after a schema change.
- **TypeScript**: Node runs `.ts` files directly. Write imports with the `.ts` extension, use `import type` for types, and use union types and plain objects in place of TS `enum`, `namespace` and parameter properties (`erasableSyntaxOnly`).
- **Environment**: `src/config/env.ts` validates on import and exits the process when `DATABASE_URL` is missing.
- **Tests**: `vitest.global-setup.ts` deletes `test.db` and runs `prisma migrate deploy` on it. Test files share that one file and run one at a time; each starts with `prisma.user.deleteMany()`, which cascades to sessions and items.
- **Destructive commands**: `npm run db:reset` deletes all data in `dev.db`. Prisma refuses `migrate reset` from an AI agent until the user consents; ask the user first.
- **Formatting**: Prettier also checks Markdown files, including this one.
