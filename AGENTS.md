# AGENTS.md

Short guide for AI agents contributing here.

- **Purpose**: Express 5 + TypeScript API for garage-sale items. Entrypoint `src/server.ts`; `/` returns text, `/health` returns `{ success: true, message: "Backend running" }`. CORS + JSON body parsing are global.
- **Config**: `src/config.ts` loads `.env` via `dotenv` and `requireEnv` (throws if missing). Required keys: `PORT`, `MONGODB_URI`, `DB_NAME`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `S3_BUCKET_NAME`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_SUCCESS_URL`, `STRIPE_CANCEL_URL`. Add new vars through `requireEnv` and document them (consider a `.env.example`).
- **DB access**: Use `connectToDatabase()` from `src/db/connect.ts`; it is idempotent and tracks connection state. Do not create new Mongoose connections elsewhere.
- **Data model**: `src/models/Item.ts` defines the `Item` schema: `title`, `description`, `price` (min 0), `category`, `photos` (array of `{ url, key }`), `isSold` default `false`, timestamps enabled. Reuse/extend this model instead of ad-hoc collections.
- **Routing pattern**: Routes currently live in `src/server.ts`. Add new endpoints there or refactor into routers; return JSON for APIs. Middlewares already include CORS and `express.json()`.
- **Scripts**: `npm run dev` (nodemon on `src/server.ts`), `npm run build` (tsc to `dist`), `npm start` (runs `dist/server.js`). `npm test` intentionally fails (placeholder); create real tests before using CI.
- **Release workflow**: Conventional Commits required. Use `npm run release` or `release:{patch|minor|major}` (via standard-version); first release uses `npm run release:first`. Push with `git push --follow-tags origin main`.
- **Dependencies**: Runtime: Express 5, Mongoose 9, CORS, dotenv. Dev: TypeScript 5, ts-node, nodemon, standard-version. Target runtime is compiled JS in `dist`.
- **Common pitfalls**: Missing env vars crash startup; ensure Mongo reachable and `DB_NAME` correct. Reuse `connectToDatabase()` to avoid multiple connections. Keep code ASCII, match existing formatting (no linter). `npm test` fails by design.
- **Contribution notes**: Prefer small, focused PRs. When adding config or routes, keep responses consistent and document expected shapes in code comments if non-obvious.
