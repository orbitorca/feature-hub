# Auth — agent prompt

Paste this into the app's coding agent. It wires a managed authentication service that
runs beside the app; the app never hashes passwords or signs tokens. Full endpoint
reference: [`contract.md`](contract.md).

Unlike the other features, auth uses **no** `META_API_URL` and **no** `META_APP_TOKEN` —
the bearer token on these calls belongs to the app's end-user.

```
You have a managed Auth service for this app's end-users.
Two base URLs — do NOT hardcode either:
  - from SERVER code:  $META_AUTH_URL   (injected env var)
  - from the BROWSER:  /__meta/auth     (relative, on this app's own domain)
The owner can turn the feature off at any time: after the next deploy $META_AUTH_URL is not
set and /__meta/auth answers like any other path of the app. The app MUST still start and
serve without it (read the variable lazily, never require it at boot) and treat that like
"nobody is signed in". The users are kept and come back when the feature is turned on again.
Do NOT hash passwords, do NOT create a users table, do NOT sign or verify JWTs yourself.

- Register:
    POST /signup   {"email","password"}  ->  200
    The account is INACTIVE until the user confirms their address. The platform sends
    that email. Tell the user to check their inbox; do not log them in yet.

- Log in (note: it is /token with a query param, there is no /login):
    POST /token?grant_type=password   {"email","password"}
      ->  200 { "access_token", "refresh_token", "expires_in" }
    The access_token EXPIRES after ~1h. You MUST implement refresh — skip it and EVERY user is
    silently logged out an hour after logging in. Keep the refresh_token. When a protected call
    starts returning 403 (the token expired), get a fresh pair:
      POST /token?grant_type=refresh_token   {"refresh_token"}  ->  200 { access_token, refresh_token }
    Store the NEW refresh_token, retry once. If the refresh itself is not 200, the session is
    over — clear the stored tokens and send the user back to log in. Don't leave them stuck.

- Password rules (the service enforces them on /signup and every password change):
    at least 8 characters, with a lowercase letter, an uppercase letter and a digit;
    at most 72 characters (an accented letter or an emoji counts as more than one).
    Show the rules next to every password field and check them in the form before sending.
    A weak password answers 422 with a `weak_password` object, a too long one answers 400:
    say which rule it breaks and keep the form filled in. Never show it as a generic error.

- Too many attempts: sign-in, sign-up, password reset and email confirmation are limited per
    visitor address and answer 429 past the limit. Ask the user to wait a minute, keep the form
    filled in, never retry in a loop. If your SERVER calls these endpoints for a visitor, you
    MUST copy the X-Real-IP header of the visitor's request onto the call, so each visitor
    is counted on their own.

- Protect a route (ALWAYS on the server):
    GET $META_AUTH_URL/user   with the caller's  Authorization: Bearer <access_token>
      ->  200 = valid; the body is the user.
    ANY other status = reject the request. An invalid token answers 403, NOT 401 —
    never test for 401 specifically, test for "not 200".
    Store user.id as the owner of every record this user creates.

- Password reset:
    POST /recover   {"email"}  ->  200, also for an unknown address. Show the same
    "check your inbox" message whatever the answer is, 429 included: never tell a visitor
    which emails exist.
    The emailed link opens a ready-made page on your app's own address (/__meta/account/...),
    which takes the new password and sends the user back to your app to log in. Do NOT build a
    "set a new password" page for it.

- The emailed confirmation link opens a ready-made page on your app's address with one
  button; the click sends the user to your HOME PAGE with the session in the URL FRAGMENT, which never reaches your server:
      https://your-app.example.com/#access_token=...&refresh_token=...&type=signup
  The fragment fields are named `access_token`, `refresh_token` and `type` — NOT `token`.
  Read `access_token`; a `token` param does not exist, and reading it makes the emailed link
  silently do nothing.
  On page load, parse window.location.hash (strip "#", then URLSearchParams):
    type=signup    -> address confirmed; store the session and log the user in.
  Then clear the fragment with history.replaceState so the token does not linger.
  A service worker, if the app has one, must let /__meta/* go to the network.

- Changing an address: PUT /user {"email"} mails BOTH the old and the new address; the
  change lands only when both are confirmed.

Reserved by the platform: the `/__meta/*` path prefix on this app's domain, the `auth`
schema in this app's database (you have NO access to it, not even SELECT: link your rows by the
`id` from GET /user and keep the user data you need in your own tables in `public`),
and the env vars PORT, DATABASE_URL (this app has a platform database) and anything starting
with META_.

Verify before finishing:
  1. POST /signup with a new address -> 200, and an email arrives.
  2. POST /token?grant_type=password BEFORE confirming -> not 200.
  3. Click the emailed link -> the home page reads the fragment -> login now returns a token.
  4. A protected route with a garbage token -> your server rejects it.
  5. Sign up with abc12345 (no uppercase letter) -> 422, and the form tells the user why.
```
