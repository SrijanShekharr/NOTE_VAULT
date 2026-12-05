# NoteVault – Soft Delete for Notes

## Project Overview

NoteVault is a RESTful Notes API built using FastAPI, SQLAlchemy and MySQL. It provides secure user authentication, note management and trash management functionality.

This project extends the original NoteVault application as part of Assignment 5: Soft Delete for Notes.

## Features

- User registration and JWT authentication
- Create, retrieve and update notes
- Pin and organize notes
- Soft deletion using UTC timestamps
- View deleted notes in trash
- Restore deleted notes
- Permanently delete trashed notes
- Empty trash
- User ownership validation
- Cross-user access restrictions
- Automated API testing

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| FastAPI | REST API framework |
| SQLAlchemy | ORM |
| MySQL | Database |
| Alembic | Database migrations |
| Pydantic | Data validation |
| JWT | Authentication |
| Pytest | Automated testing |
| uv | Dependency management |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| POST | `/notes` | Create a note |
| GET | `/notes` | List active notes |
| GET | `/notes/{id}` | Retrieve a note |
| PATCH | `/notes/{id}` | Update a note |
| DELETE | `/notes/{id}` | Soft-delete a note |
| GET | `/notes/trash` | View deleted notes |
| POST | `/notes/{id}/restore` | Restore a deleted note |
| DELETE | `/notes/{id}/permanent` | Permanently delete a note |
| DELETE | `/notes/trash` | Empty trash |

## Installation and Setup

1. Clone the repository.
2. Install dependencies using `uv sync`.
3. Create a MySQL database named `notevault`.
4. Copy `.env.example` to `.env` and configure the database URL and JWT secret.
5. Apply database migrations using `uv run alembic upgrade head`.
6. Start the application using `uv run uvicorn app.main:app --reload`.

## API Documentation

Swagger UI: http://127.0.0.1:8000/docs

ReDoc: http://127.0.0.1:8000/redoc

## Soft Delete Implementation

A nullable and indexed `deleted_at` column distinguishes active notes from deleted notes. Deleted notes remain in the database until permanently removed.

Normal note operations exclude deleted notes, while trash operations allow authenticated users to restore or permanently delete their own notes.

Detailed implementation and design decisions are available in [README_SOFTDELETE.md](README_SOFTDELETE.md).

## Automated Testing

The project includes 15 automated tests covering:

- Soft deletion
- Active-note filtering
- Trash listing and ordering
- Note restoration
- Permanent deletion
- Empty trash
- Cross-user ownership restrictions
- Active-note ordering

Create a separate MySQL database named `notevault_test` and grant the configured database user access before running tests.

Run the tests using:

`uv run pytest tests/ -v`

### Test Results

| Metric | Result |
|---|---|
| Total tests | 15 |
| Passed | 15 |
| Failed | 0 |
| Pass rate | 100% |
| Execution time | 3.03 seconds |

## Assignment Details

- Assignment: Assignment 5 – Soft Delete for Notes
- Feature branch: `feat/soft-delete-notes`
- Implementation: Soft delete, trash management, restoration and automated testing

## Credits

Original NoteVault application: [sumanshekhar698/note-vault](https://github.com/sumanshekhar698/note-vault).

Soft-delete implementation, database migration, automated tests and assignment documentation developed by SrijanShekharr.