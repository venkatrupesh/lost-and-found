# Lost & Found — item reporting and matching

A Flask-based web application for reporting lost and found items, reviewing submitted reports and exploring potential matches.

**Stack:** Python · Flask · HTML · CSS · JavaScript · SQL

## Application workflows

- User-facing lost and found report submission and status tracking.
- Administrative review of submitted reports.
- Matching and notification logic for potential item matches.
- Google authentication and email integration components.

## Repository layout

| Path | Purpose |
| --- | --- |
| `app.py`, `api/` | Application and API |
| `models.py`, `database.sql` | Data model and schema |
| `auth.py`, `google_auth.py` | Authentication |
| `gmail_checker.py`, `tasks.py` | Email and background tasks |
| `templates/`, `static/`, `public/` | Interface and assets |
| `requirements.txt`, `vercel.json` | Dependencies and deployment configuration |

## Local setup

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Open `http://localhost:5000`. Review [config.py](config.py), [Google setup](GOOGLE_SETUP.md) and the database configuration before running integrations. Use environment variables and test accounts; never commit credentials or real personal reports.

## Status

Development prototype. Review the authentication, notification, database and deployment settings before public use. Live integrations and matching accuracy are not independently verified.
