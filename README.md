# Beat Buddy Backend

A collaborative backend project for managing music playlists and songs. It provides a REST API for the Beat Buddy application and stores playlist metadata in PostgreSQL.

## Technology

Python 3.12, FastAPI, SQLAlchemy, Pydantic, PostgreSQL, Alembic, S3, Docker, Pytest and GitHub Actions.

## Features

- Create, list, update and delete playlists.
- Create, update and delete songs associated with playlists.
- Track song positions, playlist duration, song counts and favorite playlists.
- Apply database migrations and PostgreSQL triggers for playlist and song metadata.
- Upload playlist cover images to an S3 bucket.
- Run API and model tests against a dedicated PostgreSQL database.

## Project structure

```text
main.py              FastAPI entry point
src/playlists/       Playlist models, schemas, API and cover uploads
src/songs/           Song models, schemas and API
src/aws/             S3 client
src/tests/           API and model tests
alembic/             Database migrations
.github/workflows/   Formatting, tests and deployment
```

## Run locally

Requires Docker and Docker Compose. Create an untracked .env file using .env.example as a starting point. Configure the database user, password, database name and, if testing cover uploads, your own S3 settings.

The S3 client uses AWS_REGION; the cover URL uses AWS_REGION_NAME. Set both to the same region when configuring S3.

```bash
cp .env.example .env
# Edit .env before starting the services.
docker compose up --build
```

The container runs Alembic migrations before starting the API. Open http://localhost:8000/docs for interactive API documentation.

## API overview

All routes use the /api/v1 prefix.

| Method | Path |
| --- | --- |
| POST, GET | /playlists/ |
| GET, PATCH, DELETE | /playlists/{playlist_id}/ |
| POST | /songs/ |
| PATCH, DELETE | /songs/{song_id}/ |

## Tests

Configure a separate PostgreSQL test database via DB_USER, DB_PASSWORD, DB_HOST, DB_PORT and TEST_DB_NAME. Never point the tests at a database containing real data: fixtures apply and revert migrations.

With Python 3.12 and the database available:

```bash
pip install -r requirements.txt
python -m pytest src/tests
```

Tests cover playlist and song operations and database models. S3 uploads are mocked in tests. The repository also contains a GitHub Actions workflow for PostgreSQL-backed tests and coverage.

## Status and limitations

This is a personal collaborative project, not a hardened public service. The current API has no user authentication, uses permissive CORS settings, and the development Compose configuration enables PostgreSQL trust authentication. Restrict access to a local development environment. Authentication, stricter cover-image validation, safe database access and deployment hardening are needed before public use.

## Related projects

- [Discord bot](https://github.com/BeatBuddyBot/beat-buddy-bot)
- [Web frontend](https://github.com/BeatBuddyBot/beat-buddy-frontend)

## Contributions

This backend was developed collaboratively. Aliaksandr Harbuzau's contributions include the initial backend, playlist and song API changes, PostgreSQL migrations and triggers, S3 cover uploads, Docker configuration and deployment workflow changes.
