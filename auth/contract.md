# Auth — HTTP contract

Managed user accounts for the app's **end-users**. The auth service runs inside the app's
own container group and stores its users in the app's own database. The app never hashes a
password, signs a token, or creates a users table.

> **This feature does not follow the hub's default conventions.** There is no
> `META_API_URL` and no `META_APP_TOKEN`: auth is not brokered through the platform, it
> runs next to the app. The bearer token on these calls is the **end-user's**, not the app's.

## Two base URLs — pick by who is calling

| Caller | Base | Why |
|---|---|---|
| The app's **server** code | `$META_AUTH_URL` (injected env var) | reachable only from your app's server |
| The **browser** (your frontend) | `/__meta/auth` — relative, on the app's own domain | `META_AUTH_URL` is not reachable from outside the group |

Paths below are shown without a base. Prepend whichever applies. Send
`Content-Type: application/json` on every POST/PUT.

## POST /signup
Creates an account. The account is **inactive** until the user confirms their address —
the platform sends that email, the app sends nothing.

- Body: `{ "email": "...", "password": "..." }`
- Response: `200` with the created user.
- A password that breaks the [password rules](#password-rules) answers `422`.

```bash
curl -sX POST "$META_AUTH_URL/signup" \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"..."}'
```

## POST /token?grant_type=password
Logs a **confirmed** user in. Note the query parameter — there is no `/login`.

- Body: `{ "email": "...", "password": "..." }`
- Response: `200` `{ "access_token": "...", "refresh_token": "...", "expires_in": 3600 }`
- An unconfirmed account does **not** return `200`.

```bash
curl -sX POST "$META_AUTH_URL/token?grant_type=password" \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"..."}'
```

## POST /token?grant_type=refresh_token
The `access_token` expires after `expires_in` seconds (≈1h). Keep the `refresh_token` from
login and exchange it for a fresh pair — you never re-ask for the password.

- Body: `{ "refresh_token": "..." }`
- Response: `200` `{ "access_token": "...", "refresh_token": "...", "expires_in": 3600 }` — a NEW
  refresh token too; store it and discard the old one.
- Anything other than `200` (expired/rotated refresh token) → the session is over; send the
  user back to log in.

```bash
curl -sX POST "$META_AUTH_URL/token?grant_type=refresh_token" \
  -H "Content-Type: application/json" \
  -d '{"refresh_token":"..."}'
```

## GET /user — this is how you validate a token
There is **no** token-introspection endpoint. To check an incoming
`Authorization: Bearer <access_token>`, replay it against `/user`:

- `200` → the token is valid; the body is the user. Read the field named `id` (a stable UUID) —
  it is `id`, not `sub` — and use it as the owner of the app's own rows:
  `{ "id": "<uuid>", "email": "user@example.com", "role": "authenticated", ... }`.
- **Any other status → reject.** An invalid token answers **`403`**, not `401`, so never
  test for `401` specifically.

Do this on the **server**. Never trust a token you only decoded client-side.

```bash
curl -s "$META_AUTH_URL/user" -H "Authorization: Bearer $ACCESS_TOKEN"
```

## PUT /user
Updates the signed-in user. `{"password":"..."}` takes effect immediately.
`{"email":"..."}` starts an email change: the platform mails **both** the old and the new
address, and the change lands only once both are confirmed.

```bash
curl -sX PUT "$META_AUTH_URL/user" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"password":"new-password"}'
```

## Password rules
Enforced on `POST /signup`, on every password change (`PUT /user`) and on a reset:

- at least 8 characters, with a lowercase letter, an uppercase letter and a digit;
- at most 72 characters (an accented letter or an emoji counts as more than one).

A password that is too long answers `400`. One that breaks another rule answers `422` with a
`weak_password` object:

```json
{ "code": 422, "error_code": "weak_password", "msg": "...",
  "weak_password": { "reasons": ["characters"] } }
```

`reasons` lists `length` and/or `characters`. Accounts created before the rules existed
keep logging in; their login response may carry a `weak_password` field, which is safe to ignore.

## Too many attempts
Sign-in, sign-up, password reset and email confirmation are limited per visitor address. Past the
limit they answer `429`: ask the user to wait a minute and try again, keep the form filled in, and
never retry in a loop.

The limit needs the visitor's address. Calls from the browser carry it already. When your **server**
calls these endpoints for a visitor, copy the `X-Real-IP` header of the visitor's request onto your
call, so each visitor is counted on their own.

## POST /recover
Starts a password reset: the user gets an email with a link to a ready-made page on your app's own
address (`/__meta/account/...`), sets the new password there and goes back to your app to log in
with it. Your app needs no "set a new password" page for this. Answers `200` also for an address
with no account. Show the same "check your inbox" message whatever the answer is, `429` included,
so your app never tells a visitor which emails are registered.

- Body: `{ "email": "..." }`

```bash
curl -sX POST "$META_AUTH_URL/recover" \
  -H "Content-Type: application/json" -d '{"email":"user@example.com"}'
```

## The emailed link — the session comes back in the URL **fragment**

The emails that confirm an address (sign-up, email change) link to a ready-made page on your
app's own address with one button. After the click the auth service redirects (`303`) to the app's
**home page** with the session in the URL fragment. If the app has a service worker, it must let
`/__meta/*` go to the network.

```
https://your-app.example.com/#access_token=eyJ...&refresh_token=...&expires_in=3600&type=signup
```

A fragment is **never sent to the server**. The app must read it in the browser:

1. On page load, take `window.location.hash`, strip the leading `#`, parse it with
   `URLSearchParams`.
2. `type=signup` → the address is confirmed. Store the session; the user is logged in.
3. `type=email_change` → the address is confirmed. The change completes when the other
   mailbox confirms too.
4. Clear the fragment afterwards (`history.replaceState`) so the token does not linger in
   the address bar or in `document.referrer`.

An app that looks for a query string instead of a fragment will silently break every
confirmation: the user lands on the home page and nothing happens.

## Mapping rules (any language/framework)
- **Protect a route:** read `Authorization`, call `GET /user` with it from the server,
  serve only on `200`. Store `user.id` as a foreign key on the app's rows.
- **Sign-up flow:** `POST /signup` → tell the user to check their inbox. Do not log them
  in; login fails until they confirm.
- **Reset flow:** a form that calls `POST /recover` → the "check your inbox" message. The
  ready-made page does the rest.
- **Password fields** (sign-up, new password): show the [password rules](#password-rules), check
  them before sending, and on a `weak_password` `422` ask for a stronger password without clearing
  the form.
- **Never** write a `users` table, hash a password, or verify a JWT yourself.
- The app's database gets a schema named `auth`, owned by the auth service. The app
  has no access to it, not even to read. Take the user from `GET /user`, store `user.id` on the
  app's own rows, and keep any user data the app needs to query (a display name, for example) in
  its own tables in `public`.
- `/__meta/*` on the app's domain belongs to the platform. Do not define routes there.

## Errors
Non-2xx responses carry the auth service's own JSON body. Do **not** branch on its error
strings — they are not part of any stability promise. Branch on the status code:
`200` = success, anything else = failure. A bad or expired end-user token gives `403`.
The exception is `weak_password` on a `422` ([password rules](#password-rules)).

Enabling the feature can fail from the dashboard with
`{ "error": { "code": "APP_ERROR.APP_AUTH.<CODE>" } }`: `DATABASE_REQUIRED` (the app
declared no database), `DATABASE_NOT_READY` (deploy the app once first), `NOT_AVAILABLE`
(not available right now; contact support).

## When the owner turns the feature off
The owner can turn user accounts off in the dashboard at any time. The running version keeps
signing users in until the next deploy; from that deploy on, the auth service is gone:
`META_AUTH_URL` is no longer set, and `/__meta/auth/*` is no longer routed to the auth service
(such a request reaches your app like any other path). Treat that like any failure: nobody is
signed in. The users are not deleted; they stay in the app's database, and turning the feature
back on brings them back.

## Changelog
- 2026-12-18: the app's database login cannot read the `auth` schema: link rows by the `id` from
  `GET /user`. A password that is too long answers `400`. Show the same message for every answer of
  `POST /recover`.
- 2026-12-17: the new password is set on a ready-made page on the app's address, and confirming an
  address takes a click on one. The emails carry the app's name as the sender. A link is
  used only when the button on the page is clicked. An app that still handles `type=recovery` keeps working; that code is
  no longer reached.
- 2026-12-16: too many attempts (`429`) and the `X-Real-IP` header for calls from your server.
- 2026-10-07: what the app sees once the owner turns the feature off (section above); the
  users are kept.
- 2026-09-18: `reasons` is `length` and/or `characters`.
- 2026-09-15: password rules: at least 8 characters with a lowercase letter, an uppercase
  letter and a digit. A weak password answers `422` with `weak_password`.
- 2026-07-10 — initial contract. `POST /signup`, `POST /token?grant_type=password`,
  `POST /recover`, `GET /user` (validation: `200` = valid, `403` = invalid), `PUT /user`.
  Emailed links redirect to the app root with the session in the URL fragment.
