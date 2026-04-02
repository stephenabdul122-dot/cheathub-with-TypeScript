# CheatHub

CheatHub is a full-stack code snippet manager built as a monorepo.
The project combines a Flask backend with MongoDB and a React + TypeScript frontend.

## Project Overview

- **Frontend:** React + TypeScript app for browsing, searching, and managing code snippets.
- **Backend:** Flask REST API with MongoEngine, JWT authentication, admin panel, email support, and snippet/collection/user resources.
- **Database:** MongoDB for persistence.
- **Monorepo:** `frontend` and `backend` are managed together with Yarn workspaces.

## Features

- User registration, login, and profile handling
- Code snippet CRUD operations
- Snippet collections and search functionality
- Admin panel with Basic Auth
- Email support for password reset workflows
- JWT-based authentication and CORS support

## Repository Layout

- `backend/` — Flask API server, database models, resources, admin, and authentication.
- `frontend/` — React + TypeScript client app built with Create React App.
- `package.json` — root workspace scripts for starting front-end and back-end services.

## Prerequisites

- Node.js + Yarn
- Python 3.8+ installed
- MongoDB Atlas or local MongoDB instance

## Backend Setup

1. Open a terminal and navigate into the backend folder:

   ```powershell
   cd backend
   ```

2. Create and activate a Python virtual environment:

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

   If you are using Git Bash / WSL:

   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

3. Install the Python dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

4. Provide required environment variables.
   The backend reads from `env.py` if it exists, otherwise it uses process environment variables.

5. Start the backend server:

   ```powershell
   python run.py
   ```

The backend listens on `http://localhost:5000` by default.

## Frontend Setup

1. From the project root, install workspace dependencies with Yarn:

   ```powershell
   yarn install
   ```

2. Start the React frontend:

   ```powershell
   yarn workspace @cheathub/frontend start
   ```

The frontend development server typically runs at `http://localhost:3000`.

## Run Both Services

If you have a shell environment that supports `source`, you can run both with:

```bash
cd d:\Repository\cheathub
yarn start
```

> Note: The backend `start` script in `backend/package.json` uses Unix-style activation commands, so on Windows you may want to run the backend manually.

## Environment Variables

The backend uses these variables in `backend/app.py`:

- `MONGODB_HOST`
- `MONGODB_PORT`
- `SECRET_KEY`
- `JWT_SECRET_KEY`
- `MAIL_SERVER`
- `MAIL_PORT`
- `MAIL_USERNAME`
- `MAIL_PASSWORD`
- `MAIL_DEFAULT_SENDER`
- `BASIC_AUTH_USERNAME`
- `BASIC_AUTH_PASSWORD`

A minimal `backend/env.py` example:

```python
import os

os.environ.setdefault("MONGODB_HOST", "mongodb+srv://<user>:<pass>@cluster.example.net/cheathubdb?retryWrites=true&w=majority")
os.environ.setdefault("MONGODB_PORT", "27017")
os.environ.setdefault("SECRET_KEY", "replace-with-secret")
os.environ.setdefault("JWT_SECRET_KEY", "replace-with-jwt-secret")
os.environ.setdefault("BASIC_AUTH_USERNAME", "admin")
os.environ.setdefault("BASIC_AUTH_PASSWORD", "password")
os.environ.setdefault("MAIL_SERVER", "smtp.example.com")
os.environ.setdefault("MAIL_PORT", "587")
os.environ.setdefault("MAIL_USERNAME", "noreply@example.com")
os.environ.setdefault("MAIL_PASSWORD", "email-password")
os.environ.setdefault("MAIL_DEFAULT_SENDER", "noreply@example.com")
```

## Useful Scripts

From the root repository:

- `yarn start` — starts frontend and backend together (on bash-compatible shells)
- `yarn start:frontend` — starts the React frontend
- `yarn start:backend` — starts the Flask backend (Unix-style activation)
- `yarn build:frontend` — builds the production frontend bundle
- `yarn test:frontend` — runs frontend tests

From `backend/`:

- `yarn backend install` — install Python dependencies
- `yarn backend start` — run Flask server (Unix-style activation)

## Notes

- The backend uses `Flask-RESTful`, `MongoEngine`, `Flask-JWT-Extended`, `Flask-Admin`, and `Flask-Mail`.
- The frontend uses Chakra UI, React Router, React Syntax Highlighter, and TypeScript.
- The admin panel is available at `/admin` when Basic Auth credentials are configured.
- API endpoints are defined under `/api` and include snippet, collection, user, auth, search, and reset password resources.

## License

This repository is licensed under the MIT License.
