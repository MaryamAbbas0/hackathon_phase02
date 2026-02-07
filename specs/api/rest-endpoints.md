# REST API Endpoints

Authentication:
- POST /auth/signup
- POST /auth/login

Tasks:
- GET /tasks
- POST /tasks
- PUT /tasks/{id}
- DELETE /tasks/{id}
- PATCH /tasks/{id}/complete

Rules:
- JWT token is required in every request
- User can only access their own tasks
