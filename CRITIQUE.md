# Critique & Observations

Notes from working through the technical assessment. These are things I found
while setting up and fixing the three tickets, that fall outside their scope
but are worth flagging.

## Local Development / Docker Setup

Getting `docker compose up` running cleanly from a fresh clone surfaced
several issues:

1. **`backend/Dockerfile` missing `libyaml-dev`** — the `psych` gem's native
   extension fails to compile without it, breaking `bundle install` on a
   clean image build.

2. **`frontend/Dockerfile`'s committed `package-lock.json`** was generated on
   a different platform/architecture, triggering a known npm bug
   ([npm/cli#4828](https://github.com/npm/cli/issues/4828)) where the correct
   `@rollup/*` optional dependency isn't installed inside the Linux container.

3. **`docker-compose.yml`'s backend `command`** calls bare `rails`, but the
   Gemfile is configured with a local bundle path (`vendor/bundle`), so
   `rails` isn't on `PATH` — needs the `./bin/rails` binstub instead.

4. **`db/init.sql`** defines its own legacy `expenses`/`categories` schema
   and is mounted to MySQL's `docker-entrypoint-initdb.d/`, which runs
   *before* Rails migrations. Because the migrations use
   `if_not_exists: true`, they silently defer to whatever `init.sql` already
   created — which doesn't match the current schema (missing `date`, has an
   unused `payer_name`). This broke `db:seed` outright. Root cause of the
   ordering bug's *test setup*, not the bug itself, but worth noting the file
   is stale and conflicting.

5. **MySQL only grants `expense_user` access to the dev database** — the
   `MYSQL_DATABASE` env var only provisions one database, so
   `expense_system_test` has no grants and `db:test:prepare` fails with
   `Access denied`.

6. **Stale `tmp/pids/server.pid`** — since `backend/` is bind-mounted into
   the container, this file survives container restarts and causes Puma to
   refuse to boot with "a server is already running," even though no such
   process exists in the new container.

7. **`RAILS_ENV` is hardcoded to `development` in `docker-compose.yml`**,
   which silently defeats `rails_helper.rb`'s `ENV['RAILS_ENV'] ||= 'test'`
   safety net. Running `bundle exec rspec` inside the container without
   explicitly passing `-e RAILS_ENV=test` runs (and can corrupt) the
   **development** database, not the test database. This cost significant
   debugging time, since the resulting failures looked like flaky/leftover
   test data rather than an environment misconfiguration.

None of these are fixed in this PR — they're documented here as findings.
Happy to open follow-up PRs for any of them on request.

## Application-Level Findings

1. **No `amount`/`description` validation on `Expense`.** The existing spec
   `expenses_spec.rb` explicitly asserts that negative amounts and empty
   descriptions succeed (`expect(response).to have_http_status(:created)`),
   confirming this isn't an oversight in testing — the model genuinely has
   no validation for either field. Given BONUS-001 asked specifically for
   future-date validation, I kept that PR scoped and didn't add these, but
   they're a real gap for a finance-tracking app.

2. **A pre-existing spec assertion is incorrect.**
   `expenses_spec.rb:49` asserts `expect(json["amount"]).to eq("150.5")`,
   but the controller returns `amount.to_f`, which serializes as a JSON
   number, not a string. This fails independent of any of our changes and
   was present in the original baseline.

3. **Frontend swallows backend validation errors.** In
   `useExpenseForm.ts`'s `handleSubmit`, a failed `onSubmit` call is only
   `console.error`'d — the user gets no feedback if, say, the backend
   rejects a submission (once amount/description validation is eventually
   added, this becomes more visible).

4. **No frontend test suite exists** — nothing under `frontend/` runs via
   any test runner. Given the custom `useExpenseForm` validation logic and
   the new category-creation flow, this would be a good area to invest in.

5. **`ExpenseForm` sourced its category list from a hardcoded frontend
   constant** (`EXPENSE_CATEGORIES`) rather than the backend. Fixed as part
   of FEATURE-001, since it was blocking new categories from being usable,
   but flagging it here as it indicates the frontend and backend category
   lists could silently drift in general.

6. **`db/init.sql` and `db/schema.rb`/migrations describe two different,
   incompatible schemas** — the former has `payer_name` and no `date`
   column, the latter is the reverse. Given `init.sql` isn't used once you
   remove the Docker mount, it may be entirely dead/legacy and worth
   deleting rather than maintaining two divergent schema definitions.

## Summary

None of the above blocked completing the three required tickets, but they're
worth addressing for production-readiness, roughly in this priority order:
missing amount/description validation (data integrity), the `RAILS_ENV`
Docker gotcha (developer trust in CI/local parity), and the frontend error
handling gap (user experience).