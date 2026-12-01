# CampusClaim

CampusClaim is a web-based campus lost-and-found claim system developed by Na’Shayla McIntosh for Winston-Salem State University. It helps users report lost or found items, submit ownership claims, coordinate private follow-up messages, review claims, and manage report status.

## 1. Project Overview

CampusClaim is built with Flask and uses server-rendered Jinja templates, SQLite for local development, and PostgreSQL for deployed environments. The application supports separate LOST and FOUND reports, ownership verification, claim decisions, private conversations between the finder and approved claimant, and automatic status changes when an item is returned or closed.

## 2. Project Purpose

The purpose of CampusClaim is to organize lost-and-found activity for a campus community while giving item owners and finders a structured way to verify ownership and arrange a safe return. The system is designed to:

- Give users a central place to browse and report lost or found items.
- Reduce incorrect claims through verification questions and answers.
- Separate reporting, claim review, and private return coordination.
- Keep claim decisions and communication linked to the relevant FOUND report.
- Retain the final return or closure status for reporting and audit visibility.

## 3. Live Application and GitHub Links

- **Live application:** [https://campusclaim-zwza.onrender.com/](https://campusclaim-zwza.onrender.com/)
- **GitHub repository:** [https://github.com/NaShaylaM4/CampusClaim](https://github.com/NaShaylaM4/CampusClaim)

## 4. Key Features

- User registration and login with password hashing.
- Personal dashboard with report and claim statistics.
- Create, browse, search, edit, and delete LOST or FOUND item reports.
- Category, report-type, status, and keyword filters.
- FOUND reports that require a verification question.
- Ownership claims containing a verification answer and optional additional message.
- Linking a claim to one of the claimant’s eligible open LOST reports.
- Finder approval or rejection of pending claims.
- Automatic rejection of other pending claims after one claim is approved.
- Private claim conversations available only to the finder and approved claimant.
- Private messages limited to 1,000 characters.
- Unread-message counts on My Claims and Claims Received.
- Automatic marking of received messages as read when a conversation is opened.
- Read-only archived conversations after a found item is returned or a report is closed.
- Found-item return workflow with automatic status updates.
- Automatic closure of the linked LOST report when a found item is marked returned.
- Manual closure of open LOST reports by their owners.
- Safe-return reminders and public-campus location guidance.
- Custom 404 and 500 error pages.

## 5. Technology Stack

| Area | Technology |
| --- | --- |
| Backend | Python, Flask |
| Templates | Jinja2 |
| Frontend | HTML, CSS, JavaScript |
| Local database | SQLite |
| Production database | PostgreSQL |
| PostgreSQL adapter | psycopg |
| Password security | Werkzeug password hashing |
| Automated testing | pytest |
| Local/production server | Flask development server / Gunicorn |
| Containerization | Docker |
| Cloud hosting | Render |

## 6. Software Architecture

CampusClaim follows a small monolithic Flask architecture:

- `app.py` contains application configuration, authentication, routes, validation, claim workflows, messaging, and status updates.
- Jinja templates in `templates/` render user-facing pages.
- Static CSS and JavaScript provide the interface and client-side behavior.
- `database/connection.py` provides a SQLite/PostgreSQL database adapter.
- Database initialization and additive migration scripts are located in `database/`.
- Flask sessions maintain login state.
- PostgreSQL uses `%s` placeholders after the database adapter translates SQLite-style `?` placeholders.
- Docker starts database initialization and then runs Gunicorn with `app:app`.

The main data model consists of users, item reports, ownership claims, and private messages.

## 7. Project Directory Structure

```text
CampusClaim/
├── app.py                  # Flask routes and application logic
├── requirements.txt        # Python dependencies
├── Dockerfile              # Python 3.12 container build
├── docker-entrypoint.sh    # Database initialization and Gunicorn startup
├── .env.example            # Example environment variable names
├── database/
│   ├── campusclaim.db      # Local SQLite database, when created
│   ├── connection.py       # SQLite/PostgreSQL connection adapter
│   ├── init_database.py    # Backend-aware database initialization
│   ├── init_db.py          # SQLite schema initialization
│   └── migrate_*.py        # Additive SQLite migrations
├── static/
│   ├── css/
│   └── js/
├── templates/              # Jinja HTML templates
└── tests/
    ├── conftest.py         # pytest fixtures
    ├── test_app.py         # Application workflow tests
    └── test_database.py    # Database adapter tests
```

## 8. Prerequisites

- Python 3.12 or a compatible Python 3 release
- `pip`
- Git
- Docker Desktop, if using container-based setup
- PostgreSQL only for PostgreSQL deployment or testing

## 9. Local Installation and Setup Instructions

### Windows (PowerShell)

```powershell
git clone https://github.com/NaShaylaM4/CampusClaim.git
cd CampusClaim

python -m venv venv
.\venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt

python -m database.init_database
```

If PowerShell blocks virtual-environment activation, you may use Command Prompt instead:

```bat
venv\Scripts\activate.bat
```

macOS or Linux setup:

```bash
git clone https://github.com/NaShaylaM4/CampusClaim.git
cd CampusClaim

python3 -m venv venv
source venv/bin/activate

python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt

python3 -m database.init_database
```

## 10. Environment Variable Configuration

The application supports the following environment variables:

| Variable | Required | Purpose |
| --- | --- | --- |
| `SECRET_KEY` | Required for container and deployment use; has a development fallback | Signs Flask session data |
| `DATABASE_PATH` | Optional | SQLite file path; defaults to `database/campusclaim.db` |
| `DATABASE_URL` | Optional | PostgreSQL connection URL; when set, PostgreSQL is selected |
| `PORT` | Optional | Port used by the Docker/Render Gunicorn process; defaults to `8000` |

Set a session secret locally in PowerShell:

```powershell
$env:SECRET_KEY="use-a-unique-local-development-secret"
```

Set it in macOS or Linux shells:

```bash
export SECRET_KEY="use-a-unique-local-development-secret"
```

The repository includes `.env.example` as a template, but this project does not include an automatic `.env` loader. Export the variables in the terminal or configure them in the hosting platform/IDE process environment. Do not commit real secrets or database credentials.

## 11. SQLite and PostgreSQL Database Configuration

### SQLite (local development)

No database URL is needed for SQLite. The default database path is `database/campusclaim.db`, and it can be changed with `DATABASE_PATH`:

```powershell
$env:DATABASE_PATH="database/campusclaim.db"
python -m database.init_database
```

The initialization script creates missing SQLite tables and runs the additive migrations for return instructions, LOST-report linking, and private messages.

For an existing SQLite database, initialization can be rerun safely:

```powershell
python -m database.init_database
```

The individual migration scripts are also available if needed:

```powershell
python database/migrate_add_return_instructions.py
python database/migrate_add_lost_item_id.py
python database/migrate_add_messages.py
```

### PostgreSQL

Set a PostgreSQL URL using the `postgres://` or `postgresql://` scheme:

```powershell
$env:DATABASE_URL="postgresql://<database-user>:<database-password>@<database-host>/<database-name>"
python -m database.init_database
```

PostgreSQL mode creates the users, items, claims, and messages tables. Keep the actual credentials in environment variables or the hosting provider’s secret settings rather than in source files.

## 12. Running the Application Locally

After database initialization, start the Flask development server:

```powershell
python app.py
```

Open `http://127.0.0.1:5000/`.

For a production-style local server:

```powershell
gunicorn --bind "127.0.0.1:8000" app:app
```

Then open `http://127.0.0.1:8000/`.

## 13. Docker Build and Run Instructions

Build the image:

```powershell
docker build -t campusclaim .
```

Run with SQLite and a named Docker volume:

```powershell
docker run --rm -p 8000:8000 `
  -e SECRET_KEY="use-a-unique-container-secret" `
  -v campusclaim-data:/app/database `
  campusclaim
```

Open `http://localhost:8000/`.

The container entrypoint initializes the database and requires `SECRET_KEY`. For PostgreSQL in Docker, provide `DATABASE_URL` instead of using only the SQLite volume:

```powershell
docker run --rm -p 8000:8000 `
  -e SECRET_KEY="use-a-unique-container-secret" `
  -e DATABASE_URL="postgresql://<database-user>:<database-password>@<database-host>/<database-name>" `
  campusclaim
```

Do not place real credentials directly in committed Docker commands or image files.

## 14. Running Automated Tests with pytest

Run the complete test suite from the project root:

```powershell
python -m pytest
```

Run a test file or individual test:

```powershell
python -m pytest tests/test_app.py
python -m pytest tests/test_database.py
python -m pytest tests/test_app.py::test_submit_claim
```

The pytest configuration creates isolated temporary SQLite databases for application tests and does not use the normal local database.

## 15. Application Usage Instructions

1. Register a new account and log in.
2. Use **Report Item** to create a LOST or FOUND report.
3. FOUND reports require a private verification question for potential claimants.
4. Browse reports, filter results, or open an item to view details.
5. A user may submit an ownership claim only against another user’s FOUND report.
6. Optionally link the claim to one of the claimant’s eligible open LOST reports.
7. The finder reviews answers and pending claims under **Claims Received**.
8. Approving one claim rejects the other pending claims for that found item.
9. After approval, the finder and claimant can use the private conversation.
10. When the handoff is complete, the finder uses **Mark Item Returned**.
11. The linked LOST report, if present, is automatically closed.
12. LOST-report owners may manually close an open report after recovering the item.

## 16. Lost and Found Ownership Claim Workflow

### LOST report

- A user creates an OPEN LOST report.
- The report may later be linked to a claim against a matching FOUND report.
- It remains OPEN when a claim is rejected or before the owner chooses to close it.
- It closes automatically when the linked found item is marked returned.
- Its owner may also close it manually after the item is recovered.

### FOUND report

- A user creates an OPEN FOUND report and supplies a verification question.
- The finder receives ownership claims and sees the claimant’s verification answer.
- Submitting the first claim changes the found-item status to CLAIM_PENDING.
- The finder may approve or reject pending claims.
- Approving a claim opens a private conversation for the finder and claimant.
- Marking the item returned changes the found report status to RETURNED.
- Other pending claims are rejected, and an eligible linked LOST report is closed.

### Private conversation lifecycle

- Messaging becomes available only after claim approval.
- Only the finder and approved claimant may access the conversation.
- Opening a conversation marks received messages as read.
- Unread counts are displayed separately for the claimant and finder.
- After the found item is marked RETURNED or CLOSED, the conversation remains viewable with its message history but becomes read-only and is presented as archived.

## 17. Security and Privacy Features

- Passwords are stored as Werkzeug password hashes, not plain text.
- Flask sessions are signed using `SECRET_KEY`; deployments must provide a dedicated secret.
- Registration and login routes validate submitted credentials.
- Authentication-protected routes require a logged-in session.
- Item editing, deletion, return actions, and LOST-report closure verify report ownership.
- Claim approval and rejection verify that the acting user owns the relevant FOUND report.
- Claimed LOST reports must belong to the claimant and remain open.
- Private conversation routes allow only the finder and approved claimant.
- Message sender identity comes from the logged-in session, not a user-controlled sender field.
- Pending and rejected claims cannot use the private conversation.
- Returned and closed conversations are read-only.
- Message content is HTML-escaped by Jinja rendering.
- Safe-return guidance recommends public campus locations and discourages sensitive personal information.
- Email addresses are not included in approved-claim conversation views.

## 18. Render Cloud Deployment

The deployed application is hosted as a Docker web service on Render:

1. Create a new Render Web Service.
2. Connect the GitHub repository.
3. Select Docker as the environment/runtime.
4. Set `SECRET_KEY` to a unique secret in Render Environment settings.
5. If using PostgreSQL, set `DATABASE_URL` to the Render PostgreSQL connection string.
6. If using SQLite, configure persistent storage appropriate to the deployment, noting that SQLite is not the preferred durable cloud database.
7. Deploy the repository; the Docker entrypoint initializes the database and starts Gunicorn.
8. Gunicorn binds to `0.0.0.0:$PORT`, with port `8000` as the local Docker default.

Use PostgreSQL and persistent database hosting for a durable deployment. Do not place the secret or database URL directly in `Dockerfile`, application source, or Git.

## 19. Known Limitations

- Render free-tier web services may spin down during inactivity and experience cold-start delays.
- Free-tier hosting and database services may be temporary or subject to expiration, suspension, or resource limits.
- Render-managed database services, if used under a temporary free tier, may expire on the provider’s applicable schedule. Export or back up important data before expiration.
- SQLite uses local/container filesystem storage and is not durable across every ephemeral hosting environment. Use PostgreSQL and persistent storage for production data.
- This project does not include file upload storage for item images.
- No email notification service or real-time WebSocket messaging service is implemented.
- Conversations use on-request polling/page refreshes rather than live push updates.
- Claims use a verification-answer workflow; the application does not provide automated identity verification.
- The Flask session configuration is suitable for the current project but does not replace a full production identity-management service.
- No test suite result is guaranteed beyond the tests committed in `tests/`.

## 20. Developer Information

- **Developer:** Na’Shayla McIntosh
- **University:** Winston-Salem State University
- **Course:** CSC 4350 — Software Engineering
- **Project:** CampusClaim: Campus Lost & Found Claim System
- **GitHub:** [NaShaylaM4/CampusClaim](https://github.com/NaShaylaM4/CampusClaim)
- **Deployed URL:** [https://campusclaim-zwza.onrender.com/](https://campusclaim-zwza.onrender.com/)
