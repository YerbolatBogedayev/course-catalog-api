# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy, PostgreSQL, Alembic migrations,
GraphQL on Strawberry, and JWT login with roles (Labs 4–9, "Advanced Web Technologies").

## How to run

You need Python 3.11 or newer and PostgreSQL 16 or newer.

Once, as the `postgres` superuser, create the role and the database:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

Then, from the project folder:

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
cp .env.example .env

# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1
Copy-Item .env.example .env

# Generate the key that signs the tokens and put it into .env as SECRET_KEY=<the result>
# (at least 32 characters: the application does not start without a key)
python -c "import secrets; print(secrets.token_hex(32))"

pip install -r requirements.txt
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
python seed_users.py
alembic check
fastapi dev main.py
```

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql.

Check scripts (with the server running, in a second window):
`python check_users.py` (4 of 4), `python try_auth.py` (6 of 6),
`python try_tokens.py` (9 of 9), `python try_timing.py`, `python try_access.py`
(14 of 14), `python try_errors.py` (5 of 5), `python try_graphql_access.py` (9 of 9),
`python try_graphql.py` (8 of 8), `python try_n_plus_1.py` (4 and 4 SQL queries),
`python measure.py`, `python scan_routes.py` and `python scan_graphql.py`.

Demo users (course passwords; a real project never publishes them):

| E-mail | Role | Password |
|--------|------|----------|
| admin@example.com | admin | admin-demo-password |
| aigerim@example.com | student (student 1) | aigerim-demo-pass |
| daniyar@example.com | student (student 2) | daniyar-demo-pass |
| asel@example.com | student (student 3) | asel-demo-password |

`seed.sql` also clears `users`: after it, always run `python seed_users.py`.
`.env` (it holds `SECRET_KEY`) is never committed; `.env.example` has the key without a value.

## Access matrix

The codes come from `python try_access.py` (14 of 14 as expected). The "—" cell: the
administrator has no student profile, so there is nobody to enroll "for yourself".

| Request | Anonymous | Student | Administrator |
|---------|-----------|---------|---------------|
| `GET /courses` | 200 | 200 | 200 |
| `GET /me` | 401 | 200 | 200 |
| `GET /enrollments` | 401 | 403 | 200 |
| `POST /enrollments`, for yourself | 401 | 201 | — |
| `POST /enrollments`, for another | 401 | 403 | 201 |

## Open spots

Found by `scan_routes.py` (11 routes, 8 of them answer without a token) and
`scan_graphql.py` (11 fields, only `Query.me`, `Query.students` and `Student.email`
are closed); not closed in this lab.

| Route or field | Verdict | How to close it |
|----------------|---------|-----------------|
| `GET /` | by design: a health check with no data | nothing to close |
| `GET /courses` | by design: the public catalog | nothing to close |
| `GET /courses/{id}` | by design: the public catalog | nothing to close |
| `POST /courses/{id}/like` | hole: an anonymous client can like without limit and inflate the counter | require login and keep one like per user (a `likes` table with a unique pair) |
| `POST /students` | hole: anyone can create student records | admin only, or create the student together with a registered user |
| `GET /students/{id}` | hole: anyone can read a student's name and e-mail by guessing numbers | `CurrentUser` plus `can_access_student` |
| `GET /students/{id}/enrollments` | hole: anyone can see another student's enrollments | `CurrentUser` plus `can_access_student` |
| `GET /stats/courses` | by design: only totals per course, no personal data | admin only if the numbers become sensitive |
| GraphQL `courses` | by design: the public catalog | nothing to close |
| GraphQL `course` | by design: the public catalog | nothing to close |
| GraphQL `student` | hole: the name is readable by anyone who guesses an id (only `email` is closed) | `IsSelfOrAdmin` on the query, or on `name` too |
| GraphQL `enrollments` | hole: the list of all enrollments is public | `IsAdmin` on the query |
| GraphQL `Course.enrollments` | hole: shows who is enrolled in a course, and through `student` their names | `IsAdmin` on the field |
| GraphQL `Student.enrollments` | hole: anyone can read another student's enrollments | `IsSelfOrAdmin` on the field |
| GraphQL `enroll` | hole: REST requires login and an owner check, this door has neither, so anyone can enroll anyone | the same rule as in REST (`CurrentUser` and `can_access_student`), best placed in the `services` layer so both doors share it |
| GraphQL `likeCourse` | hole: the same as the REST like | the same fix as for the REST like |

## Threat table

| Where | What can break | How it is covered | How I checked |
|-------|----------------|-------------------|---------------|
| The login form | guessing passwords; finding out which e-mails are registered from the error text or from the response time | one message "Incorrect email or password" for both cases, `DUMMY_HASH` so an unknown e-mail costs the same time, Argon2id makes every attempt expensive | `try_auth.py` (6 of 6), experiment 2 |
| Passwords and the key | a database leak exposes passwords; a weak or published key lets anyone sign tokens | only Argon2id hashes with a salt are stored; `SECRET_KEY` is required, at least 32 characters, lives in `.env` outside git | `check_users.py` (every hash starts with `$argon2id$`), experiment 1, `git ls-files` shows no `.env` |
| Token and role | a forged or edited token, the `none` algorithm, an expired token, another issuer, a role raised by hand | the signature is checked with a fixed algorithm list, `iss` and `exp` are required, and the role is read from the database on every request, not from the token | `try_tokens.py` (9 of 9), experiments 3 and 4 |
| Permissions on objects | a student acting for another student; a closed GraphQL field leaking through another path | `require_admin` and `can_access_student` in REST, `IsSelfOrAdmin` on the `Student.email` field (which may be null) | `try_access.py` (14 of 14), `try_graphql_access.py` (9 of 9), experiments 5 and 6 |
| Cookie and Next.js | a script on the page reading the token; a forged cookie passing the first check | the cookie is `HttpOnly`, `Secure`, `SameSite=Lax`, lives 15 minutes; `proxy.ts` only filters, and `verifySession()` asks the API next to the data | DevTools (flags, `document.cookie` is empty), experiment 7 |
| Logout and lifetime | a stolen token keeps working after "Log out" | only the 15-minute lifetime (`exp`) limits it; the token is not revoked | experiment 8 |

Deliberately not closed:

- Limiting login attempts. The counter has to live in a store that all server processes
  share (the database or Redis): a counter in the memory of one process is split between
  several processes, so the real limit is multiplied by their number. A limit on a single
  e-mail alone is bad twice: an attacker can lock a victim out by sending wrong passwords,
  and it does not stop trying one popular password against many e-mails. A reasonable rule
  combines the e-mail and the IP address and slows the answer down gradually.
- The token after "Log out". I would add a `token_version` number to `users`, put it into
  the token and compare it in `get_optional_user`; logout increases the number, and every
  older token stops working at once. It costs nothing extra because the user is already
  loaded from the database on every request. The alternative is a list of revoked `jti`
  values, but it needs a separate store that has to be cleaned up after the tokens expire.

## Experiment log

| No. | Experiment | What I saw | Cause | How I fixed it |
|-----|------------|------------|-------|----------------|
| 1 | no key, a short key; two hashes of one password | Without `SECRET_KEY` in `.env`, `python -c "import config"` failed with `ValidationError: 1 validation error for Settings`, `secret_key`, `Field required [type=missing ...]`. With a short value (`<short>`, 7 characters) the error changed to `String should have at least 32 characters [type=string_too_short, input_value='<short>']`. Hashing `"correct horse battery staple"` took 42 ms and gave a string that splits into `argon2id`, `v=19`, `m=65536,t=3,p=4`, a salt and the hash itself. A second hash of the same password was a different string (`h1 == h2` is `False`), but both passed `verify` (`True True`), and a wrong password gave `False`. | `secret_key` has no default value and a minimum length (`Field(min_length=32)`), so the application refuses to start without a strong key instead of silently using a weak one; with a key like `"secret"` written in the code, anyone who reads the repository could sign a token for any user. The salt is new for every hash, so the same password gives different strings, and `verify` reads the algorithm, the parameters and the salt from the string itself, which is why there is no separate salt column. The 42 ms are deliberate: for a login it is a trifle, but someone guessing passwords pays it on every attempt, while a fast hash such as SHA-256 would let an attacker try a huge number of passwords per second. | I put the real 64-character key back in `.env` (it is not in git, and `.env.example` has `SECRET_KEY=` without a value). Lesson: no default key means no start, and 32 characters is the minimum for an HS256 signature. |
| 2 | login time with and without `DUMMY_HASH` | `try_timing.py` sends a wrong password 40 times per case. With `DUMMY_HASH` the medians were <A> ms for an unknown e-mail and <B> ms for a known one: almost the same. After I rewrote `authenticate` so that it returns `None` at once when the user does not exist, the unknown e-mail dropped to <C> ms while the known one stayed at <D> ms, so the unknown e-mail answered about <E> times faster. Both cases still returned the same 401 and the same text. | With no user there is no hash to check, so the Argon2 work (the slow part) is skipped. The difference is visible from outside: a client that measures the time learns whether an e-mail is registered, although the message is identical (user enumeration by timing). | `git restore auth.py`: `authenticate` verifies the password against `DUMMY_HASH` when the user is missing, so both cases cost the same. After the restore `try_timing.py` showed two close numbers again. |
| 3 | nine forged tokens; signature check turned off | With the normal code `try_tokens.py` printed 9 of 9: the valid token got 200, and the other eight (expired, signed with another key, another issuer, no `exp`, `sub` not a number, `sub` of a missing user, an edited payload with the old signature, the `none` algorithm) got 401. After I replaced `jwt.decode(...)` with `verify_signature: False`, the script printed 3 of 9. The valid token and the two broken `sub` cases still behaved correctly, but six became FAIL: expired, another key, another issuer, no `exp`, the edited payload and the `none` algorithm. The last two logged in as `admin@example.com`, so an attacker who writes `sub = 1` by hand became the administrator. | The signature is the only proof that the server issued the token. Without it the payload is plain text that anyone can write, and the checks of `exp`, `iss` and the algorithm are switched off together with it. The most important protection is the signature check with a fixed algorithm list (`algorithms=["HS256"]`): everything else relies on it. | `git restore security.py`; `try_tokens.py` printed 9 of 9 again. |
| 4 | the role changes in the database, the token is the same | With one and the same administrator token, `GET /enrollments` gave 200. After `UPDATE users SET role = 'student'` the same token got 403, and after the role was set back to `admin` it got 200 again. The reverse for Aigerim: 403 as a student, 200 after `role = 'admin'`, 403 again after returning `student`. | The token carries only `sub`; the role is read from the `users` table on every request, so a change takes effect on the very next request. | Nothing to fix, this is the intended design; the roles were restored to `admin` and `student`. The price is one `SELECT` on every request. |
| 5 | the owner check in `POST /enrollments` removed | With the two lines commented out, `try_access.py` printed 13 of 14, and the last row (student, "for another") showed `201 (want 403)`. In `/docs`, logged in as Aigerim, `POST /enrollments` with `studentId: 2` returned 201, and `psql` showed an enrollment of Daniyar in `web-security` that Aigerim had made. | The login still worked, so the server knew who the caller was, but nothing checked what that person may do: authentication without authorization. This differs from experiment 3, where the identity itself was forged (the signature failed); here the identity is genuine and the permission is missing. The access matrix caught it as one wrong cell. | I deleted the test enrollment with `DELETE FROM enrollments WHERE course_id = 'web-security'` and ran `git restore main.py`; `try_access.py` printed 14 of 14 again. |
| 6 | the path closed, not the field; the closed field not nullable | (a) With the permission removed from `Student.email`, `try_graphql_access.py` printed 7 of 9: a student read Daniyar's e-mail through `student(id: "2")`, and the query `enrollments → student.email` returned `4 shown, 0 hidden`. (b) With the permission on the field but the type changed to a non-nullable `str`, it also printed 7 of 9, with `?` in two rows. In GraphiQL `{ student(id: "2") { name email } }` as Aigerim returned `"student": null`: the name was lost together with the denied e-mail. | (a) The `Student` type can be reached by several paths (`student`, `enrollments → student`), so a check on a root query closes only one of them; the protection belongs on the field of the type. (b) A denied field is replaced with null, and if the field cannot be null, the null rises to the nearest parent that may be null, here the whole student. | `git restore graphql_api.py` after each part; `try_graphql_access.py` printed 9 of 9. The rule for the README: the protection stands on the field of a type, not on the root query, and a closed field must allow null. |
| 7 | a forged cookie; protection only in `proxy.ts` | (a) `curl localhost:3000/account` without a cookie and with `session=forged.token.value` both returned 307 to `/login`, but after the second one the backend window showed `GET /me ... 401`: the forgery passed `proxy.ts` and was rejected by `verifySession()`. (b) After I replaced `app/account/page.tsx` with a page without `verifySession()`, the request without a cookie still got 307, while the forged cookie got 200 and the "Secret account data" text. | `proxy.ts` only checks that a cookie exists (an optimistic check, it cannot verify a signature without asking the API). The real check is `verifySession()`, which sends the token to `/me` next to the data. | `git restore app/account/page.tsx`; the forged cookie got 307 again. |
| 8 | the token after "Log out" | I logged in as Aigerim, copied the `session` cookie from DevTools and pressed "Log out" (the cookie disappeared and `/account` redirected to `/login`). The copied token sent straight to the API with `GET /me` still returned Aigerim's data. | "Log out" only deletes the cookie in the browser. The token itself is not revoked anywhere, so it stays valid until its `exp`, up to 15 minutes. | Not fixed, a deliberate choice for this lab. A stolen token can be limited by a short lifetime with a refresh token, by a `token_version` number in `users` that logout increases, or by a list of revoked `jti` values. |

## Decisions

- The user's role is read from the database on every request and does not sit in the
  token. I pay one extra `SELECT` per request, and I get a role change (a demotion, a
  blocked user) that works at once instead of after the token expires. The token stays
  small and carries only who the user is (`sub`), not what they may do; experiment 4
  showed the same token changing its answer from 200 to 403 and back.
- The closed GraphQL field allows null, and the permission hangs on the field of a type,
  not on the root query. A type can be reached through several paths (`student`,
  `enrollments → student`), so a check on one root query leaves the others open
  (experiment 6a). And a denied field is replaced with null: if it could not be null, the
  null would rise to the parent and the client would lose the whole student, not just the
  e-mail (experiment 6b).
- `proxy.ts` checks only that a cookie exists, while `verifySession()` stands next to the
  data. The first check is not enough because anyone can set a cookie with any value:
  `proxy.ts` cannot verify the signature without asking the API, and experiment 7b showed
  a forged cookie opening a page that had no real check. The proxy is a fast filter that
  saves a trip for visitors with no cookie, and the real decision is made where the data is.~~~~