# Deploy — app compatibility contract

Everything the platform needs to build and run your app — for ANY language or framework, and ANY kind of app. Read this before wiring any feature (auth, payments, …). Paste-ready version: [`prompt.md`](prompt.md).

## 1. What the platform runs

- A **`Dockerfile` in the root is optional for common stacks**: Node (Next.js, Vite, Express and other `package.json` projects), Python, Go, Ruby, PHP, Java, and static sites with an `index.html` at the top. Without one the platform builds the app from what the project declares (the `build` script runs at build time, the `start` script starts the server; the readiness scan says what it will do). A `Dockerfile`, when present, **always wins**: it starts `FROM <base-image>` and has a `CMD`/`ENTRYPOINT` that starts a **long-lived HTTP server**. A file named differently or kept in a subfolder (`Dockerfile.txt`, `app/Dockerfile`) is treated as your recipe and blocks the deploy until it is renamed or moved; a stack the platform cannot recognise blocks with a request for a `Dockerfile`.
- The platform builds the image and runs ONE container with `PORT=8080`. Your server MUST **listen on `0.0.0.0` and `process.env.PORT`** (i.e. `0.0.0.0:8080`). Listening on `127.0.0.1`/`localhost` = unreachable → the deploy fails its health check. `EXPOSE` is irrelevant. The readiness scan refuses to build an app whose start command or server line pins another port or binds localhost, and warns about a development server (`next dev`, bare `vite`, `nodemon`, `--reload`) in the start command.
- The process must **stay running**. A container whose main process exits — a one-shot script, or a server that throws on boot — is a deploy failure. If your startup code can fail (e.g. a database call), it will **crash-loop**, not "deploy anyway": fix the cause.
- **Install dependencies with a PLAIN install, not a frozen one** when you write the Dockerfile yourself. Use `npm install` (or `pnpm install` / `yarn install`) in the Dockerfile — it resolves dependencies without needing a committed lockfile. Use a FROZEN/clean install (`npm ci`, `pnpm install --frozen-lockfile`, `yarn --frozen-lockfile`, `pip … --require-hashes`) **only** when you ACTUALLY generated the lockfile by running a real install and committed it. **NEVER hand-write a lockfile** — a fabricated one fails `npm ci` with cryptic `ETARGET`/integrity errors (and `npm ci` doesn't accept `--frozen-lockfile`, that's a pnpm/yarn flag). When unsure, `npm install` is the safe default.

## 2. Static app vs. server app — pick correctly

- A **purely static** site (HTML/CSS/JS, no server process) is fine **only if it uses no server-only feature**.
- **Auth and Payments are server-only.** They use platform secrets and enforce checks where the end-user cannot tamper. **If you add auth or payments to a static/SPA app, you MUST add a backend** (any language — Node, Python, Go, PHP, Ruby, …) and make those calls from it. They cannot be done from the browser alone. When unsure, ship a small HTTP server and put the feature calls there.

## 3. Configuration & secrets

- Read all config from **environment variables**. Never hardcode or commit secrets.
- The platform injects and **locks** these (you cannot set them): `PORT` (always 8080), `DATABASE_URL` (while your app has a database of ours; an app without one may set its own, e.g. Supabase or Neon), and anything starting with `META_` (feature brokers). Your OWN keys (e.g. an LLM API key) are added in the app's Env-vars panel and arrive as env vars too.
- Any `META_*` value is a **platform secret** — use it only in server-side code, never expose it to the browser.
- **Env vars exist at RUN time only.** The image is built without any of them (no `--build-arg`, no owner keys): a build step that instantiates an SDK or opens a database connection fails (Next.js `next build` collecting static pages with a Stripe client at module top level, a `prisma generate` that needs `DATABASE_URL`). Initialise clients lazily, inside request handlers, or mark such pages dynamic; never read a key at import time. Run database migrations when the server starts (in the `start` script, `prisma migrate deploy && next start`, or in the Dockerfile `CMD`), never at build time (a `build` script, a `RUN` step); the scan warns about one there.

## 4. Database (only if your app stores data)

- Connect via **`process.env.DATABASE_URL`** (a managed Postgres we run). Use the host/port from the string exactly as given — do not point at `localhost`, do not ship a database inside your image.
- **Do NOT enable SSL for the database connection.** With it on, the connection fails with `Error: The server does not support SSL connections` and the app crash-loops. In node-postgres pass `ssl: false` (or omit `ssl`); do not set `sslmode=require`.
- The **`public` schema ALREADY EXISTS** and you create your tables in it. **Do NOT run `CREATE SCHEMA`** (not even `CREATE SCHEMA IF NOT EXISTS public`): your role is not the database owner/superuser, so it fails with `permission denied for database` and your app crash-loops on boot. Create tables directly:

  ```sql
  CREATE TABLE IF NOT EXISTS public.<name> ( ... );
  ```

  You have full rights **inside `public`** (create tables/indexes, read/write) — run your own migrations there, idempotently, on startup.
- If end-user accounts (auth) are enabled, an **`auth` schema** also appears in your database; it is the platform's and your app has no access to it, not even to read. Keep your own tables in `public`; link a row to a user by the `id` from `GET /user`.

## 5. Disk is ephemeral — persist in the database

- The container filesystem is **scratch space**: every deploy/restart starts from a clean image, and anything written locally is gone. This is by design — the app is **stateless**.
- Anything that must survive goes in your **database** (`DATABASE_URL`): user uploads, application state, records. Do NOT keep data in local files or SQLite — it silently disappears on the next deploy.
- Writing to `/tmp`/caches during the process's life is fine; just never treat the disk as storage.
- One request to your app (a form post, a file upload) carries at most **25 MB**. A bigger one is refused with `413` before your app sees it, so send larger files from the browser straight to an external object store.

## 6. Reserved

- The **`/__meta/*`** path prefix on your app's domain is the platform's — served before your app sees the request. Do NOT define routes under it.
- Paths that name private files (`.env` and its variants, `.git`, `.git-credentials`, `.svn`, `.hg`) always answer `404` on your app's address. Do NOT serve anything there.

## 7. Logs go to stdout/stderr

- Write logs to **standard output and standard error** (`console.log`, `print`, your logger's console transport). Those two streams are the ONLY thing the platform reads: the Logs view in the panel, the platform agent, and the diagnosis of a container that died on boot.
- Do NOT log to files inside the container. Nobody can read them, and the disk is wiped on every deploy.

## 8. Health

- The platform sends your server `GET /__meta/health` on `:8080` (the platform leaves these requests out of the logs it shows you). **Any answer counts as healthy**, a 404 or 500 included; only a closed port fails. No health endpoint is required.

## 9. Image size

- The built image may take at most **5.00 GB unpacked (5000000000 bytes)**: the sum of every layer after decompression, which is what it takes on disk. An image of exactly 5000000000 bytes passes; one byte more is refused before it is stored, and the build error says the size and the limit in bytes.
- `docker images` shows a different number depending on the Docker version (with the newer image store it includes a compressed copy), so do not compare it with the limit. Check with the script `check-image-size.sh` that sits next to this file, at the same commit: take this file's address, replace `contract.md` with `check-image-size.sh`, and run in the project root:

  ```
  curl -fsSL <that address> | sh
  ```

  It builds the image for `linux/amd64` the way the platform does and prints `OK` or `TOO LARGE` with both numbers in bytes. A base image that moved since can shift the result by a few MB, so keep a margin.
- To stay small: a `.dockerignore` that leaves out `.git`, `node_modules`, build output, tests and media; a multi-stage build that copies only what runs into a slim final stage; production dependencies only; no datasets or model weights baked in.
- A build that writes an extreme amount to disk while it runs is stopped too, with the limit in the error.

## 10. HTML pages need a `<head>`

- Platform features that add something to your pages (traffic analytics today) do it by inserting a `<script>` right before the first **`</head>`** of every `text/html` response. A page served without a `<head>` element, for example a bare `<h1>…</h1>` string or a fragment, gets nothing added, so analytics counts nothing for it. Serve full documents: `<!doctype html><html><head>…</head><body>…</body></html>`.

## Pre-deploy checklist

- [ ] A common stack the platform builds on its own (Node, Python, Go, Ruby, PHP, Java, static site with `index.html`), or a `Dockerfile` in root with `FROM` + `CMD` starting a long-lived HTTP server.
- [ ] Deps installed with a plain `npm install` (not `npm ci`) — unless you truly generated + committed a real lockfile.
- [ ] Listens on `0.0.0.0` and `process.env.PORT` (8080).
- [ ] Using auth or payments? → the app HAS a server, and those calls run server-side.
- [ ] Has a database? → connects via `DATABASE_URL`; tables created with `CREATE TABLE ... public.*` — **never `CREATE SCHEMA`**.
- [ ] Persistent data lives in the database — nothing important written to local files/SQLite (disk is wiped on every deploy).
- [ ] No secrets committed; every `META_*` used server-side only.
- [ ] No routes under `/__meta/*`.
- [ ] Logs go to stdout/stderr, not to files.
- [ ] The image is at most 5000000000 bytes unpacked: `check-image-size.sh` prints OK.
- [ ] Every HTML page is a full document with a `</head>` (analytics is inserted there).
- [ ] Nothing in the build (the `build` script or the Dockerfile's build steps) needs a key, a database or an external service (env vars exist at run time only).

## Changelog
- 2026-12-18 — section 4: no SSL on the database connection; the app has no access to the `auth` schema, not even to read. Section 6: private file paths always answer `404`.
- 2026-10-22 — section 5: a request to the app carries at most 25 MB; a bigger one gets `413` before the app sees it.
- 2026-10-13 — section 1: a `Dockerfile` is optional for common stacks; the platform builds from what the project declares, a `Dockerfile` always wins. Section 3: migrations run from the `start` script or the `CMD`, never at build time.
- 2026-10-12 — sections 1 and 3: the readiness scan checks the port and host the app listens on (block), a development server in the start command and a migration in a `RUN` step (warn). Section 8: health requests are left out of the logs the platform shows.
- 2026-12-08 — section 9: the size check script is taken from the same commit as this file, never from a moving branch.
- 2026-10-12 — section 3: `DATABASE_URL` is settable by the owner while the app has no database of ours.
- 2026-10-09 — section 8: health is a `GET /__meta/health` request; any answer counts, only a closed port fails.
- 2026-10-08 — section 3: env vars exist at run time only, the build sees none of them.
- 2026-10-07 — section 10: HTML pages need a `</head>`; platform features are inserted there, a page without one gets no analytics.
- 2026-10-06 — section 9: image size limit 5 GB (was 15 GB), `check-image-size.sh`.
