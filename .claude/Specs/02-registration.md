# Spec: Registration

## Overview
This step implements account creation for Spendly. The `GET /register` route and
`register.html` template already exist (they render a form that POSTs to
`/register`), but there is no handler for the submission yet. This step adds the
`POST /register` route: it validates the submitted name/email/password, rejects
duplicate emails, hashes the password with werkzeug, inserts the new user into
the existing `users` table, and redirects to `/login` with a success message.
Session creation and login itself are out of scope — that belongs to the
Login/Logout step (Step 3), which is why `/profile` and `/logout` are still
stubs after this step.

## Depends on
- Step 1 — Database Setup (`database/db.py` with `get_db()`, `init_db()`,
  `seed_db()` and the `users` table already exist and are complete).

## Routes
- `POST /register` — validate form input, create the user, redirect to
  `/login` on success or re-render `register.html` with an inline error on
  failure — public

No changes to `GET /register` or `GET /login`.

## Database changes
No schema changes. The `users` table (`id`, `name`, `email` UNIQUE NOT NULL,
`password_hash`, `created_at`) already supports registration as-is.

Two new functions are needed in `database/db.py` (verified against its current
contents — neither exists yet):
- `get_user_by_email(email)` — returns the matching row or `None`, used to
  check for duplicates before insert
- `create_user(name, email, password_hash)` — inserts a new row into `users`
  and returns the new user's id

## Templates
- **Create:** none
- **Modify:**
  - `templates/login.html` — display a flashed success message (e.g. "Account
    created — sign in below") above the form when present
  - `templates/base.html` — add a shared flash-message block (using
    `get_flashed_messages()`) in `main.html`'s content area so any page can
    surface one; register.html continues to use its existing `{% if error %}`
    pattern for inline validation errors instead of flash, since those errors
    re-render the same page rather than redirecting

## Files to change
- `app.py` — add `POST /register` route; import `flash`, `redirect`,
  `request`, `url_for`, `get_flashed_messages` as needed; set `app.secret_key`
  (required for `flash()` to work — currently unset)
- `database/db.py` — add `get_user_by_email()` and `create_user()`
- `templates/login.html` — render flashed messages
- `templates/base.html` — add flash-message block
- `static/css/style.css` — add a `.flash-success` style (reuse the existing
  `.auth-error` pattern/CSS variables, don't hardcode new hex values)

## Files to create
None.

## New dependencies
No new dependencies. `werkzeug.security.generate_password_hash` is already
used in `database/db.py` and ships with Flask.

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only (`?` placeholders)
- Passwords hashed with werkzeug (`generate_password_hash`) — never store or
  log plaintext passwords
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Validate server-side, not just via HTML5 `required`/`type=email`: name and
  email non-empty (trimmed), email contains `@`, password at least 8
  characters
- Check for a duplicate email via `get_user_by_email()` before inserting;
  show the inline error on `register.html` ("An account with this email
  already exists.") rather than letting a `UNIQUE` constraint raise
- On any validation failure, re-render `register.html` (via `render_template`,
  not a raw string) with the submitted `name`/`email` repopulated and an
  `error` message — never lose the user's input
- On success, redirect (`302`) to `/login`, don't render it directly, so a
  page refresh doesn't resubmit the form

## Definition of done
- [ ] `GET /register` still renders the form (unchanged behavior)
- [ ] Submitting valid name/email/password (8+ chars) creates a new row in
      `users` with a hashed (not plaintext) password, then redirects to
      `/login`, where the flashed success message is visible
- [ ] Submitting an email that's already registered re-renders
      `register.html` with an inline error and does not create a duplicate row
- [ ] Submitting a password under 8 characters, or an empty name/email,
      re-renders `register.html` with an inline error and does not create a
      row
- [ ] Inspecting `spendly.db` after a successful registration shows
      `password_hash` as a werkzeug hash string, never the raw password
- [ ] `app.py` and `database/db.py` contain no f-string-interpolated SQL —
      only `?` placeholders
- [ ] No new pip packages were added to `requirements.txt`
