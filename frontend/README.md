Todo App - Next.js Frontend
Project Structure
frontend/
├── app/
│   ├── page.tsx              # Home page (redirects)
│   ├── layout.tsx            # Root layout
│   ├── login/
│   │   └── page.tsx          # Login page
│   ├── signup/
│   │   └── page.tsx          # Signup page
│   └── dashboard/
│       └── page.tsx          # Todo dashboard
├── lib/
│   ├── api.ts                # API client functions
│   └── auth.ts               # Authentication utilities
├── package.json              # Dependencies
├── tsconfig.json             # TypeScript configuration
├── next.config.js            # Next.js configuration
├── .env.example              # Environment variables example
└── README.md                 # This file
Setup Instructions

Install Dependencies

bash   npm install

Configure Environment Variables

Copy .env.example to .env.local
Update NEXT_PUBLIC_API_URL with your backend URL


Run the Development Server

bash   npm run dev

Access the Application

Open http://localhost:3000 in your browser



Features
Authentication

Signup Page (/signup) - Create a new account
Login Page (/login) - Login with email and password
JWT tokens stored in localStorage
Automatic redirect to dashboard after login

Todo Dashboard (/dashboard)

View all tasks
Create new tasks
Update existing tasks
Delete tasks
Mark tasks as completed or pending
Logout functionality

API Integration
All API calls use JWT authentication. The token is:

Stored in localStorage after signup/login
Sent in Authorization header for all task endpoints
Removed on logout

Pages
Home (/)
Redirects to /dashboard if authenticated, otherwise to /login
Signup (/signup)

Email and password input
Creates account and receives JWT token
Redirects to dashboard on success
Link to login page

Login (/login)

Email and password input
Receives JWT token on successful login
Redirects to dashboard on success
Link to signup page

Dashboard (/dashboard)

Protected route (requires authentication)
Create task form (title required, description optional)
List of all user's tasks
Toggle completion status
Edit task inline
Delete task
Logout button
