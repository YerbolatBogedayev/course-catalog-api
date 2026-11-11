# Course Catalog API

FastAPI backend for the course catalog (Labs 4 and 5 of Advanced Web
Technologies). Data lives in memory: likes and enrollments reset every time
the server restarts.

## How to run

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate

# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
fastapi dev main.py
```

Server: http://localhost:8000 · Docs: http://localhost:8000/docs

## Routes

| Method | Path | What it does |
| --- | --- | --- |
| GET | `/` | health check |
| GET | `/courses` | list; query: `is_elective`, `sort` (`popular` / `title`), `page`, `page_size` |
| GET | `/courses/{course_id}` | one course, or 404 `{"detail": "Course not found"}` |
| POST | `/courses/{course_id}/like` | +1 like, returns the updated course (404 if unknown) |
| POST | `/enrollments` | body `{"courseId", "studentName"}` -> 201 with an `id`; 422 if the name is shorter than 2 characters; 404 if the course is unknown |
| GET | `/enrollments` | all enrollments created since the last restart |

## What changed in Lab 5

- **CORS.** `CORSMiddleware` allows exactly one origin, `http://localhost:3000`
  (scheme + host + port, no trailing slash). Without it the browser hides the
  backend's responses from the Next.js pages that call it from the client side
  (the filter, the like button, the enrollment form). Requests made by the
  Next.js *server* are not affected by CORS.
- **camelCase in JSON.** `CamelModel` (`alias_generator=to_camel`,
  `validate_by_name=True`, `validate_by_alias=True`) makes Python keep
  `is_elective` while JSON uses `isElective`. Query parameters are not renamed
  (`?is_elective=true`).
- **Three new routes**, with example responses:

`POST /courses/web-security/like`
```json
{"id": "web-security", "title": "Web Security Essentials", "description": "JWT/OAuth2, XSS, CSRF, and SQL injection defense.", "credits": 4, "isElective": false, "likes": 22}
```

`POST /enrollments` with `{"courseId": "web-security", "studentName": "Aigerim"}`
```json
{"courseId": "web-security", "studentName": "Aigerim", "id": 1}
```

`GET /enrollments`
```json
[{"courseId": "web-security", "studentName": "Aigerim", "id": 1}]
```
| 1 | the `uq` template in `naming_convention` changed to `%(table_name)s_%(column_0_name)s_unique` | `check_models.py` printed `names only in models: ['enrollments_course_id_unique', 'students_email_unique']` and `names only in database: ['enrollments_course_id_student_id_key', 'students_email_key']`. | The models now generate different constraint names than the ones PostgreSQL chose in Lab 6, so the same two UNIQUE constraints appear on both sides under different names. Also, `%(column_0_name)s` takes only the first column, so the name of the pair constraint lost `student_id`. The data was not affected, but Alembic would offer to recreate the constraints, and the API (step 5) would not find `students_email_key` in the error. | I restored the template `%(table_name)s_%(column_0_N_name)s_key` and ran `check_models.py` again: `none` on both lines. |
