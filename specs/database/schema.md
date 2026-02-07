# Database Schema

Table: users
- id (string)
- email (string)
- password (string)

Table: tasks
- id (integer)
- user_id (string)
- title (string)
- description (optional)
- completed (boolean)
