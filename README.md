# course-catalog-api

Backend of the course catalog: FastAPI, SQLAlchemy 2.1, PostgreSQL, Alembic and
GraphQL on Strawberry as a second entrance (Labs 4–8, "Advanced Web Technologies").
REST and GraphQL work with one database and one services layer (`services.py`).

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

REST docs: http://localhost:8000/docs. GraphiQL: http://localhost:8000/graphql.

Check scripts (with the server running, in a second window):
`python try_errors.py` (5 of 5), `python try_graphql.py` (8 of 8),
`python try_n_plus_1.py` (3 and 3 SQL queries per GraphQL request),
`python try_protection.py` and `python measure.py` (the "My courses" screen
through REST and through GraphQL).

The password `change-me` is for training; real projects don't commit passwords.
`seed.sql` clears the tables first, so use it only on a training database.
`more_students.sql` adds 17 students for the N+1 experiment: run it once, and
restore the starting data with `seed.sql`.

## What changed in the API

- REST errors now use Problem Details (RFC 9457): content type
  `application/problem+json`, with `type`, `title`, `status`, `detail` and
  `instance`. The rules and their errors live in `services.py` (a `ServiceError`
  with a code such as `EMAIL_TAKEN`), and `problem.py` translates the code into a
  status and a `type` such as `.../already-enrolled`. Unknown addresses and wrong
  methods also answer in this format. A Pydantic validation error (a name that is
  too short) still comes in the old FastAPI format.
- A new `/graphql` address (Strawberry) works alongside REST. GraphiQL is the
  query editor that the server returns to a browser GET request; an ordinary
  client sends a POST with JSON. The database session is created per request
  through the context, as in the REST routes.
- The schema has the `Course`, `Student` and `Enrollment` types, linked to each
  other (a student has `enrollments`, an enrollment has a `course` and a
  `student`), and the queries `courses`, `course`, `students`, `student` and
  `enrollments`. The whole "My courses" screen is one query with three levels of
  nesting.
- Mutations `enroll` and `likeCourse` take one `input` (or an id) and return a
  payload with `userErrors`. An expected rule error (already enrolled, unknown
  course or student) arrives in `data`, in `userErrors`, with the same code that
  REST turns into 409 or 404: it is an ordinary answer, not a failed request.
  An unexpected error or an error in the query text arrives in `errors`. Both
  kinds come with HTTP status 200. Mutations are accepted only with POST: a
  mutation sent with GET gets a real 400.
- The `X-SQL-Queries` header (`counter.py`) holds the number of SQL queries the
  server ran for that HTTP request. A middleware puts a new counter into a
  `ContextVar` before the request, and a listener on the SQLAlchemy
  `before_cursor_execute` event adds one before every query. It is a measuring
  tool: neither the response status nor the size of the JSON shows N+1, only
  this number does.
- Protection of `/graphql` (extensions in `graphql_api.py`): the depth of a query
  is at most 5 (`QueryDepthLimiter`), a query may have at most 10 aliases
  (`MaxAliasesLimiter`), `limit` must be from 1 to 100 (`check_limit`), an `id`
  must be a number (`parse_id`), and the text of unexpected errors is replaced
  with `Unexpected error.` (`MaskErrors`). The `GRAPHQL_INTROSPECTION` variable
  in `.env` controls introspection: it is on by default, and with `false` the
  server adds `DisableIntrospection` and rejects `__schema` queries.
- Two new REST routes, needed for the REST version of the "My courses" screen:
  `GET /students/{id}` returns one student (404 `student-not-found` if there is
  none), and `GET /students/{id}/enrollments` returns the student's enrollments
  with the course titles. `measure.py` compares the REST and GraphQL versions of
  the screen.

## Example queries

The "My courses" query (in the GraphiQL Variables panel: `{"id": "2"}`):

```graphql
query MyCourses($id: ID!) {
  student(id: $id) {
    name
    enrollments {
      id
      course { title credits level }
    }
  }
}
```

It returns the student `Daniyar Bekov` and three enrollments, each with the title,
credits and level of its course.

The `enroll` mutation (Variables: `{"input": {"courseId": "ai-integration", "studentId": "3"}}`):

```graphql
mutation Enroll($input: EnrollInput!) {
  enroll(input: $input) {
    enrollment { id enrolledAt course { title } }
    userErrors { code message }
  }
}
```

The answer when student 3 is already enrolled (status 200, no `errors`):

```json
{
  "data": {
    "enroll": {
      "enrollment": null,
      "userErrors": [
        {
          "code": "ALREADY_ENROLLED",
          "message": "Student is already enrolled in this course"
        }
      ]
    }
  }
}
```

The same event in REST is `409` with `application/problem+json` and the type
`.../already-enrolled`; an unknown course gives `COURSE_NOT_FOUND` in GraphQL and
`404` `.../course-not-found` in REST.

## REST vs GraphQL comparison

The "My courses" screen of student 2; numbers from `measure.py`, starting data.

| Criterion | REST | GraphQL | Source |
|-----------|------|---------|--------|
| Requests and rounds per screen | 5 requests in 2 rounds (the course codes are known only after round 1) | 1 request in 1 round | `measure.py`, step 8 |
| Bytes in the responses | 1145 (whole student, enrollment and course objects, with fields the screen does not show) | 339 (only the fields in the query) | `measure.py`, step 8 |
| SQL queries per screen | 5 | 3 | `measure.py`, `X-SQL-Queries` |
| SQL growth with more students | grows with the number of courses of the student (one query per course) | before DataLoaders: 7 and 7 on 3 students, 27 and 24 on 20 students for one POST; after them: 3 and 3 on both | `try_n_plus_1.py`, experiments 4–5 |
| Error in the query text | HTTP status: 404 for an unknown address, 422 for invalid parameters | status 200, `data: null`, the `errors` key with a `Did you mean` hint | experiments 1 and 8 |
| Expected rule error (repeated enrollment) | 409, `application/problem+json`, `type` ending `already-enrolled` | status 200, `userErrors[0].code = ALREADY_ENROLLED` | steps 1 and 4 |
| HTTP cache | a GET has its own URL, so browsers, proxies and CDNs can cache it | everything goes to one URL by POST, so ordinary HTTP caching does not apply | lecture section 14 |
| Protection from "expensive" queries | each route has its own query and limit, so the cost is fixed in advance | the client writes the query, so depth, aliases, argument values and error text need their own limits | experiments 6 and 7 |

**Conclusion.** I would leave simple screens with a known shape on REST: a list of
courses or one course needs one query, caches well and is cheap to protect. I would
choose GraphQL for screens like "My courses", where the data comes from several
related objects and the client needs a few fields: it took 1 request instead of 5
and 339 bytes instead of 1145, and with DataLoaders it needs 3 SQL queries
regardless of how many students there are. The price is extra work on the server:
DataLoaders against N+1 (27 and 24 queries before them), protection against deep
and heavy queries, and a client that checks `errors` because the status is 200.

## Experiment log

| # | Experiment | What I saw | Cause | How I fixed it |
|---|------------|------------|-------|----------------|
| 1 | a typo in a field name, an argument name in `snake_case` | `{ course(id: "api-design") { titel } }` returned `data: null` and `errors`: `Cannot query field 'titel' on type 'Course'. Did you mean 'title', 'level', or 'likes'?` with `locations` (line 1, column 30). In the browser's Network tab the `graphql` request had status **200**. `courses(is_elective: true)` gave `Unknown argument 'is_elective' on field 'Query.courses'. Did you mean 'isElective'?`. REST for comparison: `/courses/no-such` gave 404 with Problem Details. | The engine checks the query against the schema before execution and refuses, but GraphQL reports query errors in the body, not in the HTTP status. Argument names in the schema are camelCase (Strawberry converts them from `snake_case`). | I fixed the names (`title`, `isElective`). Lesson: status 200 guarantees nothing, so a client must check for `errors`. |
| 2 | `\| None` removed from the `course` query, a nonexistent course | With `-> CourseType` (the schema became `course(id: ID!): Course!`), `{ course(id: "nope") { title } }` returned `Cannot return null for non-nullable field Query.course.` with `path: ["course"]` instead of `{"data": {"course": null}}`; the server window showed a `TypeError` with the same text. With two aliases, `{ a: course(id: "api-design") { title } b: course(id: "nope") { title } }`, the answer was `data: null` and one error with `path: ["b"]`: field `a` worked, but its result vanished together with everything else. | A `!` field is a promise to the client that the value is never null, so a missing course breaks the promise and is treated as a server error. By the null propagation rule, a value that cannot be null passes the null up to the nearest parent that may be null; here that parent is the whole `data`. | I put `\| None` back: `course` is `Course` without `!` again, and the same two-alias query returned `{"data": {"a": {"title": "API Design: REST vs GraphQL"}, "b": null}}`. Lesson: the `!` sign should be given only where the value is always there. |
| 3 | a mutation with the GET method | The address `/graphql?query={course(id:"api-design"){title likes}}` opened in the browser returned 200 and the data (12 likes after my earlier test mutation). The same address with `mutation{likeCourse(id:"api-design"){course{likes}}}` returned `400 Bad Request` with the plain text `mutations are not allowed when using GET` (not JSON with `errors`). I opened the first address again: the likes were still 12. | By HTTP conventions GET is safe: it can be repeated, prefetched and cached by browsers and proxies. A link with a mutation inside would change data merely because someone followed it, so the server refuses it. This is one of the few GraphQL cases with a real 400 status. | Nothing to fix: the refusal is correct and it really protected the data. Mutations are sent only with POST. I restored the starting data with `seed.sql` afterwards. |
| 4 | `more_students.sql`: 3 and 20 students, the SQL counter | On the starting data (3 students, 6 enrollments) `try_n_plus_1.py` printed `students → enrollments → course  rows: 3  SQL queries: 7` and `enrollments → course, student  rows: 6  SQL queries: 7`. After `more_students.sql` the same two POSTs printed `rows: 20  SQL queries: 27` and `rows: 20  SQL queries: 24`. The SQL log (`SQL_ECHO=true`) showed one query for the students, then the same query for enrollments three times with the parameters 1, 2, 3, then three queries for courses. | N+1 from lazy loading in resolvers: the resolver of `enrollments` is called for each student and each call goes to the database. The first query costs 1 + N + distinct courses (1+3+3 = 7 and 1+20+6 = 27); the second costs 1 + distinct courses + distinct students (1+3+3 = 7 and 1+6+17 = 24, with only 20 of 23 enrollments because of `limit: 20`). Repeated courses are taken from the session's identity map, and `cached since` in the log refers to the query text, not to the result. The growth is not visible in GraphiQL: the query text, the status and the size of the answer stay the same, and only the counter shows it. | I did not fix it in this step on purpose: the measurement is the "before" picture. The fix is in step 6 (DataLoaders). In REST the same problem is cured once in the route (a JOIN or `selectinload`), but GraphQL does not know in advance which nested fields the client will choose. |
| 5 | a DataLoader batch function that doesn't sort rows by key | The students query `{ students { name enrollments { course { title } } } }` failed with `Received wrong number of results in dataloader, expected: 3, received: 6` (`WrongNumberOfResultsReturned`). The enrollments query `{ enrollments { id course { title } } }` returned **no error**, but 4 of 6 enrollments (2, 4, 5, 6) showed someone else's course. | The loader hands out results by position: the i-th result goes to the i-th key. The naive function returned rows in the database order (`ORDER BY id DESC`), so rows did not match the order of keys. When the number of rows happened to equal the number of keys, nothing complained and the data was silently mixed up. | `git restore graphql_api.py` returned the original function, which groups rows by key into `groups` and returns them in the order of keys. The silent error is more dangerous than the loud one: an exception is noticed at once, wrong data goes to the user. |
| 6 | six dangerous queries without protection and with it | **Before and after, `try_protection.py`:**<br>1. depth 6 (cycle): `data, no errors` → `'Cycle' exceeds maximum operation depth of 5`<br>2. 12 aliases: `data, no errors` → `12 aliases found. Allowed: 10`<br>3. `limit: -1`: raw database error `psycopg.errors.InvalidRowCountInLimitClause` → `limit must be between 1 and 100`<br>4. `id: "abc"`: `invalid literal for int() with base 10: 'abc'` → `Invalid ID: 'abc'`<br>5. id of 20 digits: raw `psycopg.errors.NumericValueOutOfRange` (bigint out of range) → `Unexpected error.`<br>6. introspection: `data, no errors` → `data, no errors` (it is still on, `GRAPHQL_INTROSPECTION=true`)<br>**Flood, `flood_likes.py`:** before: twelve `likeCourse` mutations in one POST all ran, likes went from 11 to 23 (`[12, 13, ..., 23]`), `SQL queries: 24`; after: `error: 12 aliases found. Allowed: 10` and `SQL queries: 0`. | In GraphQL the client chooses the depth of the query, the number of operations and the values of arguments. A deep cycle or 12 aliases are valid queries, so the server executed them, and the whole flood was one HTTP request (a limiter on requests would count it as one). An unhandled exception goes to `errors` with its full text, so Python and database messages leaked internal details (library names, the column type, the failed SQL). The limiters work on the parsed query, before any resolver runs, which is why the flood made 0 SQL queries. | I added `QueryDepthLimiter(max_depth=5)`, `MaxAliasesLimiter(max_alias_count=10)`, `check_limit` and `parse_id` (they raise our own `GraphQLError` with a clear message), and `MaskErrors` with `should_mask`, which hides unexpected exceptions behind `Unexpected error.` (the real text stays in the server log). The 20-digit id is an unforeseen case, so it is handled by `MaskErrors`, not by our check. The "My courses" query has depth 3, so it still works. I restored the starting data with `seed.sql` afterwards (11 likes again). |
| 7 | introspection off, a typo in a field name | I set `GRAPHQL_INTROSPECTION=false` in `.env` and restarted the server. `{ __schema { queryType { name } } }` returned `data: null` and two errors: `GraphQL introspection has been disabled, but the requested query contained the field '__schema'.` (line 1, column 3) and the same for the field `queryType` (column 14). `{ cours { title } }` still returned `Cannot query field 'cours' on type 'Query'. Did you mean 'course' or 'courses'?` | Introspection is the way to ask the schema about itself (`__schema`, `__type`), and `DisableIntrospection` rejects such fields. The `Did you mean` hint comes from the query validator, which is separate and works as before, so a client can still guess the names of fields one typo at a time. Hiding the schema is not protection: it only makes it harder to read, and it does not decide who may read the data. | I deleted the line from `.env` and restarted the server, so introspection is on again (it is the default). Introspection is not authorization: access to data is restricted by permissions, not by the secrecy of the schema. |
| 8 | client failures: a typo, no `errors` check, the API stopped | (a) A typo `titel` in the query of `/my-courses`: the page crashed with `GraphQLRequestError: Cannot query field 'titel' on type 'Course'...`, the real cause was in the message. (b) With the `errors` check in `lib/graphql.ts` commented out and the same typo: `TypeError: Cannot destructure property 'student' ... null`, a different error that says nothing about the typo. (c) With the API stopped: `TypeError: fetch failed`. | In (a) `gql` sees the `errors` key and throws an error with the real text. In (b) the answer was status 200 with `data: null` and `errors`, so `res.ok` passed, nothing checked `errors`, and the page crashed on `null` while the cause stayed unread in the response body. In (c) there was no answer at all, so this is a network failure, not a GraphQL error. | I put the typo and the `errors` check back and ran `git restore .` in `course-catalog`. `gql` checks `errors` and throws `GraphQLRequestError`, because status 200 is not enough; a network failure is a separate case that `fetch` reports itself. |

## Decisions

- The rules and their errors live in `services.py`, and REST and GraphQL each
  translate the error code in their own way. If both layers checked the rules
  themselves, the dictionary of constraints and the `try/except` would be
  copied twice and the copies would drift apart. With one service, a rule is
  written once and each layer only changes the form of the answer: a status and
  Problem Details in REST, an entry in `userErrors` in GraphQL.
- Loaders are created in `Context`, once per request, not once per application:
  a loader caches results and holds the request's session, so a global one
  would show one user's data to another and would use a closed session. The
  batch function matches rows to keys by value (a `groups` dictionary), not by
  position, because the database returns rows in an order that does not have
  to match the keys (experiment 5): a position mistake is silent.
- For `limit` and `id` we wrote `check_limit` and `parse_id`, and `MaskErrors`
  handles everything else. The first layer gives the client a clear message
  (`Invalid ID: 'abc'`) for the cases we foresaw, so it can fix the query. The
  second layer guards against the cases we did not foresee (a database failure,
  a bug, a 20-digit id): the client only sees `Unexpected error.`, and the real
  text stays in the server log, so no table names or SQL leak out. Without the
  first layer every client mistake would look like a server failure; without the
  second, any bug we did not think of would leak internals.~~~~