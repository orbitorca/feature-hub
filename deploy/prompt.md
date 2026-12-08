# Deploy — agent prompt

Paste this into the app's coding agent BEFORE wiring any feature. It makes any app deployable on the platform, in any language. Full reference: [`contract.md`](contract.md).

```
This app deploys as ONE Docker container on a hosting platform. Make it comply:

- A Dockerfile in the repo root is optional for common stacks (Node, Python, Go, Ruby, PHP,
  Java, static sites with index.html): the platform builds from what the project declares
  (the build script, then the start script as the server). Add a Dockerfile only for anything
  else (FROM <base>, CMD starting a long-lived HTTP server); it always wins when present.
- The server MUST listen on 0.0.0.0 and process.env.PORT (the platform sets PORT=8080).
  Never bind 127.0.0.1/localhost. The process must stay running — if it exits or throws
  on boot it crash-loops (it will NOT "deploy anyway").
- Install deps with a PLAIN install (npm install / pnpm install / yarn install) — it needs
  no committed lockfile. Use a frozen/clean install (npm ci, --frozen-lockfile) ONLY if you
  really generated + committed the lockfile. NEVER hand-write a lockfile (a fake one fails
  npm ci with ETARGET/integrity errors). Unsure → npm install.
- Read all config from environment variables; never hardcode or commit secrets. The
  platform injects and locks PORT and any META_* var, and DATABASE_URL while the app has a
  platform database (without one, the owner sets the URL of the database the app uses). Anything named META_*
  is a SECRET — use it only in server-side code, never in the browser.

- Is this a static/SPA site with no server? Auth and Payments are SERVER-ONLY (they use a
  secret token and enforce checks the user must not bypass). If you add either, you MUST
  add a small backend (any language) and call them from there — you cannot do it in the
  browser.

- Database (only if you store data): connect via process.env.DATABASE_URL (managed
  Postgres). Do NOT enable SSL — the DB link is on a private network and does not offer
  SSL (node-postgres: `ssl: false`; never `sslmode=require`), otherwise you get "server
  does not support SSL connections" and crash-loop. The `public` schema ALREADY EXISTS —
  create your tables in it with `CREATE TABLE IF NOT EXISTS public.<name> (...)`. Do NOT
  run `CREATE SCHEMA` (you are not the DB owner → it fails with "permission denied for
  database" and the app crash-loops). If accounts are enabled, an `auth` schema appears
  and is read-only to you — keep your tables in `public`, link by the auth user.id.

- The container disk is EPHEMERAL — every deploy/restart starts from a clean image and
  local writes are lost. Persist everything that matters in the database (DATABASE_URL):
  no user uploads, SQLite or data files on disk. /tmp scratch during a process's life is
  fine.

- One request to the app (form post, file upload) carries at most 25 MB; a bigger one is
  refused with 413 before the app sees it. Send larger files from the browser straight to
  an external object store.

- The `/__meta/*` path prefix on your domain is reserved by the platform — do not add
  routes under it.

- Log to stdout/stderr (console.log / print), never to files: those two streams are the
  only place the platform reads your app's logs from.

- Environment variables exist at RUN time only: the image is built without any of them.
  Nothing may need a key, a database or an external service while the image builds
  (e.g. `next build` evaluating a module that creates a Stripe client at the top level):
  create clients lazily inside handlers, or mark such pages dynamic.

- Every HTML page MUST be a full document with <html>, <head> and <body>: the platform
  inserts its scripts (traffic analytics) right before </head>, so a page served without
  one gets nothing and is not counted.

- The image may take at most 5000000000 bytes (5.00 GB) UNPACKED. Keep it small: a
  .dockerignore without .git/node_modules/build output/media, a multi-stage build that
  copies only what runs, production dependencies only. Do NOT judge the size by
  `docker images` (its number differs between Docker versions). Check it with the
  check-image-size.sh script from the same folder and commit as this prompt:
  curl -fsSL <its address> | sh
  and ship only when it prints OK.
```
