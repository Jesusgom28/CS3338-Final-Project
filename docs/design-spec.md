# Design specification — Group 9
## Pages and components
- Dashboard: list tasks, due dates and completion status; filter pending/completed.
- Add/edit form: required title, optional description and ISO due date; show validation errors.
- Task actions: toggle completion and confirm deletion.
- Flask routes: GET /, GET /tasks/new, POST /tasks, GET /tasks/<id>/edit, POST /tasks/<id>/edit, POST /tasks/<id>/status, POST /tasks/<id>/delete.
## Data
SQLite tasks table: id INTEGER primary key, title TEXT nonblank, description TEXT optional, due_date TEXT optional, completed INTEGER default 0 (0 or 1), created_at TEXT timestamp. Parameterized SQL; browser cannot access database directly.
## Dependencies
Python 3.12, Flask (including Jinja and Werkzeug), built-in sqlite3, HTML/CSS and optional JavaScript. Docker Compose maps localhost port 5000 and persists /data in a named volume. No external APIs. Local-only scope; public deployment requires authentication, HTTPS and production server.
## Planned implementation
`backend/app.py` will contain Flask routes and validation; templates and static assets will be placed under backend. The application is not implemented yet.
