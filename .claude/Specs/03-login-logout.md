# Spec: Login and Logout

## Overview
This step wires up real authentication for Spendly. `GET /login` already renders
`login.html`, but the form doesn't submit anywhere functional, and `GET /logout` is
still a placeholder string. This step adds session-backed sign-in (verifying email +
password against the `users` table) and sign-out (clearing the session), and updates
the shared nav so it reflects whether a visitor is signed in. It builds directly on
the `users` table and `get_user_by_email()` helper introduced in the registration step.

## Depends on
- Step 1 — Database Setup (`users` table, `get_db()`)
- Step 2 — Registration (`get_user_by_email()`, password hashing with werkzeug,
  `auth-*` CSS classes, `register.html` patterns)

## Routes
- `GET /login` — render the sign-in form; redirects to `/` if already logged in —
  public
- `POST /login` — validate credentials, start a session, redirect to the landing
  page (`/`) with a success flash on success, or re-render the form with an error
  on failure — public. (Redirects to `/` rather than `/profile` because `/profile`
  is still a Step 4 stub — see below.)
- `GET /register` / `POST /register` — redirects to `/` if already logged in,
  otherwise unchanged from Step 2 — public
- `GET /logout` — clear the session and redirect to the landing page — logged-in
  (safe to hit while logged out too — just redirects)

## Database changes
No database changes. `get_user_by_email(email)` in `database/db.py` already returns
the row (including `password_hash`) needed to verify credentials.

## Templates
- **Modify:** `templates/login.html` — change `action="/login"` to
  `action="{{ url_for('login') }}"` (hardcoded URL is a CLAUDE.md violation copied
  from before this step); add the same `{% if error %}` handling pattern already
  used in `register.html` (already present — keep as is, just confirm it renders
  the new error message).
- **Modify:** `templates/base.html` — nav currently always shows "Sign in" /
  "Get started". Make it session-aware: when a user is logged in, show their name
  (or "Profile") linking to `{{ url_for('profile') }}` and a "Log out" link to
  `{{ url_for('logout') }}` instead of the "Sign in" / "Get started" links.

## Files to change
- `app.py` — add `POST` handling to the existing `/login` route; implement
  `/logout` (replace the placeholder string return with a session clear + redirect)
- `templates/login.html` — fix hardcoded form action
- `templates/base.html` — session-aware nav links

## Files to create
None.

## New dependencies
No new dependencies. `werkzeug.security.check_password_hash` is already available
(werkzeug ships with Flask, and `generate_password_hash` is already imported in
`app.py`).

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only (already satisfied by existing `get_user_by_email`)
- Passwords verified with `werkzeug.security.check_password_hash` — never compare
  plaintext passwords
- Use Flask's built-in `session` (signed cookie, uses the existing `app.secret_key`)
  — no new session/auth libraries
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Never hardcode URLs in templates — always use `url_for()`
- Keep DB access inside `database/db.py`; `app.py` only calls existing helpers and
  does credential-comparison logic, same pattern as the `/register` route
- Do not implement `/profile`, `/expenses/add`, or the other later-step stubs —
  leave their placeholder strings untouched

## Definition of done
- [ ] Visiting `/login` and submitting the demo seed credentials
      (`demo@spendly.com` / `demo123`) redirects to `/` with a "Signed in
      successfully." flash message (not `/profile`, since that route is still
      the Step 4 stub and would show a raw placeholder string)
- [ ] Submitting `/login` with a wrong password re-renders `login.html` with an
      error message and the email field is not silently dropped
- [ ] Submitting `/login` with an email that doesn't exist shows an error instead
      of a stack trace
- [ ] After a successful login, the nav bar (visible on every page via `base.html`)
      shows a "Log out" link instead of "Sign in" / "Get started"
- [ ] Visiting `/logout` while logged in clears the session and redirects to `/`
- [ ] After logout, the nav bar reverts to showing "Sign in" / "Get started"
- [ ] Visiting `/logout` while already logged out does not error — it just
      redirects
- [ ] `templates/login.html` form posts via `url_for('login')`, not a hardcoded path
- [ ] While logged in, visiting `/login` or `/register` (GET) redirects to `/`
      instead of rendering the form
