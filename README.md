# FastAPI Authentication API

A secure REST API built with FastAPI and PostgreSQL featuring JWT authentication.

## Features

- User Registration and Login
- JWT Access and Refresh Tokens
- Password Hashing with Bcrypt
- Protected Routes
- Database Migrations with Alembic
- Auto-generated Swagger Documentation

## Tech Stack

- **FastAPI** - Web framework
- **PostgreSQL** - Database
- **SQLAlchemy** - ORM
- **Alembic** - Database migrations
- **JWT** - Authentication
- **Bcrypt** - Password hashing
- **Docker Compose** - Container support

## Installation

### 1. Clone the repository
git clone https://github.com/JasrajRBurange/fastapi-auth-project.git
cd fastapi-auth-project

### 2. Install dependencies
pip install -r requirements.txt

### 3. Setup environment variables
copy .env.example .env

Edit `.env` and add your PostgreSQL password and secret key.

### 4. Create database
psql -U postgres

CREATE DATABASE fastapi_db;

\q

### 5. Run migrations
python -m alembic upgrade head

### 6. Start the server
python -m uvicorn app.main:app --reload

## API Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /api/v1/auth/register | Register new user | No |
| POST | /api/v1/auth/login | Login and get token | No |
| POST | /api/v1/auth/refresh | Refresh access token | No |
| GET | /api/v1/auth/me | Get current user | Yes |
| PATCH | /api/v1/users/me | Update profile | Yes |
| PATCH | /api/v1/users/me/password | Change password | Yes |
| DELETE | /api/v1/users/me | Delete account | Yes |

## API Documentation

After starting the server open:http://localhost:8000/docs

## Author

Jasraj Burange - [GitHub](https://github.com/JasrajRBurange)