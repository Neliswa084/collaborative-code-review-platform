# Collaborative Code Review Platform

## 1. Project Overview

The Collaborative Code Review Platform is a REST API developed using Node.js, TypeScript, Express.js, and PostgreSQL. The platform allows developers to collaborate by creating projects, submitting code for review, providing feedback, and tracking the review process.

The system provides user authentication, project management, code submissions, comments, and a review workflow. It is designed to make code reviews easier and more organized by allowing reviewers and submitters to work together.

This project was developed as part of the Code Collaborative Review Project.

## 2. Project Objectives

The main objectives of the project are:

- To provide a platform for collaborative code reviews.
- To allow users to register and log in securely.
- To allow developers to create and manage projects.
- To allow users to submit code for review.
- To allow reviewers to provide general and inline comments.
- To manage submission statuses.
- To allow reviewers to approve submissions or request changes.
- To maintain a history of reviews.

## 3. Technologies Used

| Technology | Description |
|---|---|
| Node.js | JavaScript runtime environment |
| TypeScript | Used for type-safe application development |
| Express.js | Used to develop the REST API |
| PostgreSQL | Relational database management system |
| JWT | Used for user authentication |
| bcryptjs | Used to hash and compare passwords |
| dotenv | Used to manage environment variables |
| Postman | Used for API testing |
| Visual Studio Code | Development environment |

## 4. Core Features

### 4.1 Authentication and User Management

The platform provides authentication and user management functionality.

Features include:

- User registration.
- User login.
- JWT token generation.
- Reviewer and Submitter roles.
- Retrieve all users.
- Retrieve a user by ID.
- Delete a user by ID.

Passwords are hashed using bcryptjs before being stored in the database.

### 4.2 Project Management

Users can create and manage projects.

Features include:

- Create a project.
- Retrieve all projects.
- Add members to a project.
- Remove members from a project.
- Allow project owners to manage project members.

### 4.3 Code Submissions

The platform allows users to submit code for review.

Features include:

- Create code submissions.
- Retrieve submissions by project.
- Retrieve a submission by ID.
- Update submission status.
- Delete submissions.
- Associate submissions with projects.

The supported submission statuses are:

| Status | Description |
|---|---|
| `pending` | Submission is waiting for review |
| `in_review` | Submission is currently being reviewed |
| `approved` | Submission has been approved |
| `changes_requested` | Changes are required before approval |

### 4.4 Comments and Feedback

Reviewers can provide feedback on submitted code.

Features include:

- Add general comments.
- Add inline comments.
- Retrieve comments for a submission.
- Update comments.
- Delete comments.
- Associate inline comments with specific line numbers.

Only reviewers can add comments. Users can edit or delete their own comments.

### 4.5 Review Workflow

The platform provides a review process for code submissions.

Features include:

- Approve submissions.
- Request changes.
- Provide feedback.
- Retrieve review history.
- Prevent reviewers from reviewing their own submissions.

## 5. Project Structure

The project follows a layered structure to separate the application logic into different folders.

```text
collaborative-code-review-platform/
│
├── node_modules/
│
├── src/
│   │
│   ├── config/
│   │   ├── database.ts
│   │   └── initDb.ts
│   │
│   ├── controllers/
│   │   ├── authController.ts
│   │   ├── commentController.ts
│   │   ├── projectController.ts
│   │   ├── reviewController.ts
│   │   └── submissionController.ts
│   │
│   ├── db/
│   │
│   ├── middleware/
│   │   └── authMiddleware.ts
│   │
│   ├── models/
│   │   ├── comment.types.ts
│   │   ├── express.d.ts
│   │   ├── project.types.ts
│   │   ├── reviews.types.ts
│   │   ├── submission.types.ts
│   │   └── user.types.ts
│   │
│   ├── routes/
│   │   ├── authRoutes.ts
│   │   ├── commentRoutes.ts
│   │   ├── projectRoutes.ts
│   │   ├── reviewRoute.ts
│   │   └── submissionRoutes.ts
│   │
│   ├── services/
│   │   ├── userService.ts
│   │   ├── projectService.ts
│   │   ├── submissionService.ts
│   │   ├── commentService.ts
│   │   └── reviewService.ts
│   │
│   └── server.ts
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

### Folder Responsibilities

| Folder | Responsibility |
|---|---|
| `config` | Database connection and database initialization |
| `controllers` | Handles HTTP requests and responses |
| `middleware` | Handles authentication and access control |
| `models` | Contains TypeScript types and interfaces |
| `routes` | Defines API endpoints |
| `services` | Contains business logic and database operations |
| `db` | Contains database-related resources |

## 6. Requirements

Before running the project, ensure the following software is installed:

- Node.js
- npm
- PostgreSQL
- Visual Studio Code
- Postman

## 7. Installation and Setup

### Step 1: Clone the Repository

Clone the project from GitHub:

```bash
git clone https://github.com/Neliswa084/collaborative-code-review-platform.git
```

Navigate to the project directory:

```bash
cd collaborative-code-review-platform
```

### Step 2: Install Dependencies

Install all the required Node.js packages:

```bash
npm install
```

### Step 3: Setup the PostgreSQL Database

Make sure PostgreSQL is installed and running.

Create a PostgreSQL database named:

```text
Code_Collaborative_Review_DB
```

You can create the database using pgAdmin or by executing the following SQL command:

```sql
CREATE DATABASE "Code_Collaborative_Review_DB";
```

**Note:** The database tables do not need to be created manually. The application automatically creates and initializes the required tables when the server starts, using the SQL schema located in `src/db/schema.sql`.

### Step 4: Configure Environment Variables

Create a `.env` file in the root directory of the project.

Add the following configuration:

```env
DB_USER=postgres
DB_HOST=localhost
DB_DATABASE=Code_Collaborative_Review_DB
DB_PASSWORD=your_postgresql_password
DB_PORT=5432

PORT=3001

JWT_SECRET=your_jwt_secret
```

Replace `your_postgresql_password` with your PostgreSQL password and `your_jwt_secret` with a secret key for JWT authentication.

### Step 5: Run the Application

Install the dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

When the application starts, it automatically:

1. Loads the environment variables.
2. Tests the PostgreSQL database connection.
3. Reads the database schema from `src/db/schema.sql`.
4. Creates and initializes the database tables.
5. Starts the Express server.

Once the initialization is complete, the terminal should display:

```text
Database connection successful
Database tables ready
Server is running on http://localhost:3001
```

The API will be available at:

```text
http://localhost:3001
```

API base URL:

```text
http://localhost:3001/api
```


## 8. API Endpoints

The following endpoints are available in the application.

### 8.1 Authentication and User Management

Base route: `/api/auth`

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login a user |
| GET | `/api/auth/users` | Retrieve all users |
| GET | `/api/auth/users/:id` | Retrieve a user by ID |
| DELETE | `/api/auth/users/:id` | Delete a user by ID |

### 8.2 Projects

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/projects` | Create a project |
| GET | `/api/projects` | Retrieve all projects |
| POST | `/api/projects/:id/members` | Add a project member |
| DELETE | `/api/projects/:id/members/:userId` | Remove a project member |

### 8.3 Code Submissions

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/submissions` | Create a code submission |
| GET | `/api/projects/:id/submissions` | Retrieve submissions by project |
| GET | `/api/submissions/:id` | Retrieve a submission by ID |
| PATCH | `/api/submissions/:id/status` | Update submission status |
| DELETE | `/api/submissions/:id` | Delete a submission |

### 8.4 Comments

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/submissions/:id/comments` | Add a comment |
| GET | `/api/submissions/:id/comments` | Retrieve comments |
| PUT | `/api/comments/:id` | Update a comment |
| DELETE | `/api/comments/:id` | Delete a comment |

### 8.5 Review Workflow

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/api/submissions/:id/approve` | Approve a submission |
| POST | `/api/submissions/:id/request-changes` | Request changes to a submission |
| GET | `/api/submissions/:id/reviews` | Retrieve review history |

## 9. Authentication

The platform uses JSON Web Tokens (JWT) to authenticate users.

### User Registration

Users can register using:

```http
POST /api/auth/register
```

Example request body:

```json
{
  "name": "Neliswa Ngcobo",
  "email": "neliswa.ngcobo@example.com",
  "password": "Neliswa123",
  "role": "submitter"
}
```

The system checks whether the user already exists before creating a new account.

### User Login

Users can log in using:

```http
POST /api/auth/login
```

Example request body:

```json
{
  "email": "neliswa.ngcobo@example.com",
  "password": "Neliswa123"
}
```

After successful login, the API returns a JWT token.

### Using the JWT Token

For endpoints that require authentication, include the token in the Authorization header.

```http
Authorization: Bearer <your_jwt_token>
```

The JWT token expires after one hour.

## 10. Testing the API

The API can be tested using Postman.

### Testing Steps

1. Ensure PostgreSQL is running.
2. Start the application.
3. Open Postman.
4. Use `http://localhost:3001` as the base URL.
5. Register a user.
6. Login using the registered credentials.
7. Copy the returned JWT token.
8. Add the token to the Authorization header for protected endpoints.
9. Test the project, submission, comment, and review endpoints.

### Example Testing Workflow

```text
Register User
     |
     v
Login User
     |
     v
Receive JWT Token
     |
     v
Create Project
     |
     v
Add Project Members
     |
     v
Create Code Submission
     |
     v
Reviewer Adds Comments
     |
     v
Reviewer Approves or Requests Changes
     |
     v
Retrieve Review History
```

## 11. Error Handling

The API uses HTTP status codes to communicate the result of requests.

| Status Code | Description |
|---|---|
| 200 | Request completed successfully |
| 201 | Resource created successfully |
| 400 | Bad request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource not found |
| 409 | Conflict |
| 500 | Internal server error |

Error messages are returned in JSON format.

Example:

```json
{
  "message": "User not found"
}
```

## 12. Security

The application includes the following security features:

- Password hashing using bcryptjs.
- JWT-based authentication.
- Authentication middleware for protected routes.
- Role-based access control for reviewers.
- Project ownership checks.
- Comment ownership checks.
- Submission ownership checks.

These features help ensure that users can only perform actions allowed by their roles and permissions.

## 13. Assignment Scope

The project assignment includes the following planned areas:

| Sprint | Description |
|---|---|
| Sprint 1 | Setup and database foundations |
| Sprint 2 | Authentication and user management |
| Sprint 3 | Project management |
| Sprint 4 | Code submissions |
| Sprint 5 | Comments and feedback |
| Sprint 6 | Review workflow |
| Sprint 7 | Notifications and analytics |
| Sprint 8 | Testing and error handling |

The API functionality documented above is based on the provided implementation. Notifications, WebSockets, and analytics dashboard endpoints are not included in the code shown in this README.

## 14. Project Repository

GitHub Repository:

https://github.com/Neliswa084/collaborative-code-review-platform

## 15. Conclusion

The Collaborative Code Review Platform provides a structured way for developers to collaborate on code reviews. It allows users to create projects, submit code, provide feedback, and manage the review process.

The project demonstrates the use of REST API development, TypeScript, Express.js, PostgreSQL, JWT authentication, role-based access control, and backend application architecture.

The platform aims to improve collaboration between developers by making the code review process more organized and manageable.

## Author

Developed as part of the Code Collaborative Review Platform Project.
