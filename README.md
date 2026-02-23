# Social Connection

Social Connection is a Django-based full-stack social network application extended with Django Channels for real-time features (notifications and chat). This repository contains the application code, templates, static assets, and documentation required for development and college submission.

Key features:

- User registration/login, password reset with OTP/email
- Profile pages, privacy settings and avatar uploads
- Posts with media upload, comments, likes, and saved posts
- Real-time notifications and optional chat using Django Channels and Redis
- Admin/moderation interfaces split across focused admin apps

## Quick links

- ASGI entrypoint: `ConnectionHub/asgi.py`
- Channels routing: `Communications/routing.py`
- Consumers: `Communications/consumer.py`
- Docs and submission-ready files: `docs/`

## Screenshots

Place screenshots inside the `screenshot/` folder. Suggested filenames used in the docs:

- `screenshot/home.png` — Home / Feed
- `screenshot/profile.png` — Profile page
- `screenshot/new_post.png` — New post / upload UI
- `screenshot/post_detail.png` — Post detail with comments
- `screenshot/chat.png` — Chat / communications
- `screenshot/notifications.png` — Notifications / admin dashboard

Use this markdown to embed a screenshot:

```markdown
![Home feed](screenshot/home.png)
```

## Requirements

This project uses Python and Django. See `requirements.txt` for exact pinned dependencies. Suggested runtime:

- Python 3.10+ (3.11 recommended)
- Redis for channel layer (production / real-time features)

Install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # Windows PowerShell
pip install -r requirements.txt
```

## Environment variables

Create a `.env` file at the project root (the project uses `django-environ`). Minimal variables:

```
SECRET_KEY=your-secret-key
DEBUG=1
DATABASE_URL=sqlite:///db.sqlite3
REDIS_URL=redis://127.0.0.1:6379/0
OTP_SECRET_KEY=your-otp-secret
```

## Database setup & run (development)

```powershell
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

For Channels/ASGI in production, run Daphne or Uvicorn and configure `CHANNEL_LAYERS` to use Redis.

## Redis (local testing)

Run Redis locally (or via Docker) for channel layer support:

```bash
docker run -p 6379:6379 -d redis:7
```

## Static & media files

Collect static files for production:

```bash
python manage.py collectstatic
```

User uploads are stored in `media/` in development. Ensure `MEDIA_ROOT` and `MEDIA_URL` are set in `ConnectionHub/settings.py`.

## Tests

Run Django tests with:

```bash
python manage.py test
```

## Documentation

Project documentation and college-report material are in the `docs/` folder:

- `docs/college_format_documentation.html` — printable submission template
- `docs/deep-research-report.html` — research-style report with diagrams
- `docs/project_workflow.html` — interactive workflow flowchart

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Commit, push, and open a pull request

Follow PEP8 and include tests for new behavior.

## Optional: Docker Compose (suggested)

I can add a sample `docker-compose.yml` to run Postgres + Redis + the app for local development — tell me if you want that.

## License & attribution

Add a `LICENSE` file if you plan to open-source this project. Check commit history for the repository owner / author details.

## Next steps I can help with

- Embed the screenshots into `README.md` and `docs/` (place images into `screenshot/`),
- Add a `docker-compose.yml` and sample `.env.example`, or
- Add an automated PDF generator (WeasyPrint) for the docs.

Tell me which you prefer and I'll add it.
