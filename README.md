# Task Manager REST API

A fully documented REST API built with **Flask** and **SQLite**, created for **Module 05 - Python Application Development** of the Codomax Digital Solutions internship.

Users register, log in to receive a token, and then manage their own tasks through structured JSON endpoints with validation, filtering, sorting and pagination.

## Features

- **Flask application factory** with blueprints (`auth`, `tasks`)
- **SQLite database** with raw SQL: tables, constraints, foreign keys and an index
- **Full CRUD** on tasks (`POST`, `GET`, `PUT`, `PATCH`, `DELETE`)
- **Authentication**: hashed passwords and signed, expiring bearer tokens
- **Schema validation** with clear per-field error messages
- **Filtering, search, sorting, pagination** and a statistics endpoint
- **Consistent JSON errors** for every failure, including 404 and 405
- **Self-documenting**: `GET /api/docs` lists every endpoint automatically
- **21 automated endpoint tests**

## Project Structure

```
flask-task-manager-api/
├── app/
│   ├── __init__.py      # app factory, error handlers, /api/docs
│   ├── auth.py          # register, login, token_required decorator
│   ├── tasks.py         # task CRUD, listing, stats
│   ├── db.py            # SQLite connection handling
│   ├── validation.py    # JSON schema validator
│   └── schema.sql       # table definitions
├── tests/test_api.py    # endpoint tests
├── run.py               # start the server
├── requirements.txt
└── README.md
```

## Setup and Run

```bash
git clone https://github.com/<your-username>/flask-task-manager-api.git
cd flask-task-manager-api

python -m venv venv
venv\Scripts\activate            # Windows  (Linux/Mac: source venv/bin/activate)
pip install -r requirements.txt

python run.py                    # http://127.0.0.1:5000
```

Set `SECRET_KEY` as an environment variable before using the API for anything real.

Run the tests:

```bash
python -m unittest -v
```

## Database Schema

| users | | tasks | |
|---|---|---|---|
| id (PK) | integer | id (PK) | integer |
| username | text, unique | user_id (FK -> users) | integer |
| password_hash | text | title | text |
| created_at | text | description | text |
| | | status | `todo` / `in_progress` / `done` |
| | | priority | `low` / `medium` / `high` |
| | | due_date | text (YYYY-MM-DD), optional |
| | | created_at, updated_at | text (UTC) |

## Authentication

1. `POST /api/auth/register` to create an account.
2. `POST /api/auth/login` to receive a token.
3. Send it on every protected request: `Authorization: Bearer <token>`.

Tokens expire after one hour. Passwords are stored only as salted hashes. Each user can only see and change their own tasks.

## Endpoints

| Method | Path | Auth | Description |
|--------|------|:----:|-------------|
| GET | `/` | no | Welcome message |
| GET | `/api/health` | no | Liveness check |
| GET | `/api/docs` | no | List of all endpoints |
| POST | `/api/auth/register` | no | Create an account |
| POST | `/api/auth/login` | no | Get a bearer token |
| GET | `/api/auth/me` | yes | Current user's profile |
| GET | `/api/tasks` | yes | List tasks (filter, search, sort, paginate) |
| POST | `/api/tasks` | yes | Create a task |
| GET | `/api/tasks/<id>` | yes | Get one task |
| PUT | `/api/tasks/<id>` | yes | Replace a task (title required, other fields reset to defaults) |
| PATCH | `/api/tasks/<id>` | yes | Update only the fields sent |
| DELETE | `/api/tasks/<id>` | yes | Delete a task |
| GET | `/api/tasks/stats` | yes | Counts by status and priority, plus overdue |

### Task fields

| Field | Type | Rules | Default |
|-------|------|-------|---------|
| title | string | required, 1-100 characters | - |
| description | string | up to 500 characters | `""` |
| status | string | `todo`, `in_progress`, `done` | `todo` |
| priority | string | `low`, `medium`, `high` | `medium` |
| due_date | string or null | `YYYY-MM-DD` | `null` |

### Query parameters for `GET /api/tasks`

| Parameter | Example | Meaning |
|-----------|---------|---------|
| status | `?status=done` | filter by status |
| priority | `?priority=high` | filter by priority |
| q | `?q=report` | search title and description |
| sort | `?sort=due_date` | `created_at`, `updated_at`, `due_date`, `priority`, `title`, `status` |
| order | `?order=asc` | `asc` or `desc` (default `desc`) |
| page, per_page | `?page=2&per_page=5` | pagination (per_page 1-100, default 10) |

## Examples

**Register**
```bash
curl -X POST http://127.0.0.1:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "asha", "password": "StrongPass1"}'
```
```json
{"message": "User registered", "user": {"id": 1, "username": "asha"}}
```

**Login**
```bash
curl -X POST http://127.0.0.1:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "asha", "password": "StrongPass1"}'
```
```json
{"token": "<your-token>", "token_type": "Bearer", "expires_in": 3600}
```

**Create a task** (`201 Created`, with a `Location` header)
```bash
curl -X POST http://127.0.0.1:5000/api/tasks \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d '{"title": "Finish Module 5", "priority": "high", "due_date": "2027-01-11"}'
```
```json
{
  "id": 1,
  "title": "Finish Module 5",
  "description": "",
  "status": "todo",
  "priority": "high",
  "due_date": "2027-01-11",
  "created_at": "2026-12-18T04:12:50+00:00",
  "updated_at": "2026-12-18T04:12:50+00:00"
}
```

**List with filters**
```bash
curl "http://127.0.0.1:5000/api/tasks?priority=high&sort=due_date&order=asc" \
  -H "Authorization: Bearer <your-token>"
```
```json
{
  "data": [ { "id": 1, "title": "Finish Module 5", "...": "..." } ],
  "meta": {"page": 1, "per_page": 10, "total": 1, "pages": 1}
}
```

**Update part of a task**
```bash
curl -X PATCH http://127.0.0.1:5000/api/tasks/1 \
  -H "Authorization: Bearer <your-token>" \
  -H "Content-Type: application/json" \
  -d '{"status": "done"}'
```

**Statistics**
```json
{"total": 2, "by_status": {"todo": 1, "in_progress": 0, "done": 1},
 "by_priority": {"low": 0, "medium": 1, "high": 1}, "overdue": 0}
```

## Errors

Every error uses the same shape:

```json
{"error": {"code": 422, "message": "Validation failed",
           "details": {"title": "Must be at least 1 character(s) long",
                       "status": "Must be one of: todo, in_progress, done"}}}
```

| Code | Meaning |
|------|---------|
| 200 / 201 / 204 | Success / created / deleted |
| 400 | Bad request: invalid JSON or bad query parameter |
| 401 | Missing, invalid or expired token, or wrong login |
| 404 | Task or route not found (also returned for other users' tasks) |
| 405 | Method not allowed |
| 409 | Username already taken |
| 422 | Validation failed (see `details`) |
| 500 | Unexpected server error |

## Security Notes

- **SQL injection**: every value goes through `?` placeholders. Column and sort names are checked against whitelists, and a test confirms `?q=' OR '1'='1` is harmless.
- **Passwords** are hashed with Werkzeug (salted) and never returned.
- **Tokens** are signed with `SECRET_KEY` and expire.
- **Ownership**: every query includes `user_id`, so tasks cannot leak between users. Another user's task returns 404, not 403, so its existence is not revealed.
- **Unknown JSON fields** are rejected instead of silently ignored.

## Author

Alukaraju Vasujith - B.Tech (Information Technology)
Codomax Digital Solutions Internship
