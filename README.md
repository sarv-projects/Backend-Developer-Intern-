# PrimeTrade Backend Intern Assessment

## Setup & Installation

1. Clone the repository.
2. Create a virtual environment: `python3 -m venv venv`
3. Activate: `source venv/bin/activate`
4. Install dependencies: `pip install fastapi uvicorn sqlalchemy pyjwt passlib[bcrypt] python-multipart`
5. Run server: `uvicorn main:app --reload`
6. Open `index.html` in a browser to test the UI.

## API Documentation
Access the Swagger UI at `http://localhost:8000/docs` after starting the server.

## Features
- **JWT Authentication**: Secure login/register flow.
- **RBAC**: Admin users can delete any task; regular users only manage their own.
- **Database**: SQLite (dev) / Pluggable for Postgres (prod).
