Todo App - FastAPI Backend
Project Structure
backend/
├── main.py              # Application entry point
├── database.py          # Database configuration
├── models.py            # SQLAlchemy models
├── schemas.py           # Pydantic schemas
├── auth.py              # Authentication utilities
├── routers/
│   ├── auth.py          # Authentication endpoints
│   └── tasks.py         # Task CRUD endpoints
├── requirements.txt     # Python dependencies
├── .env.example         # Environment variables example
└── README.md           # This file
Setup Instructions

Install Dependencies

bash   pip install -r requirements.txt

Configure Environment Variables

Copy .env.example to .env
Update DATABASE_URL with your Neon PostgreSQL connection string
Update SECRET_KEY with a secure random string


Run the Application

bash   uvicorn backend.main:app --reload

Access API Documentation

Swagger UI: http://localhost:8000/docs
ReDoc: http://localhost:8000/redoc



API Endpoints
Authentication

POST /auth/signup - Create new user account
POST /auth/login - Login and receive JWT token

Tasks

GET /tasks - Get all tasks for logged-in user
POST /tasks - Create a new task
PUT /tasks/{id} - Update a task
DELETE /tasks/{id} - Delete a task
PATCH /tasks/{id}/complete - Toggle task completion status

Authentication
All task endpoints require JWT authentication. Include the token in the Authorization header:
Authorization: Bearer <your_jwt_token>
Database Schema
users table

id (string) - Primary key
email (string) - Unique email address
password (string) - Hashed password

tasks table

id (integer) - Primary key
user_id (string) - Foreign key to users
title (string) - Task title
description (string, optional) - Task description
completed (boolean) - Completion status
