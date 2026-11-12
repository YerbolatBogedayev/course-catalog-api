# Course Catalog API

FastAPI backend for the course catalog (Labs 4-7 of Advanced Web
Technologies). The data lives in PostgreSQL: SQLAlchemy 2.1 describes the
tables and runs the queries, and Alembic keeps the schema changes in
migrations. Likes and enrollments survive a server restart.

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

pip install -r requirements.txt
alembic upgrade head
psql -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
alembic check
fastapi dev main.py
```

Server: http://localhost:8000 · Docs: http://localhost:8000/docs

The password `change-me` is for teaching; in a real project, passwords are
never put into the repository. `.env` is not committed to git, `.env.example`
is. `seed.sql` clears the tables first, so use it only on a training database.

To check the error responses, start the server and run `python try_errors.py`
in a second window (it expects the data from `seed.sql`).

## Routes

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/` | health check |
| GET | `/courses` | list; query: `is_elective`, `level`, `sort` (`popular` / `title`), `page`, `page_size` |
| GET | `/courses/{course_id}` | one course, or 404 `{"detail": "Course not found"}` |
| POST | `/courses/{course_id}/like` | +1 like with one `UPDATE ... RETURNING`, returns the updated course (404 if unknown) |
| POST | `/students` | body `{"name", "email"}` -> 201 with an `id`; 409 if the email is taken; 422 if the name is shorter than 2 characters |
| POST | `/enrollments` | body `{"courseId", "studentId"}` -> 201; 404 if the course or the student is unknown; 409 if already enrolled |
| GET | `/enrollments` | all enrollments with the course title and the student's name (JOIN) |
| GET | `/stats/courses` | the number of enrollments per course, including zero (LEFT JOIN) |

## What changed in the API

- The data now lives in PostgreSQL instead of the `COURSES` list and the
  `ENROLLMENTS` list in memory. Restarting the server no longer resets
  anything: after a like (`api-design` went from 11 to 12) and a restart, the
  course still had 12 likes.
- `POST /enrollments` now takes `studentId` instead of `studentName`, because
  `enrollments.student_id` is a foreign key to `students`. A student has to be
  created first with `POST /students`, then enrolled. The enrollment form in
  the Lab 5 frontend still sends `studentName`, so it gets 422 until the
  frontend is updated.
- New routes: `POST /students` (201, the id is issued by the database) and
  `GET /stats/courses` (the number of enrollments per course, including
  zero). `GET /enrollments` now returns `courseTitle` and `studentName`
  next to the ids, taken with a JOIN.
- `level` is a new required field of a course (`beginner`, `intermediate` or
  `advanced`), returned in every course response. `GET /courses?level=beginner`
  filters by it; the filter combines with `is_elective`, sorting and pages.
- Database constraint violations are turned into API responses by the
  constraint name (`exc.orig.diag.constraint_name`): an existing email or a
  repeated enrollment gives 409, an unknown course or student gives 404, and a
  name that is too short gives 422 from Pydantic before the database. An
  unknown violation stays a 500, because it means a bug in the code.

Example responses:

`POST /students` with `{"name": "Nurlan Abenov", "email": "nurlan@example.com"}`
```json
{"name": "Nurlan Abenov", "email": "nurlan@example.com", "id": 4}
```

`POST /enrollments` with `{"courseId": "web-security", "studentId": 4}`
```json
{"id": 7, "courseId": "web-security", "studentId": 4, "enrolledAt": "..."}
```

`POST /students` with an email that already exists
```json
{"detail": "Student with this email already exists"}
```

## Earlier changes (Lab 5)

- **CORS.** `CORSMiddleware` allows exactly one origin, `http://localhost:3000`
  (scheme + host + port, no trailing slash). Without it the browser hides the
  backend's responses from the Next.js pages that call it from the client side
  (the filter, the like button, the enrollment form). Requests made by the
  Next.js *server* are not affected by CORS.
- **camelCase in JSON.** `CamelModel` (`alias_generator=to_camel`,
  `validate_by_name=True`, `validate_by_alias=True`, `from_attributes=True`)
  makes Python keep `is_elective` while JSON uses `isElective`. Query
  parameters are not renamed (`?is_elective=true`).

## Observations

**Course routes.** `GET /courses?is_elective=false&page_size=3` returned the
three non-elective courses with 24, 21 and 19 likes, and `page=2` returned the
fourth one, `databases-postgresql` (15 likes). The SQL in the server log showed
the filter as `WHERE courses.is_elective = false`, the sorting as
`ORDER BY courses.likes DESC, courses.id` and the page as `LIMIT ... OFFSET ...`,
with the values passed separately from the query text.
`GET /courses/no-such-course` returned 404 `Course not found`.

**Like.** `POST /courses/{id}/like` runs one `UPDATE courses SET likes =
likes + 1 ... RETURNING ...` followed by `COMMIT`. After the `COMMIT` the log
also shows a `SELECT`: SQLAlchemy treats the object as stale after a commit
and reloads the row to build the response. It is not an error.

**Transactions in the log.** Every read request shows `BEGIN (implicit)` at
the start and `ROLLBACK` at the end: the session opens a transaction by
itself and rolls it back when it is closed. For a read this costs nothing.
Without `db.commit()` a change would not be saved for the same reason.

**Students and enrollments.** `POST /students` returned 201 with an id issued
by the database. `POST /enrollments` with `web-security` and that student
returned 201, and `enrolled_at` was filled in by the database
(`DEFAULT now()`). `GET /enrollments` ran one query with two JOINs, the same
as in `queries.sql` of Lab 6.

**The `count(*)` trap.** In `/stats/courses` I replaced
`func.count(Enrollment.id)` with `func.count()`. The courses without
enrollments, which had 0, now showed 1. A `LEFT JOIN` produces one row with
empty values for a course with no enrollments, and `count(*)` counts rows,
while `count(Enrollment.id)` skips empty values. I restored
`count(Enrollment.id)` and the zeros came back.

**Error check.** `python try_errors.py` printed `5 of 5 as expected`: 409 for
a taken email and for a repeated enrollment, 404 for an unknown course and for
an unknown student, and 422 for a name that is too short. For the rejected
inserts the log shows `INSERT` followed by `ROLLBACK`: the database refused
the row and nothing was saved.

**Existing database and `alembic stamp`.** The tables already existed from
Lab 6, so `alembic upgrade head` failed with `DuplicateTable` (the transaction
rolled back, the data was safe). `alembic stamp head` only wrote `0001` into
`alembic_version`, and the following `alembic check` printed `No new upgrade
operations detected.`, which means the Lab 6 schema and the models match.

**Migration cycle.** `alembic downgrade -1` dropped the `level` column, and
`alembic upgrade head` created it again and filled it by the rule from the
migration. The values came back only because a rule determines them: if users
had chosen levels by hand, the rollback would have destroyed their choice.

**Starting from scratch.** I dropped the database, created it again, and ran
`alembic upgrade head` (both migrations in a row), `seed.sql` and
`alembic check`. `try_errors.py` printed `5 of 5 as expected`, and
`/stats/courses` showed the same numbers as before.

## Migrations

| Command | What it does |
|---------|--------------|
| `alembic upgrade head` | applies all the missing migrations |
| `alembic downgrade -1` | rolls back the last migration |
| `alembic current` | shows the version of the database |
| `alembic history` | shows the chain of migrations |
| `alembic revision --autogenerate -m "text"` | writes a draft from models vs. database |
| `alembic check` | reports whether the models and the database have diverged |
| `alembic upgrade 0001:0002 --sql` | prints the SQL of a migration without running it |
| `alembic stamp head` | marks the database as up to date without running migrations |

## Experiment log

| # | Experiment | What I saw | Cause | How I fixed it |
|---|------------|------------|-------|----------------|
| 1 | the `uq` template in `naming_convention` changed to `%(table_name)s_%(column_0_name)s_unique` | `check_models.py` printed `names only in models: ['enrollments_course_id_unique', 'students_email_unique']` and `names only in database: ['enrollments_course_id_student_id_key', 'students_email_key']`. | The models now generate different constraint names than the ones PostgreSQL chose in Lab 6, so the same two UNIQUE constraints appear on both sides under different names. Also, `%(column_0_name)s` takes only the first column, so the name of the pair constraint lost `student_id`. The data was not affected, but Alembic would offer to recreate the constraints, and the API would not find `students_email_key` in the error. | I restored the template `%(table_name)s_%(column_0_N_name)s_key` and ran `check_models.py` again: `none` on both lines. |
| 2 | `min_length` removed from `StudentIn`, name `N` | `POST /students` with `{"name": "N", "email": "n@example.com"}` returned `500 Internal Server Error`. The server log ended with `psycopg.errors.CheckViolation` and `violates check constraint "students_name_check"`. The row was not saved. | Without the Pydantic check the request reached the database, and the `CHECK` stopped the row, so the data stayed intact. But `students_name_check` is not in `CONSTRAINT_ERRORS`, so `raise_http_error` took it for a bug in the code and answered 500. The right answer for the client is 422 from Pydantic, before the database; the `CHECK` is only the second line of defense. | I restored `name: str = Field(min_length=2)`; `try_errors.py` printed `5 of 5 as expected` again, and the "name too short" case returned 422. |
| 3 | a typo in a constraint name in the dictionary | `POST /students` with the existing email `aigerim@example.com` returned `500 Internal Server Error`. The server log named the real constraint: `duplicate key value violates unique constraint "students_email_key"`. | The response is chosen by an exact match of the constraint name. The key in `CONSTRAINT_ERRORS` was changed to `students_email_uniq`, so there was no match and the violation was treated as unknown. The database did its job and refused the duplicate; only our dictionary was wrong. | I restored the key `students_email_key`; the "email already taken" case returned 409 again. |
| 4 | `title` without `NOT NULL` in the database, `alembic check` | After `ALTER TABLE courses ALTER COLUMN title DROP NOT NULL`, `alembic check` printed `Detected NOT NULL on column 'courses.title'` and ended with `FAILED: New upgrade operations detected: [[('modify_nullable', None, 'courses', 'title', ...)]]`. | `alembic check` compares the models with the real database. The model says `title` is required text, so a manual change in the database is a difference. The command exits with an error, which is how it is used in CI: a mismatch between the models and the database stops the build. | I restored `SET NOT NULL` (and the `text` type); `alembic check` printed `No new upgrade operations detected.` again. |
| 5 | automatic migration `0002` on existing data | `alembic upgrade head` failed with `psycopg.errors.NotNullViolation` (the message said that column "level" of relation "courses" contains NULL values); the SQL was `ALTER TABLE courses ADD COLUMN level TEXT NOT NULL`. `alembic current` still showed `0001`. | Autogenerate compares schemas, not data. It wrote `add_column` with `nullable=False`, but the table already had six rows and there was no value for them. | The migration rolled back entirely, so nothing was changed. I rewrote `upgrade()` in three steps: add the column with NULL allowed, fill the rows with `UPDATE ... CASE`, then `alter_column(nullable=False)`. |
| 6 | `import models` commented out in `env.py` | With the import active, my first attempt produced an empty migration (`pass`). With the import commented out, `alembic revision --autogenerate -m "oops"` printed `Detected removed index 'enrollments_student_id_idx' on 'enrollments'` and `Detected removed table` for `enrollments`, `courses` and `students`. The generated `upgrade()` contained `drop_index` and three `drop_table` calls. | Without `import models` the model classes are never imported, so they do not register in `Base.metadata`. Alembic compared an empty schema with the database and decided that all three tables are superfluous. Applying such a migration would delete all the data. | I did not run `upgrade`. I deleted `0003_oops.py` and restored the `import models` line; `alembic check` is clean again. Lesson: read the autogenerated file before applying it; a `drop_table` in an ordinary migration is a reason to stop. |
| 7 | a `phone` field in the model without a migration | `alembic check` printed `Detected added column 'students.phone'` and ended with `FAILED: New upgrade operations detected: [('add_column', None, 'students', Column('phone', ...`. | The model has a column that the database does not have: the model was changed and the migration was forgotten. A colleague's or a server's database would still be the old one. | I deleted the added line from `Student`, and `alembic check` printed `No new upgrade operations detected.` again. In real work I would run `alembic revision --autogenerate` and commit the migration together with the model change. |
| 8 | two migrations from one revision | After creating `0003` and `0004` from `0002`, `alembic heads` printed two heads, and `alembic upgrade head` failed with `Multiple head revisions are present for given argument 'head'`. | Two developers in different branches each created a correct migration from the same `0002`. After merging the branches, the history has two heads and Alembic does not know which one to apply. | `alembic merge heads -m "merge phone and language" --rev-id 0005` created a merge migration with two parents; after it `alembic heads` showed one head. The branches touched different tables, so the merge was empty. I deleted the three experimental files afterwards, and `alembic heads` printed `0002 (head)` again. |

## Decisions

- The API response is chosen by the constraint name, not by the message text
  or by SQLSTATE: the text depends on the version and the language, and
  SQLSTATE `23505` means "uniqueness violated" for any `UNIQUE`, while we have
  two of them (the email and the pair course + student). The name tells them
  apart exactly, which is why the names in the models must match the names in
  the database (experiments 1 and 3). The error is caught after `commit()` and
  not checked in advance with a `SELECT`, because between the check and the
  insert another request can take the email, so the check goes stale. It is
  safer to try the insert and handle the refusal: the database is the only
  reliable judge.
- A like is incremented with `UPDATE courses SET likes = likes + 1` and not by
  reading the number into the program, because two simultaneous requests
  would read the same value, both would write the same new value, and one
  like would be lost. With `likes = likes + 1` the database does the adding
  itself, and it locks the row while it does, so the second request adds to
  the result of the first.
- Migration `0002` is split into three steps because a required column cannot
  be added to a table that already holds rows: there is no value for them, and
  the database refuses (`NotNullViolation`). So I add the column with NULL
  allowed, fill the existing rows with a rule I chose (elective courses get
  `beginner`, the rest `intermediate`), and only then forbid NULL. The whole
  migration runs in one transaction, so a failure at any step leaves the
  database at version `0001`.

## Migration 0002 self-check

| What to check | Result |
|---------------|--------|
| Goal and steps | Yes. The goal is a required `level` field for courses; three steps: add the column with NULL, fill existing rows, forbid NULL. |
| Data | Yes. Existing rows are filled by a rule (elective courses `beginner`, the rest `intermediate`) before NOT NULL is set. |
| Renames and drops | Yes. Nothing is renamed or dropped; the only drop is in `downgrade()` (the `level` column). |
| Rollback | Yes. `downgrade()` drops the column, and its values disappear. This is fine here because the values come back from the rule on the next upgrade; with hand-set levels, a rollback would destroy them. |
| Verification | Yes. I read the SQL from `--sql`, ran upgrade -> downgrade -> upgrade, and `alembic check` is clean. |
| History | Yes. One head (`alembic heads` prints `0002 (head)`); the migration is in the same commit as the model, schema and route changes. |
| Application | Yes. `CourseOut` has a new required `level` field, `GET /courses` has a `level` filter, and `seed.sql` is updated. |